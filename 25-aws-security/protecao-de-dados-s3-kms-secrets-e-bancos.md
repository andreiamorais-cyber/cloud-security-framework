# Proteção de Dados: S3, KMS, Secrets Manager e Bancos

> **Objetivo pedagógico:** proteger dados na AWS: configurar o **Amazon S3** (bloqueio de acesso público, propriedade de objetos, políticas de bucket, criptografia, versionamento, Object Lock e endpoints de VPC), gerir chaves no **AWS KMS** (políticas de chave, rotação e proteção contra exclusão), usar o **Secrets Manager**, proteger **bancos** (RDS, Aurora e DynamoDB), **EBS** e **backups** (AWS Backup com bloqueio de cofre), classificar dados com o **Amazon Macie** e verificar as configurações com comandos de leitura.

> **Segurança:** os comandos são de leitura, com identificadores fictícios. Alterar políticas de bucket e de chave pode interromper aplicações: **inventarie os acessos antes** e teste em homologação.

## 1. Amazon S3

| Controle | Configuração recomendada | Risco que mitiga |
|---|---|---|
| **Bloqueio de acesso público** (*Block Public Access*) | Habilitar em **nível de conta** e de bucket (as quatro opções); proteger contra alteração por SCP (arquivo 3) | Exposição de dados à internet |
| Propriedade de objetos | `BucketOwnerEnforced` (**ACLs desabilitadas**): o dono do bucket é dono de todos os objetos | Permissões ambíguas por ACLs |
| Políticas de bucket | Privilégio mínimo; evitar `Principal: "*"` sem condições; condições `aws:PrincipalOrgID`, `aws:SourceVpce` e `aws:SecureTransport` | Acesso indevido e interceptação |
| Pontos de acesso (*access points*) | Políticas por aplicação, com restrição de rede (VPC) | Políticas de bucket complexas e amplas |
| Criptografia | **SSE-KMS** com chave gerenciada pelo cliente para dados restritos (com **S3 Bucket Keys** para reduzir custos e chamadas); SSE-S3 como mínimo; o S3 criptografa todos os objetos novos por padrão | Dados em repouso (pasta 10) |
| Versionamento e exclusão com MFA | Habilitar versionamento; **MFA Delete** em casos específicos | Exclusão e sobrescrita acidentais ou maliciosas |
| **Object Lock** | Modo de governança ou de conformidade para dados regulados e para evidências (pasta 23, arquivo 2) | Alteração e exclusão |
| Replicação | Entre regiões ou contas, conforme a residência; com criptografia e controle de acesso à réplica | Resiliência e residência |
| Registros | **Registros de acesso do servidor** do S3 e **eventos de dados do CloudTrail** para buckets sensíveis | Detecção e forense (pasta 13) |
| Endpoints de VPC | **Endpoint de gateway** para o S3, com políticas de endpoint restritivas | Acesso privado, sem a internet |
| Detecção | GuardDuty S3 Protection e Malware Protection para S3; Macie para dados sensíveis | Exfiltração e malware |
| Ciclo de vida | Regras de retenção e de exclusão conforme a política (pasta 09, arquivo 5) | Retenção excessiva |
| Inventário e classificação | S3 Inventory, Storage Lens e Macie | Visibilidade |

### Exemplo de política de bucket: exigir TLS e restringir à organização

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NegarTransporteSemTLS",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::bucket-extratos-exemplo",
        "arn:aws:s3:::bucket-extratos-exemplo/*"
      ],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    },
    {
      "Sid": "RestringirAOrganizacao",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::bucket-extratos-exemplo",
        "arn:aws:s3:::bucket-extratos-exemplo/*"
      ],
      "Condition": {
        "StringNotEqualsIfExists": { "aws:PrincipalOrgID": "o-exemplo12345" },
        "BoolIfExists": { "aws:PrincipalIsAWSService": "false" }
      }
    }
  ]
}
```

O exemplo nega acessos fora da organização e sem TLS; serviços da AWS e parceiros que precisam acessar o bucket exigem **exceções específicas** (por exemplo, por `aws:SourceAccount`). Para a criptografia, prefira configurar a **criptografia padrão do bucket** com SSE-KMS (o modelo do arquivo 3), em vez de políticas que exijam cabeçalhos em cada gravação, que podem bloquear escritas legítimas.

```bash
# Bloqueio de acesso público em nível de conta (todas as quatro opções) — somente leitura
aws s3control get-public-access-block --account-id 111122223333

