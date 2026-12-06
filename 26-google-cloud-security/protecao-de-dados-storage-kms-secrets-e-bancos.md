# Proteção de Dados: Storage, KMS, Secrets e Bancos

> **Objetivo pedagógico:** proteger dados no Google Cloud: configurar o **Cloud Storage** (acesso uniforme, prevenção de acesso público, retenção e CMEK), gerir chaves no **Cloud KMS** (rotação, níveis de proteção, EKM e Autokey), usar o **Secret Manager**, proteger **BigQuery** (segurança por coluna e linha), **Cloud SQL** e outros bancos, **backups** (Backup and DR), classificar dados com **Sensitive Data Protection** e controlar o acesso do provedor (Access Transparency e Access Approval).

> **Segurança:** os comandos são de leitura, com identificadores fictícios. Alterações de acesso público e de criptografia podem interromper aplicações: inventarie os acessos antes e teste em homologação.

## 1. Cloud Storage

| Controle | Configuração recomendada | Risco que mitiga |
|---|---|---|
| **Prevenção de acesso público** | `publicAccessPrevention = enforced` por bucket e pela restrição organizacional `storage.publicAccessPrevention` | Exposição à internet |
| **Acesso uniforme em nível de bucket** | Habilitado (desabilita ACLs de objetos); controle somente por IAM | Permissões ambíguas |
| IAM com privilégio mínimo | Funções predefinidas (por exemplo, `objectViewer`) por grupo e conta de serviço; sem `allUsers` e `allAuthenticatedUsers` | Acesso indevido |
| Criptografia | Padrão do Google (todos os dados são criptografados em repouso); **CMEK** para dados restritos | Controle de chaves |
| Versionamento, **exclusão reversível** (*soft delete*) e retenção | Habilitar; política de retenção e **bloqueio de retenção** (*bucket lock*) para dados regulados e evidências (pasta 23, arquivo 2) | Exclusão e alteração |
| URLs assinadas | Validade curta, geradas por identidade mínima | Compartilhamento sem autenticação |
| Rede | Acesso por **VPC Service Controls**, Private Google Access e Private Service Connect (arquivo 5) | Acesso de redes não confiáveis |
| Registros | **Logs de acesso a dados** do Cloud Storage para buckets sensíveis (desabilitados por padrão) e logs de uso | Detecção e forense |
| Replicação e localização | Região única (`southamerica-east1`) ou conforme a residência | Residência de dados |

```bash
# Buckets: acesso público, acesso uniforme, versionamento e chave de criptografia — somente leitura
gcloud storage buckets list --format="table(name, location, iamConfiguration.publicAccessPrevention, iamConfiguration.uniformBucketLevelAccess.enabled, versioning.enabled, encryption.defaultKmsKeyName)"

# Política de IAM de um bucket (procurar allUsers e allAuthenticatedUsers) — somente leitura
gcloud storage buckets get-iam-policy gs://bucket-extratos-exemplo
```

## 2. Cloud KMS

| Controle | Prática |
|---|---|
| Hierarquia | Projeto de chaves **separado** dos projetos de dados; chaveiros (*key rings*) por ambiente e classificação; chaves por finalidade |
| **Autokey** | Provisionamento automático de chaves CMEK por recurso, com funções de uso e de administração separadas (confirme os serviços suportados) |
| Níveis de proteção | **Software**, **HSM** (módulos validados pelo FIPS 140-2/3, conforme a documentação) e **EKM** (chaves mantidas em um gerenciador externo ao Google) |
| **Rotação** | Rotação automática (período definido por classificação); a versão antiga continua apenas para descriptografar |
| Destruição | A destruição de versões é **agendada** (período padrão de 30 dias) e **pode ser restaurada** nesse período; restringir quem pode destruir (política de negação, arquivo 2) e alertar |
| Separação de funções | Administradores de chaves (`cloudkms.admin`) distintos dos usuários (`cryptoKeyEncrypterDecrypter`) |
| **Key Access Justifications** | Com EKM, a chave só é liberada ao Google com uma **justificativa** válida (por exemplo, acesso do cliente) |
| Restrições organizacionais | `gcp.restrictNonCmekServices` (exigir CMEK) e `gcp.restrictCmekCryptoKeyProjects` (chaves apenas de projetos aprovados) |
| Registros | Logs de auditoria de administração e, quando habilitados, de uso de chaves |

