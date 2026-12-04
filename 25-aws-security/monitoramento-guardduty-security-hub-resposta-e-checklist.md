# Monitoramento, GuardDuty, Security Hub, Resposta e Checklist

> **Objetivo pedagógico:** operar a segurança na AWS: habilitar e centralizar os **registros** (CloudTrail organizacional em conta de arquivamento, Config, fluxos e DNS), usar o **Amazon GuardDuty**, o **AWS Security Hub**, o **Amazon Inspector**, o **Amazon Macie**, o **Amazon Detective** e o **Security Lake**, aplicar um **catálogo de detecções** baseado em eventos do CloudTrail, executar **respostas e preservação de evidências** específicas da AWS, definir **indicadores**, e usar um **checklist** completo de segurança na AWS.

> **Nota:** o Security Hub passou por evolução (o serviço original de postura é tratado como **Security Hub CSPM**, e há uma experiência mais recente de agregação, de exposição e de automação, com o esquema OCSF): **confirme a nomenclatura e as capacidades vigentes**. Os comandos que **alteram o estado** estão sinalizados e destinam-se a incidentes autorizados ou a laboratório (pastas 22 e 23). Os identificadores são fictícios.

## 1. Fontes de registros e configuração

| Fonte | Conteúdo | Observações |
|---|---|---|
| **CloudTrail** (trilha **organizacional**, multirregião) | Chamadas de API de gerenciamento em todas as contas e regiões | Gravar na conta **Log Archive**, com **validação de integridade**, criptografia KMS e **S3 Object Lock**; o **histórico de eventos** de cada conta cobre apenas 90 dias |
| CloudTrail **eventos de dados** | Operações em objetos do S3, funções Lambda, tabelas do DynamoDB e outros | Habilitar de forma **seletiva** para recursos sensíveis (custo e volume) |
| **CloudTrail Insights** | Detecção de padrões incomuns de volume de chamadas | Complemento à detecção |
| **CloudTrail Lake** | Armazenamento e consulta SQL gerenciados de eventos | Alternativa ao Athena para consultas retroativas |
| **AWS Config** | Histórico de configuração dos recursos | Essencial para investigação e deriva (arquivo 3) |
| **Logs de fluxo da VPC, do DNS (Resolver), do ALB, do WAF e do Network Firewall** | Rede e aplicações (arquivo 5) | Centralizar |
| Registros de serviços | S3 (acesso do servidor), RDS (auditoria), EKS (plano de controle), Lambda e outros | Habilitar e centralizar |
| **Amazon Security Lake** | Centraliza dados de segurança de AWS e de terceiros no formato **OCSF**, em S3 | Base de análise e de integração com SIEM |

Arquitetura recomendada: **conta de arquivamento de registros** separada, com acesso restrito e armazenamento imutável; **conta de ferramentas de segurança** com administração delegada dos serviços; envio ao **SIEM** (pasta 13, arquivo 3; pasta 23, arquivo 2).

```bash
# CloudTrail: trilhas, escopo organizacional, validação de integridade e estado de gravação — somente leitura
aws cloudtrail describe-trails --query "trailList[].[Name,IsOrganizationTrail,IsMultiRegionTrail,LogFileValidationEnabled,KmsKeyId,S3BucketName]" --output table
aws cloudtrail get-trail-status --name trilha-organizacao --query "{gravando:IsLogging, ultimaEntrega:LatestDeliveryTime, erro:LatestDeliveryError}"
aws cloudtrail get-event-selectors --trail-name trilha-organizacao
```

## 2. Amazon GuardDuty

| Capacidade | Descrição |
|---|---|
| Detecção de ameaças gerenciada | Analisa CloudTrail, fluxos de VPC, consultas DNS e outras fontes, com inteligência de ameaças e aprendizado de máquina |
| **Planos de proteção** | **S3 Protection**, **EKS Audit Log Monitoring**, **Runtime Monitoring** (EC2, ECS e EKS), **Malware Protection** (para volumes de EC2 e para S3), **RDS Protection**, **Lambda Protection** |
| Detecção estendida de ameaças | Correlação de sinais em sequências de ataque, para identificar campanhas em várias etapas |
| Administração organizacional | Administrador delegado, habilitação automática em novas contas e em **todas as regiões** |
| Achados | Severidade, recurso, ator e ação; exportação para S3 e envio ao Security Hub e ao EventBridge |
| Listas de supressão e de confiança | Gerenciar com cuidado, documentadas e revisadas |

