# Identidade, IAM, Identity Center e Acesso Privilegiado

> **Objetivo pedagógico:** proteger a identidade na AWS: proteger a **conta raiz**, centralizar o acesso humano com o **IAM Identity Center** (e provedor de identidade externo), usar **papéis** e credenciais temporárias em lugar de usuários e chaves de longa duração, escrever **políticas de privilégio mínimo** com condições, entender a **avaliação de políticas** (SCPs, RCPs, limites de permissão, políticas de sessão, de identidade e de recurso), usar o **IAM Access Analyzer**, tratar **identidades de carga** (perfis de instância, IRSA e Pod Identity, federação OIDC e Roles Anywhere), proteger relações de confiança entre contas e auditar com comandos de leitura.

> **Segurança:** os comandos são de leitura, com identificadores fictícios. Políticas de negação em nível organizacional podem interromper cargas legítimas: teste em UO de laboratório.

## 1. Conta raiz

O **usuário raiz** de cada conta tem poder irrestrito e **não pode ser limitado por políticas de identidade** (as SCPs podem restringir contas-membro, mas não a conta de gerenciamento). Trate-o como **credencial de emergência**.

| Controle | Prática |
|---|---|
| MFA na raiz | **MFA resistente a phishing** (chaves de segurança FIDO2 ou *passkeys*); mais de um dispositivo registrado, armazenados com segurança |
| Sem chaves de acesso da raiz | Não criar; excluir as existentes |
| E-mail da raiz | Caixa de grupo controlada, com MFA, e monitorada; não pessoal |
| Gestão **centralizada** do acesso raiz (AWS Organizations) | Permite **remover as credenciais raiz das contas-membro** e realizar tarefas privilegiadas por **sessões raiz de curta duração**, a partir da conta de gerenciamento ou de administração delegada: confirme a disponibilidade e os requisitos |
| Uso | Apenas para as poucas tarefas que exigem a raiz; **alerta imediato** em qualquer uso (arquivo 7) |
| Contatos de segurança e cobrança | Atualizados e monitorados |

```bash
# Resumo de segurança da conta: MFA da raiz e chaves de acesso da raiz — somente leitura
aws iam get-account-summary --query "SummaryMap.{MFARaizHabilitado:AccountMFAEnabled, ChavesDeAcessoDaRaiz:AccountAccessKeysPresent}"
```

## 2. Acesso humano: IAM Identity Center

| Prática | Descrição |
|---|---|
| **IAM Identity Center** como ponto único | Acesso às contas da organização por **conjuntos de permissões** (*permission sets*) atribuídos a **grupos**, com sessões temporárias; elimina usuários IAM individuais |
| Provedor de identidade externo | Federação com o provedor corporativo (por exemplo, Microsoft Entra ID ou Okta) por SAML e provisionamento SCIM, herdando **MFA e acesso condicional** |
| MFA | Obrigatória; resistente a phishing para administradores |
| Conjuntos de permissões | Específicos por função (leitura, operação, administração de segurança), com **duração de sessão curta** e, quando necessário, limites de permissão |
| Acesso privilegiado sob demanda | Atribuições temporárias com aprovação (fluxos de acesso elevado) e registro (pasta 06, arquivo 4) |
| Administração delegada | Identity Center administrado a partir de uma conta delegada, e não da conta de gerenciamento, quando possível |
| Desligamento | Remoção do usuário no provedor revoga o acesso (ciclo de vida de identidades, pasta 06, arquivo 6) |
| Usuários IAM | Evitar; exceções documentadas, com MFA e sem chaves de longa duração |

```bash
# Instância do Identity Center e conjuntos de permissões — somente leitura
aws sso-admin list-instances --query "Instances[].[InstanceArn,IdentityStoreId]" --output table
aws sso-admin list-permission-sets --instance-arn arn:aws:sso:::instance/ssoins-exemplo --output table
```

## 3. Usuários IAM, chaves e política de senhas (legado)

| Controle | Prática |
|---|---|
| Usuários IAM | Substituir por Identity Center; os remanescentes com MFA |
| **Chaves de acesso de longa duração** | Eliminar sempre que possível; as restantes com rotação, escopo mínimo e alertas de uso |
| Chaves não usadas | Desativar após 45 a 90 dias sem uso e remover |
| Política de senhas | Comprimento mínimo, proibição de reutilização e MFA (para os usuários que ainda usam console) |
| Relatório de credenciais | Revisão periódica de chaves, senhas e MFA |