# Estado de bucket: exposição, criptografia, versionamento e política — somente leitura
aws s3api get-bucket-policy-status --bucket bucket-extratos-exemplo
aws s3api get-public-access-block --bucket bucket-extratos-exemplo
aws s3api get-bucket-encryption --bucket bucket-extratos-exemplo
aws s3api get-bucket-versioning --bucket bucket-extratos-exemplo
aws s3api get-bucket-ownership-controls --bucket bucket-extratos-exemplo

# Lista de buckets (ponto de partida do inventário) — somente leitura
aws s3api list-buckets --query "Buckets[].Name" --output text
```

## 2. AWS KMS

O KMS gerencia **chaves de criptografia**. A **política da chave** é o **principal mecanismo de controle de acesso**: sem a permissão na política (ou via concessões), a chave não pode ser usada, mesmo com permissões de IAM.

| Controle | Prática |
|---|---|
| Chaves gerenciadas pelo cliente | Para dados regulados e quando é necessário controlar acesso, rotação e revogação; as chaves gerenciadas pela AWS são adequadas para casos gerais |
| Política da chave | Privilégio mínimo; separar **administradores da chave** (gerenciam) de **usuários da chave** (usam); sem `Principal: "*"`; condições `kms:ViaService`, `aws:PrincipalOrgID` e `kms:CallerAccount` |
| Rotação | Habilitar a **rotação automática** das chaves simétricas gerenciadas pelo cliente (o período é configurável, conforme a documentação vigente) |
| Proteção contra exclusão | A exclusão de chave tem **janela de espera de 7 a 30 dias**; alertar em `ScheduleKeyDeletion` e `DisableKey` (arquivo 7); restringir essas ações por SCP e por MFA |
| Chaves multirregião | Quando necessário para recuperação ou replicação; avaliar a residência |
| Armazenamento de chaves externo e CloudHSM | Requisitos de conformidade e de controle extra (pasta 10) |
| Contexto de criptografia | Vincula o uso da chave a atributos (por exemplo, recurso e finalidade), melhorando a auditoria |
| Concessões (*grants*) | Delegação temporária de uso; revisar concessões amplas |
| Registros | Todo uso da chave é registrado no CloudTrail: monitorar usos anômalos |
| Separação por classificação e ambiente | Chaves distintas por aplicação, por ambiente e por classificação de dados |

```bash
# Chaves gerenciadas pelo cliente: estado, rotação e gestor — somente leitura
aws kms list-keys --query "Keys[].KeyId" --output text | tr '\t' '\n' | while read chave; do
  aws kms describe-key --key-id "$chave" --query "KeyMetadata.{id:KeyId, gestor:KeyManager, estado:KeyState, origem:Origin, multiRegiao:MultiRegion}" --output json
  aws kms get-key-rotation-status --key-id "$chave" 2>/dev/null
done