```bash
# GuardDuty: detectores e recursos de proteção habilitados — somente leitura
aws guardduty list-detectors
aws guardduty get-detector --detector-id ID-DO-DETECTOR --query "{estado:Status, recursos:Features[].[Name,Status]}"

# Achados recentes de maior severidade — somente leitura
aws guardduty list-findings --detector-id ID-DO-DETECTOR \
  --finding-criteria '{"Criterion":{"severity":{"Gte":7}}}' --max-results 10
```

## 3. AWS Security Hub, Inspector, Macie, Detective e Access Analyzer

| Serviço | Função |
|---|---|
| **Security Hub (CSPM e agregação)** | Avalia a conformidade com **padrões** (FSBP, CIS, PCI DSS e NIST SP 800-53) por **controles**, agrega achados de GuardDuty, Inspector, Macie, Access Analyzer e parceiros, em conta administradora delegada, com **agregação entre regiões**; regras de automação e integração com EventBridge; capacidades mais recentes de correlação e de priorização por exposição |
| **Amazon Inspector** | Vulnerabilidades em EC2, imagens do ECR e funções Lambda, com pontuação contextual (arquivo 6; pasta 15) |
| **Amazon Macie** | Dados sensíveis no S3 e avaliação de segurança de buckets (arquivo 4) |
| **Amazon Detective** | Investigação: grafos e linhas do tempo de atividades de contas, identidades e endereços, a partir de CloudTrail, fluxos e achados |
| **IAM Access Analyzer** | Acesso externo e não utilizado (arquivo 2) |
| **AWS Config** | Conformidade por regras e histórico (arquivo 3) |
| **AWS Firewall Manager** | Impor WAF, Shield, grupos de segurança e firewalls (arquivo 5) |
| **AWS Audit Manager** | Evidências para auditorias (arquivo 3) |
| **AWS Trusted Advisor** | Verificações de segurança e de custos |
| **Security Lake** | Dados de segurança em OCSF |

```bash
# Security Hub: padrões habilitados e achados críticos ativos — somente leitura
aws securityhub get-enabled-standards --query "StandardsSubscriptions[].[StandardsArn,StandardsStatus]" --output table
aws securityhub get-findings --max-items 10 \
  --filters '{"SeverityLabel":[{"Value":"CRITICAL","Comparison":"EQUALS"}],"RecordState":[{"Value":"ACTIVE","Comparison":"EQUALS"}]}' \
  --query "Findings[].[Title,Resources[0].Id,Severity.Label]" --output table
```

## 4. Catálogo de detecções para a AWS

| ID | Detecção | Evento do CloudTrail (nome) | ATT&CK (referência) | Resposta sugerida |
|---|---|---|---|---|
| AWS-001 | Uso do usuário raiz | `userIdentity.type = Root` | T1078.004 | Verificar imediatamente; investigar |
| AWS-002 | Login no console sem MFA | `ConsoleLogin` com `MFAUsed = No` | T1078 | Verificar a identidade; exigir MFA |
| AWS-003 | Parada ou exclusão de trilhas e de detectores | `StopLogging`, `DeleteTrail`, `UpdateTrail`, `DeleteDetector`, `DisableSecurityHub`, `StopConfigurationRecorder` | T1562.008 | Tratar como incidente |
| AWS-004 | Criação de chave de acesso ou de perfil de login | `CreateAccessKey`, `CreateLoginProfile` | T1098.001 | Verificar quem e por quê; remover se indevido |
| AWS-005 | Concessão de privilégio administrativo | `AttachUserPolicy`/`AttachRolePolicy` com `AdministratorAccess`, `PutUserPolicy`, `CreatePolicyVersion` | T1098, T1548 | Reverter; investigar |
| AWS-006 | Alteração de política de confiança de papéis | `UpdateAssumeRolePolicy` | T1098 | Verificar principais e condições |
| AWS-007 | Exposição de bucket do S3 | `PutBucketPolicy`, `PutBucketAcl`, `DeletePublicAccessBlock`, `PutPublicAccessBlock` | T1530 | Reverter; avaliar exposição |
| AWS-008 | Compartilhamento de instantâneos ou AMIs com contas externas | `ModifySnapshotAttribute`, `ModifyImageAttribute` | T1537 | Investigar exfiltração |
| AWS-009 | Regra de entrada aberta à internet em portas sensíveis | `AuthorizeSecurityGroupIngress` com `0.0.0.0/0` | T1562.007 | Reverter; investigar |
| AWS-010 | Habilitação de IMDSv1 | `ModifyInstanceMetadataOptions` com `HttpTokens=optional` | T1552.005 | Reverter; investigar |
| AWS-011 | Desabilitação ou agendamento de exclusão de chaves KMS | `DisableKey`, `ScheduleKeyDeletion`, `PutKeyPolicy` | T1485, T1490 | Cancelar a exclusão; investigar |
| AWS-012 | Criação de recursos em regiões não aprovadas | `RunInstances` e outros em regiões fora da lista | T1496, T1578 | Investigar mineração e abuso |
| AWS-013 | Exclusão de registros de fluxo e de regras do Config | `DeleteFlowLogs`, `DeleteConfigRule` | T1562 | Investigar |
| AWS-014 | Uso de credenciais de instância fora da instância | Achado do GuardDuty (por exemplo, `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration`) | T1552.005 | Revogar sessões; isolar a instância |
| AWS-015 | Uso anômalo de chaves de acesso (origem nova, listagem em massa) | Achados do GuardDuty e consultas de comportamento | T1078.004 | Desativar a chave; investigar (pasta 22) |

