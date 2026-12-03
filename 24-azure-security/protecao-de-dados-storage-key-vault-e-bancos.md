# Proteção de Dados: Storage, Key Vault e Bancos

> **Objetivo pedagógico:** proteger dados no Azure: configurar **contas de armazenamento** (sem acesso público e sem chaves compartilhadas, com autenticação pelo Entra ID, rede privada, SAS controlado, exclusão suave, versionamento e imutabilidade), proteger **Key Vault** (RBAC, proteção contra exclusão, acesso privado e registros), configurar **bancos** (Azure SQL, Cosmos DB e outros) com autenticação do Entra, TDE e auditoria, escolher o modelo de **criptografia** (chaves da plataforma ou do cliente), proteger **backups** (Azure Backup com cofres imutáveis) e classificar dados com o **Microsoft Purview**.

> **Segurança:** os comandos são de leitura, com identificadores fictícios. Desabilitar acesso público ou chaves compartilhadas pode interromper aplicações: **inventarie os acessos antes** e teste em homologação.

## 1. Contas de armazenamento (Azure Storage)

| Controle | Configuração recomendada | Risco que mitiga |
|---|---|---|
| Acesso público a *blobs* | `allowBlobPublicAccess = false` (em nível da conta) | Exposição de dados à internet |
| Chave compartilhada | `allowSharedKeyAccess = false`; usar **Entra ID** e RBAC para acessar dados | Chaves de conta com poder total e sem rastreabilidade por identidade |
| Autenticação pelo Entra | `defaultToOAuthAuthentication = true`; funções como *Storage Blob Data Reader* e *Contributor* | Controle por identidade e por condição (ABAC) |
| Tokens SAS | Preferir **SAS de delegação de usuário** (assinado com credenciais do Entra); validade curta; políticas de acesso armazenadas; **política de expiração de SAS** | SAS de longa duração e amplos |
| TLS | `minimumTlsVersion = TLS1_2` ou superior; `supportsHttpsTrafficOnly = true` | Interceptação |
| Rede | Regra padrão `Deny`; **pontos de extremidade privados**; desabilitar acesso pela rede pública quando possível | Acesso de redes não confiáveis |
| Exclusão suave, versionamento e restauração | Habilitar para *blobs* e contêineres | Exclusão acidental ou maliciosa |
| Imutabilidade (WORM) | Políticas de imutabilidade e retenção legal para dados regulados e evidências (pasta 23, arquivo 2) | Alteração e exclusão |
| Criptografia | Chaves da Microsoft (padrão) ou **chaves gerenciadas pelo cliente** no Key Vault, quando exigido | Controle de chaves |
| Criptografia de infraestrutura | Camada adicional (dupla criptografia), para requisitos específicos | Defesa em profundidade |
| Registros | Configurações de diagnóstico para leitura, escrita e exclusão; envio ao Log Analytics | Detecção e forense |
| Proteção avançada | Defender for Storage (detecção de ameaças e verificação de malware, conforme o plano) | Malware e atividade anômala |
| Replicação | Redundância geográfica confirmada contra requisitos de residência | Localização dos dados |

```bash
# Configuração de segurança das contas de armazenamento (acesso público, chave compartilhada, TLS, rede e criptografia) — somente leitura
az storage account list --query "[].{nome:name, grupo:resourceGroup, publico:allowBlobPublicAccess, chaveCompartilhada:allowSharedKeyAccess, tlsMinimo:minimumTlsVersion, redePublica:publicNetworkAccess, regraPadraoRede:networkRuleSet.defaultAction, chaveCriptografia:encryption.keySource}" --output table

# Propriedades de proteção de dados de blobs (exclusão suave e versionamento) — somente leitura
az storage account blob-service-properties show --account-name stextratos01 --resource-group rg-pagamentos \
  --query "{exclusaoSuaveBlobs:deleteRetentionPolicy, versionamento:isVersioningEnabled, exclusaoSuaveContainers:containerDeleteRetentionPolicy}"
```

## 2. Azure Key Vault e Managed HSM

O Key Vault armazena **segredos, chaves e certificados**. Seu comprometimento afeta tudo que depende deles: proteja-o como um ativo crítico.

| Controle | Prática |
|---|---|
| Modelo de permissões | **RBAC do Azure** (em vez de políticas de acesso do cofre): permissões por identidade, com PIM e auditoria |
| Funções mínimas | *Key Vault Secrets User* (leitura de segredos), *Crypto User* (uso de chaves), *Administrator* apenas para administradores |
| Exclusão suave e **proteção contra expurgo** | Habilitar ambas: impedem a exclusão permanente de itens por período de retenção |
| Acesso à rede | Desabilitar o acesso público ou restringir por firewall; **ponto de extremidade privado** |
| Separação por aplicação e ambiente | Cofres distintos por aplicação, por ambiente e por criticidade |
| Chaves críticas | **Managed HSM** (HSM dedicado, com validação FIPS 140-3 nível 3, conforme a documentação) ou cofres Premium (chaves protegidas por HSM) para requisitos regulatórios |
| Rotação | Rotação automática de chaves e de segredos; certificados com renovação automática |
| Identidades | Aplicações acessam por **identidades gerenciadas**, sem segredos para acessar o cofre |
| Registros | Configuração de diagnóstico enviando eventos de auditoria ao Log Analytics; alertas para acessos incomuns e para exclusões |
| Bloqueios | `CanNotDelete` no recurso do cofre |
| Backup | Backup de chaves e de segredos críticos, com acesso restrito |