```bash
# Chaves: finalidade, estado da versão primária, rotação e nível de proteção — somente leitura
gcloud kms keys list --keyring=chaveiro-dados --location=southamerica-east1 \
  --format="table(name.basename(), purpose, primary.state, rotationPeriod, nextRotationTime, versionTemplate.protectionLevel)"

# Política de IAM de uma chave — somente leitura
gcloud kms keys get-iam-policy chave-extratos --keyring=chaveiro-dados --location=southamerica-east1
```

## 3. Secret Manager

| Controle | Prática |
|---|---|
| Segredos fora do código | Recuperação em tempo de execução pela identidade da carga (`roles/secretmanager.secretAccessor` por segredo) |
| Versões e rotação | Versões imutáveis; **agendas de rotação** com notificações (Pub/Sub) para disparar a rotação; desabilitar versões antigas |
| Criptografia | CMEK para segredos sensíveis |
| IAM em nível de segredo | Evitar permissões em nível de projeto para ler todos os segredos |
| Localização | Segredos regionais, quando exigido por residência |
| Registros | Logs de acesso a dados habilitados para acessos a segredos |

```bash
# Segredos e agendas de rotação (não exibe valores) — somente leitura
gcloud secrets list --format="table(name.basename(), createTime, rotation.nextRotationTime)"
```

## 4. BigQuery e bancos

| Serviço | Controles principais |
|---|---|
| **BigQuery** | IAM por projeto, conjunto de dados e tabela; **segurança em nível de coluna** (tags de política com Data Catalog), **segurança em nível de linha** (políticas de acesso a linhas), **mascaramento dinâmico de dados**, **visões autorizadas**; CMEK; VPC Service Controls; logs de auditoria de acesso a dados |
| **Cloud SQL** | IP **privado** (sem IP público), conexão pelo **Cloud SQL Auth Proxy** ou conectores, **autenticação do IAM** para bancos, TLS exigido, CMEK, proteção contra exclusão, backups e recuperação em ponto no tempo, sinalizadores de auditoria (por exemplo, `pgaudit`) |
| **Cloud Spanner, Firestore e Bigtable** | IAM em nível de banco, CMEK, acesso privado, backup e retenção |
| **AlloyDB** | IP privado, autenticação do IAM, CMEK e auditoria |
| Memorystore | Autenticação, TLS, acesso privado |

```bash
# Cloud SQL: IP público, SSL, backups e proteção contra exclusão — somente leitura
gcloud sql instances list --format="table(name, databaseVersion, settings.ipConfiguration.ipv4Enabled, settings.ipConfiguration.sslMode, settings.backupConfiguration.enabled, settings.deletionProtectionEnabled)"

# BigQuery: conjuntos de dados e controles de acesso (revisar acessos amplos) — somente leitura
bq ls --format=prettyjson --project_id=projeto-exemplo
bq show --format=prettyjson projeto-exemplo:conjunto_pagamentos | head -50
```

## 5. Backup e recuperação

| Controle | Prática |
|---|---|
| **Backup and DR Service** | Backups gerenciados de VMs, bancos e arquivos, em **cofres de backup** |
| **Imutabilidade** | Cofres com **retenção mínima imposta** (WORM), que impede a exclusão antes do prazo, inclusive por administradores |
| Isolamento | Cofres em projetos separados, com acesso restrito (projeto de recuperação) |
| Criptografia | Cofres com chaves CMEK |
| Testes de restauração | Periódicos, com registro (pasta 09, arquivo 5) |
| Replicação entre regiões | Conforme a residência e o RPO |

## 6. Classificação e descoberta: Sensitive Data Protection