### Exemplos de consultas (Athena sobre o CloudTrail)

```sql
-- AWS-001: uso do usuário raiz (últimos 30 dias)
SELECT eventtime, eventname, sourceipaddress, useragent, awsregion
FROM cloudtrail_logs
WHERE useridentity.type = 'Root'
  AND from_iso8601_timestamp(eventtime) > current_timestamp - interval '30' day
ORDER BY eventtime DESC;

-- AWS-003: tentativas de desabilitar registros e serviços de segurança
SELECT eventtime, useridentity.arn AS identidade, eventname, sourceipaddress, awsregion, errorcode
FROM cloudtrail_logs
WHERE eventname IN ('StopLogging','DeleteTrail','UpdateTrail','DeleteDetector','DisableSecurityHub','StopConfigurationRecorder')
ORDER BY eventtime DESC;

-- AWS-004: criação de chaves de acesso, com a identidade responsável
SELECT eventtime, useridentity.arn AS quem, requestparameters, sourceipaddress
FROM cloudtrail_logs
WHERE eventname = 'CreateAccessKey'
ORDER BY eventtime DESC;
```

Os esquemas de tabelas, as partições e os nomes de eventos dependem da configuração: **teste as consultas** no seu ambiente. Cada detecção deve ter **dono, severidade, resposta e teste** (pasta 13, arquivo 4; pasta 16, arquivo 5).

## 5. Resposta a incidentes na AWS

As etapas gerais estão na pasta 22 e a preservação, na pasta 23. Na AWS:

| Cenário | Ações (as que alteram o estado estão sinalizadas) |
|---|---|
| Chave de acesso de usuário IAM comprometida | **Desativar a chave** e aplicar a política `AWSDenyAll`; **revogar as sessões** de papéis associados; investigar no CloudTrail; remover persistência; rotacionar segredos |
| Papel ou sessão temporária comprometida | Revogar as sessões ativas (política de negação por horário de emissão do token) e restringir a política de confiança (pasta 18, arquivo 7) |
| Instância comprometida | Isolar por grupo de segurança de quarentena (sem desligar); capturar memória e criar instantâneos; compartilhar com a conta forense; só depois substituir (pasta 23, arquivo 3) |
| Bucket exposto | Habilitar o bloqueio de acesso público; revisar registros de acesso e eventos de dados; avaliar notificação (pasta 22, arquivo 5) |
| Chave KMS desabilitada ou com exclusão agendada | **Cancelar** a exclusão (`CancelKeyDeletion`) e reabilitar a chave dentro da janela de espera; investigar a identidade |
| Conta comprometida (raiz ou administrador) | Acionar acesso de emergência; revisar IAM, confianças, chaves, recursos e regiões; contatar o suporte da AWS e, se contratado, o serviço de resposta a incidentes |
| Cargas em EKS | Quarentena do pod, `cordon` do nó e preservação (pastas 20 e 23) |
| Incidente com dados | Avaliar com o jurídico e o DPO as obrigações (pasta 22, arquivo 5) |