```bash
# Configuração de segurança dos cofres de chaves (RBAC, proteção contra expurgo, exclusão suave, rede) — somente leitura
az keyvault list --query "[].name" --output tsv | while read cofre; do
  az keyvault show --name "$cofre" \
    --query "{nome:name, rbac:properties.enableRbacAuthorization, protecaoContraExpurgo:properties.enablePurgeProtection, exclusaoSuave:properties.enableSoftDelete, redePublica:properties.publicNetworkAccess, regraRede:properties.networkAcls.defaultAction}" \
    --output json
done
```

## 3. Bancos de dados

### 3.1 Azure SQL e instâncias gerenciadas

| Controle | Prática |
|---|---|
| Autenticação | **Somente Microsoft Entra** (desabilitar autenticação SQL), com administrador do Entra e identidades gerenciadas das aplicações |
| Rede | Acesso por **ponto de extremidade privado**; desabilitar o acesso por rede pública; regras de firewall mínimas |
| Criptografia | TDE (criptografia transparente de dados) habilitada, com **chave gerenciada pelo cliente** quando exigido; Always Encrypted para colunas sensíveis |
| TLS | Versão mínima TLS 1.2 |
| Auditoria | Auditoria do servidor e do banco enviada ao Log Analytics ou ao armazenamento imutável |
| Detecção de ameaças | Defender for SQL (detecção de injeção, de acessos anômalos e de vulnerabilidades) |
| Avaliação de vulnerabilidades | Verificações de configuração e de permissões |
| Mascaramento e segurança em nível de linha | Mascaramento dinâmico de dados e filtros por linha, conforme o caso (pasta 09, arquivo 4) |
| Backup e retenção | Retenção de curto e de longo prazo; replicação geográfica conforme a residência |

```bash
# Servidores SQL: autenticação somente Entra, TLS mínimo e acesso por rede pública — somente leitura
az sql server list --query "[].{nome:name, grupo:resourceGroup, tlsMinimo:minimalTlsVersion, redePublica:publicNetworkAccess}" --output table
az sql server ad-only-auth get --resource-group rg-dados --name sql-relatorios

# TDE de um banco (estado da criptografia transparente) — somente leitura
az sql db tde show --resource-group rg-dados --server sql-relatorios --database bd-relatorios
```

### 3.2 Cosmos DB, PostgreSQL, MySQL e outros

| Serviço | Pontos de atenção |
|---|---|
| Azure Cosmos DB | Desabilitar autenticação por chave (`disableLocalAuth`) e usar RBAC do Entra; ponto de extremidade privado; chaves gerenciadas pelo cliente; backup contínuo |
| Azure Database for PostgreSQL e MySQL (servidor flexível) | Autenticação do Entra; acesso privado; TLS; auditoria e registros enviados ao Log Analytics; chaves do cliente |
| Azure Cache for Redis | Autenticação do Entra quando disponível; acesso privado; TLS; sem porta não criptografada |
| Serviços de mensagens e de análise (Service Bus, Event Hubs, Synapse, Data Factory) | Identidades gerenciadas, acesso privado, desabilitar autenticação por chaves quando possível |

## 4. Modelos de criptografia

| Camada | Opção | Observações |
|---|---|---|
| Armazenamento e bancos (em repouso) | **Chaves gerenciadas pela plataforma** (padrão) ou **chaves gerenciadas pelo cliente** no Key Vault ou no Managed HSM | CMK dá controle sobre o acesso e a revogação, mas aumenta a responsabilidade operacional (rotação, disponibilidade e permissões); alinhar com a pasta 10 |
| Discos de máquinas virtuais | Criptografia do lado do servidor (padrão); **criptografia no host** (*encryption at host*) para incluir discos temporários e caches; discos confidenciais para computação confidencial; o Azure Disk Encryption (baseado em BitLocker e dm-crypt) é uma opção mais antiga: confirme a recomendação vigente | Escolher conforme o requisito |
| Em trânsito | TLS 1.2 ou superior; HTTPS obrigatório; proteção de conexões com Private Link | Pasta 10, arquivo 4 |
| Em uso | **Computação confidencial** (VMs, contêineres e serviços compatíveis) | Dados sensíveis em ambientes com requisitos elevados (pasta 10, arquivo 6) |
| Colunas e campos | Always Encrypted e criptografia no cliente | Segredos de negócio e dados pessoais críticos |

## 5. Backup e recuperação

