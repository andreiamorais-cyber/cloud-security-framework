# Governança: Organizations, Control Tower e IaC

> **Objetivo pedagógico:** impor e verificar a linha de base de segurança na AWS: organizar a governança com **AWS Organizations** (UOs, SCPs, RCPs, políticas declarativas, de etiquetas e de backup), usar o **AWS Control Tower** (zona de aterrissagem e controles preventivos, detectivos e proativos), verificar a configuração com **AWS Config** (regras e pacotes de conformidade) e o **Security Hub**, padronizar **etiquetas**, implantar infraestrutura por **IaC** (CloudFormation, CDK e Terraform) com **cfn-guard** e detecção de deriva, e medir a conformidade.

> **Segurança:** políticas de negação e controles preventivos **alteram o comportamento do ambiente**. Teste em uma UO de laboratório, introduza em etapas e mantenha exceções para os papéis de segurança e de resposta a incidentes (pasta 17, arquivo 3).

## 1. Políticas do AWS Organizations

| Política | Função | Uso de segurança |
|---|---|---|
| **SCP** (controle de serviços) | Limita o máximo de permissões de contas-membro | Negar regiões não aprovadas, proteger serviços de segurança e de registros, impedir saída da organização |
| **RCP** (controle de recursos) | Limita o máximo de permissões sobre recursos (serviços suportados) | Perímetro de dados (acesso apenas de identidades da organização) |
| **Políticas declarativas** | Impõem a **configuração base** de serviços (por exemplo, configurações do EC2, da VPC e do EBS, como bloqueio de compartilhamento público de AMIs e padrões de metadados) em toda a organização, independentemente de novas APIs | Garantir estados de configuração; confirme os serviços e atributos suportados |
| Políticas de etiquetas | Padronizam chaves e valores de etiquetas | Dono, ambiente, criticidade e classificação |
| Políticas de backup | Planos de backup por UO | Proteção de dados em toda a organização |
| Políticas de IA (serviços de IA) | Opções de dados de serviços de IA | Governança de dados (confirme a disponibilidade) |

### SCPs de proteção recomendadas

| Barreira | Objetivo |
|---|---|
| Negar saída da organização (`organizations:LeaveOrganization`) | Evitar que contas escapem da governança |
| Negar desabilitação ou alteração dos serviços de segurança e de registros (CloudTrail, GuardDuty, Security Hub, Config e Access Analyzer) | Impedir a evasão de defesas (T1562) |
| Negar criação de **chaves de acesso do usuário raiz** e uso da raiz em contas-membro | Reduzir o risco da raiz |
| Negar regiões não aprovadas | Limitar abuso |
| Negar a remoção do bloqueio de acesso público do S3 e a criação de buckets públicos | Prevenir exposição |
| Negar o compartilhamento de AMIs, de instantâneos e de recursos com contas fora da organização | Prevenir exfiltração |
| Exigir IMDSv2 e criptografia de EBS (ou por políticas declarativas) | Prevenção de roubo de credenciais e de exposição de dados |
| Exceção para papéis de plataforma, de segurança e de resposta | Evitar bloqueio de operações legítimas (arquivo 8, caso 4) |

### Exemplo de SCP: proteger os serviços de segurança e de registros

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtegerServicosDeSegurancaERegistros",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "cloudtrail:UpdateTrail",
        "cloudtrail:PutEventSelectors",
        "guardduty:DeleteDetector",
        "guardduty:DisassociateFromMasterAccount",
        "guardduty:UpdateDetector",
        "securityhub:DisableSecurityHub",
        "config:StopConfigurationRecorder",
        "config:DeleteConfigurationRecorder",
        "access-analyzer:DeleteAnalyzer",
        "organizations:LeaveOrganization"
      ],
      "Resource": "*",
      "Condition": {
        "ArnNotLike": {
          "aws:PrincipalArn": ["arn:aws:iam::*:role/papel-plataforma-seguranca", "arn:aws:iam::*:role/AWSControlTowerExecution"]
        }
      }
    }
  ]
}
```

Os nomes de ações e os papéis de exceção variam: **confirme** na documentação, **teste em UO de laboratório** e mantenha o acesso dos papéis de plataforma e de resposta. Em organizações com o Control Tower, preserve o papel de execução do serviço.

```bash
# SCPs e RCPs existentes na organização — somente leitura
aws organizations list-policies --filter SERVICE_CONTROL_POLICY --query "Policies[].[Id,Name]" --output table
aws organizations list-policies --filter RESOURCE_CONTROL_POLICY --query "Policies[].[Id,Name]" --output table