```bash
# Relatório de credenciais (estado de chaves, senhas e MFA de todos os usuários) — a geração é registrada em log; somente leitura de configuração
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 -d > relatorio-credenciais.csv

# Usuários IAM e chaves de acesso (revisão) — somente leitura
aws iam list-users --query "Users[].[UserName,PasswordLastUsed]" --output table
aws iam list-access-keys --user-name usuario-ci-02 --query "AccessKeyMetadata[].[AccessKeyId,Status,CreateDate]" --output table

# Política de senhas da conta — somente leitura
aws iam get-account-password-policy
```

## 4. Avaliação de políticas: como a permissão é decidida

```mermaid
flowchart TD
    A["Requisição à AWS"] --> B{"Negação explícita em qualquer política aplicável (SCP, RCP, limite, sessão, identidade ou recurso)?"}
    B -- "Sim" --> X["Negado"]
    B -- "Não" --> C{"SCP da organização permite? (filtro de contas-membro)"}
    C -- "Não" --> X
    C -- "Sim" --> D{"RCP permite? (filtro de recursos de serviços suportados)"}
    D -- "Não" --> X
    D -- "Sim" --> E{"Há política de identidade ou de recurso que permite?"}
    E -- "Não" --> X
    E -- "Sim" --> F{"Limite de permissões e política de sessão (se existirem) também permitem?"}
    F -- "Não" --> X
    F -- "Sim" --> Y["Permitido"]
```

| Tipo de política | Função | Observações |
|---|---|---|
| **SCP** (política de controle de serviços) | **Limita** o máximo de permissões das contas-membro de uma UO; não concede permissões | Barreira preventiva organizacional |
| **RCP** (política de controle de recursos) | **Limita** as permissões máximas sobre **recursos** das contas (de serviços suportados), independentemente da identidade | Perímetro de dados (por exemplo, impedir acesso por identidades externas à organização) |
| Política de identidade | Concede permissões a usuários, grupos e papéis | Mínimo privilégio |
| Política de recurso | Concede permissões a partir do recurso (S3, KMS, SQS, papéis, entre outros), inclusive entre contas | Atenção a `Principal: "*"` |
| **Limite de permissões** (*permission boundary*) | Teto de permissões para uma identidade | Delegação segura de administração de IAM |
| Política de sessão | Restringe a sessão temporária | Federação e *assume role* |
| Condições | `aws:MultiFactorAuthPresent`, `aws:PrincipalOrgID`, `aws:SourceVpce`, `aws:RequestedRegion`, `aws:PrincipalTag`, `aws:SourceIp` e outras | Contexto de acesso |

### Exemplo: negar ações sensíveis sem MFA

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NegarAcoesSensiveisSemMFA",
      "Effect": "Deny",
      "Action": [
        "iam:CreateAccessKey",
        "iam:AttachUserPolicy",
        "iam:PutUserPolicy",
        "ec2:TerminateInstances",
        "kms:ScheduleKeyDeletion"
      ],
      "Resource": "*",
      "Condition": {
        "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" }
      }
    }
  ]
}
```

`BoolIfExists` também nega requisições **sem** a informação de MFA (por exemplo, chaves de acesso de longa duração). Aplicado a **papéis assumidos por humanos** (com MFA na sessão), não deve ser usado em papéis de serviços e de cargas sem adaptação, pois elas não usam MFA.

### Exemplo de SCP: restringir regiões, com exceção para serviços globais e para o papel de segurança

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NegarRegioesNaoAprovadas",
      "Effect": "Deny",
      "NotAction": [
        "iam:*", "organizations:*", "sts:*", "route53:*", "route53domains:*",
        "cloudfront:*", "support:*", "budgets:*", "waf:*", "wafv2:*", "shield:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": { "aws:RequestedRegion": ["sa-east-1", "us-east-1"] },
        "ArnNotLike": { "aws:PrincipalArn": ["arn:aws:iam::*:role/papel-plataforma-seguranca"] }
      }
    }
  ]
}
```

A lista de serviços globais e de regiões varia por organização: **teste em UO de laboratório** e ajuste. O padrão protege contra o abuso em regiões não usadas (mineração) sem quebrar serviços globais.