# Política de uma chave (revisar principais e condições) — somente leitura
aws kms get-key-policy --key-id ID-DA-CHAVE --policy-name default --query Policy --output text
```

## 3. Secrets Manager e Parameter Store

| Controle | Prática |
|---|---|
| Segredos fora do código e das imagens | Recuperação em tempo de execução pela identidade da carga (pasta 18, arquivo 6) |
| **Rotação automática** | Para credenciais de bancos e de serviços integrados, com funções de rotação; períodos curtos |
| Criptografia | Chave KMS gerenciada pelo cliente para segredos sensíveis |
| Políticas de recurso | Restringir quais identidades e contas leem cada segredo; condições de organização |
| Replicação entre regiões | Para resiliência, conforme a residência |
| Registros | Acessos no CloudTrail; alertas de leituras incomuns |
| Parameter Store | Parâmetros e segredos simples (tipo `SecureString`); para segredos com rotação, usar o Secrets Manager |
| Certificados | **AWS Certificate Manager (ACM)** com renovação automática; certificados privados com a CA privada, quando necessário |

```bash
# Segredos: rotação habilitada e última rotação (não exibe valores) — somente leitura
aws secretsmanager list-secrets --query "SecretList[].[Name,RotationEnabled,LastRotatedDate,KmsKeyId]" --output table
```

## 4. Bancos de dados

| Serviço | Controles principais |
|---|---|
| **Amazon RDS e Aurora** | Criptografia em repouso (KMS), **não publicamente acessível**, em sub-redes privadas; grupos de segurança restritos; **autenticação do IAM** quando possível; proteção contra exclusão; backups automáticos com retenção; SSL/TLS obrigatório; registros de auditoria exportados ao CloudWatch; Multi-AZ; **gerenciamento de senhas do administrador pelo Secrets Manager**; GuardDuty RDS Protection |
| **Amazon DynamoDB** | Criptografia em repouso (por padrão), políticas de IAM com condições por chave de partição (controle fino), pontos de extremidade de VPC, backup pontual (PITR), proteção contra exclusão |
| **ElastiCache, MemoryDB e OpenSearch** | Criptografia em trânsito e em repouso, autenticação (IAM ou AUTH), acesso privado em VPC, políticas de domínio restritivas (OpenSearch) |
| **Redshift** | Criptografia, acesso privado, registro de auditoria, IAM e perfis |
| Serviços de mensagens (SQS, SNS) e streaming | Políticas de recurso restritivas, criptografia com KMS, endpoints de VPC |

```bash
# RDS: criptografia, acesso público, autenticação do IAM, proteção contra exclusão e retenção de backup — somente leitura
aws rds describe-db-instances --query "DBInstances[].[DBInstanceIdentifier,StorageEncrypted,PubliclyAccessible,IAMDatabaseAuthenticationEnabled,DeletionProtection,BackupRetentionPeriod,MultiAZ]" --output table