# Onde uma SCP está anexada (alvos) — somente leitura
aws organizations list-targets-for-policy --policy-id p-exemplo123 --query "Targets[].[Name,Type]" --output table

# Política efetiva de etiquetas de uma conta — somente leitura
aws organizations describe-effective-policy --policy-type TAG_POLICY --target-id 111122223333
```

## 2. AWS Control Tower

O **Control Tower** automatiza a criação de uma **zona de aterrissagem** com as melhores práticas da SRA.

| Elemento | Descrição |
|---|---|
| Zona de aterrissagem | Estrutura de UOs, contas de Log Archive e de Audit, CloudTrail organizacional, Config e Identity Center |
| **Controles** (antes chamados *guardrails*) | **Preventivos** (por SCPs ou RCPs), **detectivos** (por regras do Config) e **proativos** (por ganchos do CloudFormation, que verificam recursos antes da implantação) |
| Account Factory | Criação padronizada de contas, com linha de base aplicada (inclusive por **Account Factory for Terraform**) |
| Controles obrigatórios, fortemente recomendados e eletivos | Catálogo de controles por objetivo; habilitar por UO |
| Painel de conformidade | Estado por conta e por controle |
| Personalização | Pipelines de personalização de contas (por exemplo, com CloudFormation e Terraform) |
| Limitações | Estrutura opinativa: avaliar o encaixe com a organização; algumas personalizações exigem cuidado para não conflitar com o serviço |

## 3. AWS Config e conformidade

| Capacidade | Descrição |
|---|---|
| Gravador de configuração | Registra o **histórico de configuração** de recursos (essencial para investigação e para deriva) |
| Regras do Config | **Gerenciadas** (por exemplo, bucket sem acesso público, volume criptografado e MFA da raiz) e **personalizadas** (Lambda ou Guard) |
| **Pacotes de conformidade** (*conformance packs*) | Conjuntos de regras e de remediações (por exemplo, para FSBP, CIS e PCI DSS), implantados por organização |
| Agregadores | Visão consolidada de várias contas e regiões |
| Remediações | Ações automáticas por documentos do Systems Manager (com critérios de segurança, pasta 17, arquivo 5) |
| Consultas avançadas | SQL sobre o estado atual da configuração |

```bash
# Gravadores de configuração e conformidade das regras — somente leitura
aws configservice describe-configuration-recorders --query "ConfigurationRecorders[].[name,recordingGroup.allSupported]" --output table
aws configservice describe-compliance-by-config-rule --compliance-types NON_COMPLIANT \
  --query "ComplianceByConfigRules[].[ConfigRuleName,Compliance.ComplianceType]" --output table

# Consulta avançada: grupos de segurança por região (inventário) — somente leitura
aws configservice select-resource-config --expression "SELECT resourceId, resourceType, awsRegion WHERE resourceType = 'AWS::EC2::SecurityGroup'" \
  --query "Results" --output text | head -20