### Exemplo de RCP: perímetro de dados para o S3 (somente identidades da organização)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PerimetroDeDadosS3",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": "*",
      "Condition": {
        "StringNotEqualsIfExists": { "aws:PrincipalOrgID": "o-exemplo12345" },
        "BoolIfExists": { "aws:PrincipalIsAWSService": "false" }
      }
    }
  ]
}
```

As RCPs se aplicam a **serviços suportados** (por exemplo, S3, STS, KMS, SQS e Secrets Manager); parceiros e serviços da AWS que acessam seus recursos exigem **exceções** (por exemplo, por `aws:SourceAccount`). Confirme os serviços suportados e **teste antes de impor**.

## 5. IAM Access Analyzer

| Capacidade | Descrição |
|---|---|
| **Acesso externo** | Identifica recursos (buckets, chaves KMS, papéis, filas e outros) acessíveis por **entidades fora da zona de confiança** (conta ou organização) |
| **Acesso não utilizado** | Identifica papéis, usuários e permissões **não usados** em um período, para reduzir privilégios (recurso pago) |
| Validação de políticas | Verifica a sintaxe e boas práticas durante a escrita |
| **Verificações de políticas personalizadas** | Verifica se uma política **concede novo acesso** ou **permite acessos proibidos**, integrável a pipelines de IaC |
| Geração de políticas | Cria políticas com base na atividade registrada no CloudTrail |
| Administração | Analisador **organizacional** na conta de segurança, com achados agregados |

```bash
# Analisadores do IAM Access Analyzer e achados (somente leitura)
aws accessanalyzer list-analyzers --query "analyzers[].[name,type,status]" --output table
aws accessanalyzer list-findings-v2 --analyzer-arn ARN-DO-ANALISADOR --max-results 20 \
  --query "findings[].[resourceType,status,findingType]" --output table

# Simulação de permissões (testar o efeito de políticas para uma identidade; não altera nada) — somente leitura
aws iam simulate-principal-policy --policy-source-arn arn:aws:iam::111122223333:role/papel-api-extratos \
  --action-names s3:GetObject s3:DeleteObject --resource-arns arn:aws:s3:::bucket-extratos-exemplo/relatorios/2026-10.csv \
  --query "EvaluationResults[].[EvalActionName,EvalDecision]" --output table
```

## 6. Escalonamento de privilégio e relações de confiança

| Risco | Controle |
|---|---|
| Caminhos de **escalonamento de privilégio** por permissões de IAM (por exemplo, criar versões de políticas, anexar políticas, passar papéis privilegiados a serviços e atualizar políticas de confiança) | Revisar permissões de gerenciamento de IAM; limites de permissão; Access Analyzer e ferramentas de análise (pasta 17, arquivo 6) |
| **`iam:PassRole`** amplo | Restringir a papéis específicos e a serviços específicos por condição (`iam:PassedToService`) |
| Políticas de confiança permissivas | Evitar `Principal: {"AWS": "*"}`; exigir `aws:PrincipalOrgID`, **identificador externo** (`sts:ExternalId`) para terceiros e MFA para humanos |
| Papéis assumíveis por contas externas | Revisão periódica (Access Analyzer de acesso externo) |
| Agente confuso | Condições `aws:SourceAccount` e `aws:SourceArn` em políticas de serviços (pasta 14, arquivo 4) |
| Permissões `*` | Eliminar; usar políticas gerenciadas pelo cliente com ações e recursos específicos |
| Políticas administrativas anexadas a muitos papéis | Reduzir e acompanhar |

### Exemplo de política de confiança para um papel de acesso humano com MFA (entre contas)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::111122223333:root" },
      "Action": "sts:AssumeRole",
      "Condition": {
        "Bool": { "aws:MultiFactorAuthPresent": "true" },
        "StringEquals": { "aws:PrincipalOrgID": "o-exemplo12345" }
      }
    }
  ]
}
```

Para **terceiros** (fornecedores de segurança e de monitoramento), use o **identificador externo** único por cliente (pasta 14, arquivo 4).

## 7. Identidades de carga: sem chaves de longa duração