| Capacidade | Descrição |
|---|---|
| **Descoberta** | Perfis de dados sensíveis em BigQuery, Cloud Storage, Cloud SQL e outros, com avaliação de risco por organização, pasta ou projeto |
| Inspeção | Detectores internos (por exemplo, CPF) e personalizados |
| **Desidentificação** | Mascaramento, tokenização e criptografia que preserva o formato |
| Integração | Tags e políticas de acesso por classificação; Security Command Center |

Cuidados: a descoberta **lê os dados**; avalie a base legal, restrinja os resultados e minimize a retenção (pasta 17, arquivo 6).

## 7. Controle do acesso do provedor

| Recurso | Descrição |
|---|---|
| **Access Transparency** | Registros das ações de pessoal do Google que acessam seu conteúdo |
| **Access Approval** | Aprovação explícita do cliente antes de acessos do Google ao conteúdo, com justificativa |
| **Key Access Justifications** | Justificativa para uso das chaves externas (EKM) |
| Assured Workloads | Controles de localização e de pessoal por regime |

## 8. Exemplo prático: proteção de dados de uma plataforma de pagamentos

| Item | Antes | Depois |
|---|---|---|
| Cloud Storage | 23 buckets públicos ou com ACLs | Prevenção de acesso público por política organizacional; acesso uniforme; perímetro de VPC Service Controls |
| Chaves | Criptografia padrão, sem controle | CMEK por classificação, projeto de chaves separado, rotação e política de negação para destruição |
| Segredos | Senhas em variáveis | Secret Manager com rotação e identidade da carga |
| Cloud SQL | 14 instâncias com IP público | IP privado, autenticação do IAM, TLS e proteção contra exclusão |
| BigQuery | Acesso amplo a tabelas com dados pessoais | Tags de política por coluna, mascaramento dinâmico e visões autorizadas |
| Backups | Sem imutabilidade | Backup and DR com cofre imutável em projeto de recuperação e teste trimestral |
| Classificação | Sem inventário | Perfis de dados sensíveis em 52 fontes; políticas aplicadas |
| Resultado | Superfície de exposição de dados reduzida em 93% | |

## 9. Casos de uso corporativos

- Módulos de IaC seguros por padrão para buckets, chaves, segredos e bancos.
- Estratégia de CMEK e EKM por classificação.
- Programa de acesso privado a serviços de dados com VPC Service Controls.

## 10. Normas e frameworks relevantes

- CIS Google Cloud Platform Foundation Benchmark (armazenamento, bancos e KMS); Architecture Framework (Proteção de dados)
- NIST SP 800-53 Rev. 5 (SC-12, SC-13, SC-28 e CP-9); NIST SP 800-57; ISO/IEC 27002:2022 (8.24, 8.13 e 5.34); ISO/IEC 27018:2019
- LGPD (art. 46); PCI DSS v4.0.1 (requisitos 3 e 4); pastas 09 e 10 deste repositório

## 11. Checklist operacional: proteção de dados no Google Cloud

- [ ] Cloud Storage: prevenção de acesso público e acesso uniforme impostos por política organizacional, CMEK quando exigido, versionamento, retenção e logs de acesso a dados
- [ ] Cloud KMS: projeto de chaves separado, rotação, administração e uso separados, destruição restrita e alertada
- [ ] Secret Manager com rotação, IAM por segredo e CMEK
- [ ] Bancos com IP privado, autenticação do IAM, TLS, proteção contra exclusão e auditoria; BigQuery com segurança por coluna e linha
- [ ] Backups imutáveis em projeto de recuperação, com testes de restauração
- [ ] Sensitive Data Protection com base legal e minimização
- [ ] Access Transparency e Access Approval quando exigido por regulação ou contrato
- [ ] Revisão trimestral das configurações de dados

## 12. Referências

- Google Cloud. Cloud Storage security; Cloud KMS; Secret Manager; BigQuery security; Cloud SQL security; Backup and DR; Sensitive Data Protection (documentação vigente).
- Pastas 09, 10 e 17 deste repositório.