```

## 4. Etiquetas e governança de recursos

| Prática | Descrição |
|---|---|
| Etiquetas obrigatórias | Dono, ambiente, criticidade, classificação de dados e centro de custo (pasta 15, arquivo 2) |
| Políticas de etiquetas | Definem chaves e valores permitidos; verificam a conformidade |
| Imposição | SCPs e políticas de IAM com `aws:RequestTag` e `aws:ResourceTag`; regras do Config; controles do Control Tower |
| Controle de acesso por atributos (ABAC) | Permissões baseadas em etiquetas de identidades e de recursos (reduz o número de políticas) |
| Etiquetas de segurança | Marcar recursos em investigação ou em quarentena (pasta 22) |
| Catálogo de serviços (AWS Service Catalog) | Produtos aprovados e pré-configurados que as equipes podem provisionar |

## 5. IaC na AWS

| Ferramenta | Uso e segurança |
|---|---|
| **CloudFormation** | IaC nativa; **StackSets** para implantar em várias contas e regiões; detecção de deriva; **ganchos** (*hooks*) para validar recursos; políticas de pilha |
| **AWS CDK** | Infraestrutura em linguagens de programação, que gera CloudFormation; construtos reutilizáveis (L3) seguros por padrão; testes; verificações com cdk-nag |
| **Terraform** (provedor AWS) | Multinuvem; **estado remoto** em S3 com criptografia KMS, versionamento, bloqueio e acesso restrito (pasta 21, arquivo 5) |
| **Service Catalog** | Produtos de IaC versionados e aprovados |
| **AWS Blocks** e outros acelerados | Avalie conforme a documentação vigente |
| Pipelines (GitHub Actions, CodePipeline e outros) | Implantação por **federação OIDC**, com papéis por ambiente e permissões mínimas (pasta 21, arquivo 4) |

### Exemplo de modelo do CloudFormation seguro por padrão: bucket do S3

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Bucket do S3 seguro por padrão (exemplo ilustrativo)
Parameters:
  NomeDoBucket:
    Type: String
  ChaveKms:
    Type: String
    Description: ARN da chave do KMS usada na criptografia
Resources:
  BucketDeDados:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Ref NomeDoBucket
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      OwnershipControls:
        Rules:
          - ObjectOwnership: BucketOwnerEnforced
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - BucketKeyEnabled: true
            ServerSideEncryptionByDefault:
              SSEAlgorithm: aws:kms
              KMSMasterKeyID: !Ref ChaveKms
      VersioningConfiguration:
        Status: Enabled
      Tags:
        - Key: dono
          Value: equipe-exemplo
        - Key: classificacao
          Value: restrito
```

### Verificação com cfn-guard (política como código) e deriva

```
# regras/s3.guard — exemplo ilustrativo de regra do CloudFormation Guard
rule bucket_sem_acesso_publico {
  Resources.*[ Type == 'AWS::S3::Bucket' ] {
    Properties.PublicAccessBlockConfiguration exists
    Properties.PublicAccessBlockConfiguration.BlockPublicAcls == true
    Properties.PublicAccessBlockConfiguration.BlockPublicPolicy == true
    Properties.PublicAccessBlockConfiguration.IgnorePublicAcls == true
    Properties.PublicAccessBlockConfiguration.RestrictPublicBuckets == true
  }
}
```

```bash
# Validar o modelo contra as regras (somente leitura sobre os arquivos)
cfn-guard validate --data modelo-bucket.yaml --rules regras/s3.guard

# Validar a sintaxe do modelo (não cria recursos)
aws cloudformation validate-template --template-body file://modelo-bucket.yaml

# Detecção de deriva de uma pilha (inicia a verificação; consulta posterior do resultado) — gera chamadas de leitura de recursos
aws cloudformation detect-stack-drift --stack-name pilha-dados-extratos
aws cloudformation describe-stack-drift-detection-status --stack-drift-detection-id ID-DA-DETECCAO
```

Combine com análise estática de IaC (Checkov, cdk-nag), **verificações de políticas do Access Analyzer** sobre políticas de IAM e **revisão do conjunto de alterações** (*change set*) antes de aplicar (pasta 17, arquivo 3; pasta 21, arquivo 5).

## 6. Conformidade e relatórios

| Fonte | Uso |
|---|---|
| **Security Hub** (padrões FSBP, CIS, PCI DSS e NIST SP 800-53) | Pontuação e controles por conta, região e padrão, agregados na conta de segurança (arquivo 7) |
| Config (pacotes de conformidade) | Estado de regras por conta e organização |
| Control Tower | Conformidade com os controles habilitados |
| **AWS Audit Manager** | Coleta contínua de evidências mapeadas a frameworks, para auditorias |
| **AWS Artifact** | Relatórios de conformidade da AWS (SOC, ISO, PCI e outros) e acordos |

## 7. Análise de achados de conformidade com DuckDB

`controles_securityhub.csv` (fictício, exportado):

```
conta,regiao,controle,severidade,estado,dias_aberto,dono
prod-pagamentos,sa-east-1,S3.1 Bloqueio de acesso publico,alta,FAILED,45,Pagamentos
prod-pagamentos,sa-east-1,IAM.9 MFA para a raiz,critica,FAILED,12,Plataforma
prod-dados,sa-east-1,RDS.3 Criptografia em repouso,alta,FAILED,90,Dados
dev-geral,us-east-1,EC2.19 Portas de administracao abertas,alta,FAILED,120,Sistemas
prod-dados,sa-east-1,KMS.4 Rotacao de chaves,media,PASSED,0,Dados
```