# DynamoDB: criptografia e backup contínuo de uma tabela — somente leitura
aws dynamodb describe-table --table-name tabela-extratos --query "Table.SSEDescription"
aws dynamodb describe-continuous-backups --table-name tabela-extratos --query "ContinuousBackupsDescription.PointInTimeRecoveryDescription"
```

## 5. EBS, instantâneos e criptografia por padrão

| Controle | Prática |
|---|---|
| Criptografia de EBS por padrão | Habilitar **por região** (ou por política declarativa na organização) |
| Chaves | KMS gerenciado pelo cliente para volumes e instantâneos sensíveis |
| Instantâneos e AMIs | **Bloquear o compartilhamento público** (bloqueio de acesso público a instantâneos e a AMIs) e monitorar o compartilhamento com contas externas |
| Compartilhamento entre contas | Apenas com contas da organização; para forense, com procedimento (pasta 23, arquivo 3) |
| Instantâneos criptografados | Compartilhamento exige chave gerenciada pelo cliente com política que permita o uso |

```bash
# Criptografia de EBS por padrão na região — somente leitura
aws ec2 get-ebs-encryption-by-default
aws ec2 get-snapshot-block-public-access-state
aws ec2 get-image-block-public-access-state
```

## 6. Backup e recuperação (AWS Backup)

| Controle | Prática |
|---|---|
| Planos de backup centralizados | Políticas de backup da organização aplicadas por UO e por etiquetas |
| **Vault Lock** | Torna o cofre **imutável** (WORM): impede a exclusão e a alteração de retenção, inclusive por administradores, nos modos de governança ou de conformidade |
| **Cofres logicamente isolados** (*logically air-gapped*) | Cofres isolados, compartilháveis com contas de recuperação, protegidos contra comprometimento da conta de origem |
| Cópia entre contas e regiões | Backups copiados para uma **conta de recuperação** separada, com acesso restrito |
| Criptografia | Cofres com chaves KMS dedicadas |
| Testes de restauração | Periódicos, com registro (pasta 09, arquivo 5) |
| Alertas | Notificação de falhas e de exclusões |

```bash
# Cofres de backup e configuração de bloqueio — somente leitura
aws backup list-backup-vaults --query "BackupVaultList[].[BackupVaultName,Locked,EncryptionKeyArn]" --output table
```

## 7. Classificação e descoberta: Amazon Macie

| Capacidade | Descrição |
|---|---|
| Descoberta automática de dados sensíveis no S3 | Identificadores gerenciados (por exemplo, dados pessoais e credenciais) e identificadores personalizados |
| Inventário e avaliação de segurança de buckets | Exposição pública, criptografia, compartilhamento e replicação |
| Achados | Dados sensíveis encontrados e alterações de política |
| Administração organizacional | Conta delegada com agregação de achados |
| Integração | Security Hub e EventBridge |

Cuidados: a descoberta **lê os dados** para classificá-los; avalie a base legal, restrinja o acesso aos resultados e minimize a retenção das amostras (pasta 17, arquivo 6).

## 8. Exemplo prático: proteção de dados de uma plataforma de pagamentos

| Item | Antes | Depois |
|---|---|---|
| S3 | 31 buckets com acesso público ou ACLs; sem bloqueio em nível de conta | Bloqueio de acesso público em todas as contas (protegido por SCP); ACLs desabilitadas; RCP de perímetro de dados; endpoints de VPC |
| Criptografia | Padrão do serviço, sem controle de chaves | SSE-KMS com chaves por classificação, rotação habilitada e políticas de chave mínimas |
| KMS | Chaves com `Principal: "*"` condicionado apenas por IAM | Políticas com administradores e usuários separados; alertas em `ScheduleKeyDeletion` |
| Segredos | Senhas de bancos em variáveis e arquivos | Secrets Manager com rotação de 30 dias; identidade da carga |
| Bancos | 6 instâncias de RDS publicamente acessíveis; sem criptografia em 3 | Acesso privado, criptografia, autenticação do IAM e proteção contra exclusão |
| Backups | Sem imutabilidade; exclusão possível | AWS Backup com Vault Lock e cofre isolado em conta de recuperação; teste trimestral |
| Classificação | Sem inventário | Macie identificou 44 buckets com dados pessoais; políticas e retenção aplicadas |
| Resultado | Superfície de exposição de dados reduzida em 94%; em um teste de intrusão, credenciais de aplicação comprometidas não conseguiram ler dados fora da VPC e da organização | |

## 9. Casos de uso corporativos

- Módulos de IaC seguros por padrão para S3, KMS, bancos e backups.
- Programa de bloqueio de acesso público e de perímetro de dados com SCPs e RCPs.
- Estratégia de chaves gerenciadas pelo cliente por classificação.

## 10. Normas e frameworks relevantes

- AWS FSBP (S3, KMS, RDS, EBS e DynamoDB); CIS AWS Foundations Benchmark (armazenamento, criptografia e RDS); Well-Architected (Proteção de dados)
- NIST SP 800-53 Rev. 5 (SC-12, SC-13, SC-28 e CP-9); NIST SP 800-57; ISO/IEC 27002:2022 (8.24, 8.13 e 5.34)
- LGPD (art. 46); PCI DSS v4.0.1 (requisitos 3 e 4); pastas 09 e 10 deste repositório

## 11. Checklist operacional: proteção de dados na AWS

- [ ] S3: bloqueio de acesso público em conta e bucket (protegido por SCP), ACLs desabilitadas, políticas com condições, TLS, criptografia SSE-KMS, versionamento, Object Lock quando exigido, endpoints de VPC e registros
- [ ] KMS: chaves gerenciadas pelo cliente por classificação, políticas mínimas, rotação, alertas de exclusão e de desabilitação
- [ ] Secrets Manager com rotação, chaves KMS e políticas de recurso; segredos fora do código
- [ ] Bancos: criptografia, acesso privado, autenticação do IAM, proteção contra exclusão, backups e registros
- [ ] EBS com criptografia por padrão; bloqueio de compartilhamento público de instantâneos e de AMIs
- [ ] AWS Backup com Vault Lock, cofre isolado, conta de recuperação e testes de restauração
- [ ] Macie e classificação, respeitando a base legal e a minimização
- [ ] Replicação e backups compatíveis com a residência de dados
- [ ] Revisão trimestral das configurações de dados

## 12. Referências

- AWS. Amazon S3 Security Best Practices; AWS KMS Best Practices; AWS Secrets Manager; AWS Backup (Vault Lock); Amazon Macie (documentação vigente).
- AWS. Data protection in Amazon RDS e DynamoDB.
- Pastas 09, 10 e 17 deste repositório.