| Carga | Mecanismo |
|---|---|
| EC2 | **Perfil de instância** (papel associado), com credenciais temporárias via IMDSv2 |
| ECS e Fargate | **Papel de tarefa** (por tarefa) e papel de execução separado |
| Lambda | **Papel de execução** por função |
| EKS | **IAM Roles for Service Accounts (IRSA)** ou **EKS Pod Identity**, por conta de serviço |
| Cargas fora da AWS (servidores locais) | **IAM Roles Anywhere** (com certificados) ou federação OIDC |
| Pipelines (GitHub Actions, GitLab e outros) | **Federação OIDC** com condições de `sub` por repositório e ambiente (pasta 21, arquivo 4) |
| Aplicações de terceiros | Papéis assumíveis com identificador externo |

Princípios: **um papel por carga**, permissões mínimas, condições (`aws:SourceVpc`, `aws:SourceVpce`) quando aplicável, e **sem chaves de acesso embutidas** em código, imagens ou variáveis (pasta 18, arquivo 6).

## 8. Exemplo prático: endurecimento da identidade de uma organização

| Item | Antes | Depois |
|---|---|---|
| Contas raiz | 9 com chaves ativas; 14 sem MFA | 0 chaves; MFA resistente a phishing em todas; credenciais raiz removidas das contas-membro pela gestão centralizada; alerta de uso |
| Acesso humano | 212 usuários IAM em 48 contas, com chaves de longa duração | IAM Identity Center federado ao provedor corporativo; 0 usuários IAM humanos; sessões de 1 a 4 horas |
| Acesso privilegiado | Administradores permanentes (`AdministratorAccess`) | Conjuntos de permissões de leitura por padrão; administração por acesso elevado com aprovação e registro |
| Chaves de acesso | 67 chaves, 31 com mais de 1 ano e 12 sem uso | 4 chaves (exceções documentadas); resto substituído por papéis e federação |
| Políticas organizacionais | Apenas `FullAWSAccess` | SCPs (regiões permitidas, proteção dos serviços de segurança e dos registros) e RCP de perímetro de dados para S3 |
| Access Analyzer | Não usado | Analisador organizacional com acesso externo e não utilizado; 23 achados externos tratados |
| Pipelines | Chaves de longa duração em CI/CD | Federação OIDC com papéis por ambiente e por ramo |
| Resultado | Credenciais de longa duração com privilégio reduzidas em 95%; nenhum acesso externo não aprovado | |

## 9. Casos de uso corporativos

- Modelo de acesso humano único por Identity Center, com acesso elevado sob demanda.
- Biblioteca de SCPs, RCPs e limites de permissão versionados e testados.
- Programa de eliminação de chaves de longa duração e de redução de privilégios com Access Analyzer.

## 10. Normas e frameworks relevantes

- AWS Well-Architected (Gerenciamento de identidade e de permissões); CIS AWS Foundations Benchmark (seção de IAM); AWS FSBP (controles de IAM)
- NIST SP 800-53 Rev. 5 (AC e IA); NIST SP 800-63B; NIST SP 800-207; ISO/IEC 27002:2022 (5.15 a 5.18, 8.2 e 8.5)
- CSA CCM v4 (IAM); pasta 06 deste repositório

## 11. Checklist operacional: identidade na AWS

- [ ] Contas raiz com MFA resistente a phishing, sem chaves de acesso, e-mail controlado e alerta de uso; gestão centralizada do acesso raiz avaliada
- [ ] Acesso humano por IAM Identity Center federado, com MFA, sessões curtas e conjuntos de permissões por função; sem usuários IAM humanos
- [ ] Acesso privilegiado sob demanda, com aprovação e registro
- [ ] Sem chaves de acesso de longa duração; exceções documentadas, com rotação e alertas
- [ ] Políticas de privilégio mínimo, com condições; `iam:PassRole` restrito; sem `*` em ações e recursos de produção
- [ ] SCPs e RCPs testadas e aplicadas por UO; limites de permissão para delegação de IAM
- [ ] IAM Access Analyzer organizacional (acesso externo e não utilizado) com achados tratados; verificações de políticas no pipeline
- [ ] Relações de confiança com condições (organização, MFA e identificador externo); papéis de carga únicos e mínimos
- [ ] Revisão trimestral de acessos e de políticas

## 12. Referências

- AWS. IAM User Guide; IAM Identity Center; Policy evaluation logic; IAM Access Analyzer; Root user best practices (documentação vigente).
- AWS. Security best practices in IAM.
- Pastas 06, 07 e 12 deste repositório.