```sql
-- Controles reprovados por severidade e por dono, com a idade máxima
SELECT severidade, dono, count(*) AS reprovados, max(dias_aberto) AS maior_idade_dias
FROM read_csv_auto('controles_securityhub.csv')
WHERE estado = 'FAILED'
GROUP BY severidade, dono
ORDER BY CASE severidade WHEN 'critica' THEN 1 WHEN 'alta' THEN 2 WHEN 'media' THEN 3 ELSE 4 END, maior_idade_dias DESC;

-- Controles reprovados além do prazo de referência (crítica: 7 dias; alta: 30; média: 90)
SELECT conta, controle, severidade, dono, dias_aberto
FROM read_csv_auto('controles_securityhub.csv')
WHERE estado = 'FAILED'
  AND dias_aberto > CASE severidade WHEN 'critica' THEN 7 WHEN 'alta' THEN 30 WHEN 'media' THEN 90 ELSE 180 END
ORDER BY dias_aberto DESC;
```

## 8. Exemplo prático: governança de uma organização com 48 contas

| Etapa | Ação | Resultado |
|---|---|---|
| Estrutura | UOs pela SRA; contas Log Archive e Security Tooling; Control Tower com Account Factory | 48 contas reorganizadas; novas contas nascem com a linha de base |
| Barreiras | SCPs: regiões, proteção de serviços de segurança e de registros, saída da organização, compartilhamento externo; RCP de perímetro de dados para S3 | Introdução por UO, com exceções para papéis de plataforma |
| Políticas declarativas | IMDSv2 por padrão, bloqueio de compartilhamento público de AMIs e de instantâneos | 100% das contas com a configuração base |
| Config e Security Hub | Pacotes de conformidade e padrão FSBP em todas as contas e regiões, agregados | Conformidade de 52% para 91% em 6 meses |
| Etiquetas | Política de etiquetas e verificação | 97% dos recursos com dono |
| IaC | Modelos e construtos seguros por padrão; cfn-guard no pipeline; StackSets para a linha de base | 82% das implantações por IaC |
| Resultado | Tempo para criar uma conta nova e conforme: de semanas para 2 horas; nenhuma desativação de serviços de segurança sem alerta | |

## 9. Casos de uso corporativos

- Biblioteca de SCPs, RCPs, políticas declarativas e controles versionados e testados por UO.
- Zona de aterrissagem com Control Tower e personalização por IaC.
- Painel de conformidade por organização, conta, equipe e padrão.

## 10. Normas e frameworks relevantes

- AWS Security Reference Architecture; CIS AWS Foundations Benchmark; AWS FSBP; AWS Well-Architected (Operações e Segurança)
- NIST SP 800-53 Rev. 5 (CM-2, CM-6, CA-7); NIST SP 800-128; ISO/IEC 27002:2022 (8.9)
- CSA CCM v4 (CCC e IVS); pastas 12 e 17 deste repositório

## 11. Checklist operacional: governança e IaC

- [ ] UOs e contas pela SRA; contas criadas por Account Factory com linha de base
- [ ] SCPs de proteção (regiões, serviços de segurança e de registros, saída da organização e compartilhamento externo) e RCPs de perímetro de dados, testadas por UO e com exceções documentadas
- [ ] Políticas declarativas, de etiquetas e de backup aplicadas
- [ ] Control Tower com controles preventivos, detectivos e proativos habilitados por UO
- [ ] Config habilitado em todas as contas e regiões, com agregador e pacotes de conformidade
- [ ] Etiquetas obrigatórias impostas; ABAC onde adequado
- [ ] IaC como caminho único: modelos seguros por padrão, cfn-guard e Access Analyzer no pipeline, deriva monitorada e federação OIDC
- [ ] Conformidade acompanhada por indicadores e evidências (Audit Manager)
- [ ] Revisão trimestral de políticas e de controles

## 12. Referências

- AWS. AWS Organizations (SCPs, RCPs, declarative policies); AWS Control Tower; AWS Config; CloudFormation Guard (documentação vigente).
- AWS. Security Reference Architecture.
- Pastas 12, 17 e 21 deste repositório.