| Controle | Prática |
|---|---|
| **Azure Backup** com cofres dos Serviços de Recuperação ou cofres de Backup | Backup de VMs, bancos, arquivos e blobs |
| Exclusão suave e **cofres imutáveis** | Impedem a exclusão ou a redução de retenção de backups, inclusive por contas comprometidas |
| Autorização multiusuário (*Resource Guard*) | Operações críticas (excluir backups e reduzir retenção) exigem aprovação de um segundo administrador em outro escopo |
| Isolamento | Cofres em assinaturas de gestão ou de recuperação, com acesso restrito |
| Criptografia | Backups criptografados, inclusive com chaves do cliente quando exigido |
| Testes de restauração | Periódicos, com registro (pasta 09, arquivo 5) |
| Replicação entre regiões | Conforme a residência de dados e o RPO |
| Azure Site Recovery | Replicação de cargas para recuperação de desastres |

## 6. Classificação e descoberta: Microsoft Purview

| Capacidade | Uso |
|---|---|
| Mapa de dados e catálogo | Inventário de fontes de dados (armazenamento, bancos e SaaS) |
| Classificação automática | Identificação de dados pessoais e sensíveis (por exemplo, CPF) por classificadores internos e personalizados |
| Rótulos de sensibilidade | Aplicação de rótulos e de proteção a arquivos e a e-mails |
| Prevenção contra perda de dados (DLP) | Políticas para impedir o compartilhamento indevido |
| Gestão de risco interno e de conformidade | Políticas de retenção, descoberta eletrônica e conformidade |
| Integração com o Defender for Cloud | Contexto de sensibilidade na priorização (Defender CSPM) |

Cuidados: a descoberta **lê os dados** para classificá-los; avalie a base legal, restrinja o acesso aos resultados e minimize a retenção das amostras (pasta 17, arquivo 6).

## 7. Exemplo prático: proteção de dados de uma plataforma de pagamentos

| Item | Antes | Depois |
|---|---|---|
| Armazenamento | 58 contas com acesso por rede pública; 22 com chaves compartilhadas em uso | Acesso público a blobs desabilitado em todas; 0 com chaves compartilhadas em produção; pontos de extremidade privados |
| SAS | Tokens de conta com validade de 1 ano em uso | SAS de delegação de usuário com validade de horas; política de expiração; auditoria de geração |
| Key Vault | 14 cofres com políticas de acesso amplas, sem proteção contra expurgo | RBAC, proteção contra expurgo, acesso privado; Managed HSM para as chaves de pagamentos |
| Bancos | Autenticação SQL com senhas compartilhadas; acesso por rede pública | Autenticação somente Entra; identidades gerenciadas; pontos de extremidade privados; TDE com chave do cliente e auditoria |
| Backups | Backups sem imutabilidade; exclusão possível por administradores | Cofres imutáveis, autorização multiusuário e teste trimestral de restauração |
| Classificação | Sem inventário | Purview identificou 34 fontes com dados pessoais; rótulos e políticas aplicadas |
| Resultado | Superfície de exposição de dados reduzida em 92%; em um teste de intrusão, não foi possível acessar dados a partir de credenciais de aplicação comprometidas fora das redes privadas | |

## 8. Casos de uso corporativos

- Padrões de contas de armazenamento, cofres e bancos como módulos de IaC seguros por padrão.
- Programa de eliminação de chaves compartilhadas e de segredos em favor de identidades gerenciadas.
- Estratégia de criptografia com chaves do cliente para dados regulados.

## 9. Normas e frameworks relevantes

- Microsoft Cloud Security Benchmark (Proteção de dados e Gerenciamento de chaves); CIS Microsoft Azure Foundations Benchmark (armazenamento, bancos e Key Vault)
- NIST SP 800-53 Rev. 5 (SC-12, SC-13, SC-28 e CP-9); NIST SP 800-57; ISO/IEC 27002:2022 (8.24, 8.13 e 5.34)
- LGPD (art. 46); PCI DSS v4.0.1 (requisitos 3 e 4); pastas 09 e 10 deste repositório

## 10. Checklist operacional: proteção de dados no Azure

- [ ] Contas de armazenamento: acesso público e chave compartilhada desabilitados, Entra ID e RBAC, TLS 1.2, rede privada, exclusão suave, versionamento e registros
- [ ] SAS de delegação de usuário, com validade curta e política de expiração; auditoria de geração
- [ ] Key Vault: RBAC, proteção contra expurgo, acesso privado, registros e alertas; cofres separados; HSM para chaves críticas
- [ ] Bancos: autenticação somente Entra, acesso privado, TLS, TDE (com chave do cliente quando exigido), auditoria e Defender
- [ ] Modelo de criptografia definido por classificação de dados (plataforma ou cliente; no host; confidencial)
- [ ] Backups com cofres imutáveis, autorização multiusuário, isolamento e testes de restauração
- [ ] Classificação e rótulos com Purview, respeitando a base legal e a minimização
- [ ] Redundância e replicação compatíveis com a residência de dados
- [ ] Revisão trimestral das configurações de dados

## 11. Referências

- Microsoft. Azure Storage security guide; Azure Key Vault security; Azure SQL security; Azure Backup (documentação vigente).
- Microsoft. Microsoft Purview (documentação).
- Pastas 09, 10 e 17 deste repositório.