```bash
# ALTERA o estado (somente em incidente autorizado ou laboratório)
# Chave de acesso: desativar e negar tudo para a identidade
aws iam update-access-key --user-name usuario-ci-02 --access-key-id ID_DA_CHAVE --status Inactive
aws iam attach-user-policy --user-name usuario-ci-02 --policy-arn arn:aws:iam::aws:policy/AWSDenyAll

# KMS: cancelar a exclusão agendada de uma chave e reabilitá-la
aws kms cancel-key-deletion --key-id ID-DA-CHAVE
aws kms enable-key --key-id ID-DA-CHAVE

# Instância: isolar com o grupo de segurança de quarentena e criar instantâneo de evidência
aws ec2 modify-instance-attribute --instance-id i-0123456789abcdef0 --groups sg-0quarentena00000000
aws ec2 create-snapshot --volume-id vol-0123456789abcdef0 --description "Evidencia incidente INC-2026-117"

# Bucket: bloquear o acesso público
aws s3api put-public-access-block --bucket bucket-exemplo \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

**Retenções curtas:** o histórico de eventos do CloudTrail é de **90 dias** por conta: sem trilha organizacional gravada em S3, a evidência pode já não existir (pasta 23, arquivo 4). O **AWS Security Incident Response** é um serviço que pode apoiar a triagem, a investigação e a coordenação com especialistas da AWS: avalie a contratação e confirme o escopo.

### Automação de resposta

Respostas automáticas (por EventBridge, Lambda e Systems Manager Automation) devem seguir os **níveis de automação** da pasta 22, arquivo 6, com **modo de teste**, exceções para recursos críticos, privilégios mínimos e registros. O exemplo de função de contenção de instância está na pasta 22.

## 6. Análise de achados com DuckDB

`achados_guardduty.csv` (fictício, exportado):

```
achado,severidade,conta,regiao,recurso,criado_em,reconhecido_em,resolvido_em
UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration,alta,prod-pagamentos,sa-east-1,i-0abc,2026-11-20 08:00:00,2026-11-20 08:20:00,2026-11-20 12:00:00
CryptoCurrency:EC2/BitcoinTool.B!DNS,media,dev-geral,us-east-1,i-0abd,2026-11-21 02:10:00,2026-11-21 06:30:00,2026-11-21 07:00:00
Policy:S3/BucketPublicAccessGranted,alta,prod-dados,sa-east-1,bucket-relatorios,2026-11-24 14:00:00,2026-11-24 14:12:00,2026-11-24 18:30:00
Recon:IAMUser/MaliciousIPCaller.Custom,media,prod-dados,eu-west-1,usuario-ci-02,2026-11-25 22:00:00,2026-11-26 08:00:00,2026-11-26 09:00:00
```

```sql
-- Tempos médios (em minutos) de reconhecimento e de resolução, por severidade
SELECT severidade, count(*) AS achados,
       round(avg(date_diff('minute', CAST(criado_em AS TIMESTAMP), CAST(reconhecido_em AS TIMESTAMP))), 1) AS mtta_min,
       round(avg(date_diff('minute', CAST(criado_em AS TIMESTAMP), CAST(resolvido_em AS TIMESTAMP))), 1) AS mttr_min
FROM read_csv_auto('achados_guardduty.csv')
GROUP BY severidade
ORDER BY severidade;

-- Achados em regiões não aprovadas (lista permitida: sa-east-1 e us-east-1), indicativo de abuso
SELECT achado, conta, regiao, recurso, criado_em
FROM read_csv_auto('achados_guardduty.csv')
WHERE regiao NOT IN ('sa-east-1', 'us-east-1')
ORDER BY criado_em;
```

## 7. Indicadores de segurança na AWS

| Família | Indicador | Definição | Meta típica |
|---|---|---|---|
| Governança | Contas sob UOs com SCPs de proteção | Contas cobertas ÷ total | 100% |
| Governança | Conformidade com o FSBP e o CIS | Controles aprovados ÷ avaliados, por conta | Acima de 90% |
| Governança | Recursos com etiquetas de dono | Com dono ÷ total | Acima de 98% |
| Identidade | Contas raiz com MFA resistente a phishing e sem chaves | Conformes ÷ total | 100% |
| Identidade | Chaves de acesso de longa duração | Contagem | Zero em produção |
| Identidade | Usuários IAM humanos | Contagem | Zero |
| Dados | Buckets sem bloqueio de acesso público ou com acesso externo não aprovado | Contagem | Zero |
| Dados | Bancos e volumes sem criptografia ou publicamente acessíveis | Contagem | Zero |
| Cargas | Instâncias com IMDSv1 | Contagem | Zero |
| Visibilidade | Contas e regiões com CloudTrail, Config, GuardDuty e Security Hub ativos | Cobertura ÷ total | 100% |
| Visibilidade | Trilhas organizacionais com validação de integridade em conta de arquivamento | Conformes ÷ total | 100% |
| Resposta | MTTA e MTTR de achados de alta
