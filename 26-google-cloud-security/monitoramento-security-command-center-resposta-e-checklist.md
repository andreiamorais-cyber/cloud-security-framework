# Monitoramento, Security Command Center, Resposta e Checklist

> **Objetivo pedagógico:** operar a segurança no Google Cloud: configurar os **Cloud Audit Logs** e a agregação de registros, usar o **Security Command Center (SCC)** e o **Google Security Operations**, aplicar um **catálogo de detecções**, executar **respostas e preservação de evidências** específicas do Google Cloud, definir **indicadores** e usar um **checklist** completo de segurança no Google Cloud.

> **Nota:** edições e capacidades do SCC (Standard, Premium e Enterprise) e do Google Security Operations mudam com frequência: **confirme na documentação vigente**. Os comandos que **alteram o estado** estão sinalizados e destinam-se a incidentes autorizados ou a laboratório (pastas 22 e 23). Os identificadores são fictícios.

## 1. Cloud Audit Logs e agregação

| Tipo de log | Conteúdo | Observações |
|---|---|---|
| **Admin Activity** | Operações de **gerenciamento** (criar, alterar e excluir recursos e políticas) | **Sempre habilitado**, sem custo e **não pode ser desabilitado**; retenção padrão de 400 dias no bucket `_Required` |
| **Data Access** | Leitura de dados e de metadados e escrita de dados | **Desabilitado por padrão** (exceto no BigQuery): **habilitar** para serviços e projetos sensíveis (Cloud Storage, KMS, Secret Manager, IAM e bancos); volume e custo elevados |
| **System Event** | Ações automáticas do Google | Sempre habilitado |
| **Policy Denied** | Acessos negados por política (por exemplo, VPC Service Controls) | Habilitado por padrão |
| Logs de plataforma | Fluxos de VPC, firewall, DNS, balanceadores, Cloud Armor, GKE e aplicações | Habilitar e centralizar (arquivos 5 e 6) |
| **Access Transparency** | Ações do pessoal do Google | Conforme a contratação (arquivo 4) |

Arquitetura recomendada: **coletores agregados** (*aggregated sinks*) na **organização** ou nas **pastas**, enviando os registros para um **projeto de registros dedicado** (buckets de log com **retenção definida e bloqueada**, conjuntos de dados do BigQuery e armazenamento com bloqueio de retenção), com acesso restrito e envio ao SIEM (pasta 13, arquivo 3; pasta 23, arquivo 2). Os logs do bucket `_Default` têm retenção padrão curta (30 dias): **configure a retenção** conforme a política.

```bash
# Coletores de registros da organização (destino, filtro e inclusão de filhos) — somente leitura
gcloud logging sinks list --organization=123456789012 --format="table(name, destination, filter, includeChildren)"

# Buckets de log e retenção — somente leitura
gcloud logging buckets list --location=global --format="table(name, retentionDays, locked)"

# Configuração de auditoria do projeto (quais serviços têm Data Access habilitado) — somente leitura
gcloud projects get-iam-policy projeto-exemplo --format="yaml(auditConfigs)"
```

## 2. Security Command Center

| Capacidade | Descrição |
|---|---|
| **Security Health Analytics** | Verificação contínua de configurações incorretas em recursos (acesso público, firewalls abertos, chaves de contas de serviço, falta de criptografia e outras) |
| **Event Threat Detection** | Detecção de ameaças a partir de logs (por exemplo, atividade anômala de IAM e uso indevido de credenciais) |
| **Container Threat Detection** e **VM Threat Detection** | Detecção em execução em clusters do GKE e em VMs |
| **Rapid Vulnerability Detection** e Web Security Scanner | Vulnerabilidades em endpoints e aplicações |
| Simulação de **caminhos de ataque** e **combinações tóxicas** | Priorização por exposição e por contexto (pasta 17, arquivo 4), nas edições aplicáveis |
| **Conformidade** | Verificações mapeadas a CIS, NIST SP 800-53, PCI DSS e outros |
| Sensitive Data Protection | Contexto de dados sensíveis na priorização |
| **CIEM e multinuvem** | Gestão de direitos de acesso e cobertura de AWS e Azure (edição Enterprise; confirme) |
| Integrações | Exportação para o Logging, Pub/Sub, BigQuery e SIEM; notificações e automação |
| Gestão de achados | Estados ativo e inativo, silenciamento por regras, marcas de segurança e atribuição |

```bash
# Achados ativos de severidade alta ou crítica (confirme a sintaxe vigente do comando, que evolui por versão da API) — somente leitura
gcloud scc findings list 123456789012 --location=global \
  --filter='state="ACTIVE" AND (severity="HIGH" OR severity="CRITICAL")' \
  --format="table(finding.category, finding.resourceName, finding.severity)" --limit=20
```

## 3. Google Security Operations

| Capacidade | Descrição |
|---|---|
| SIEM nativo da nuvem | Ingestão em larga escala de registros do Google Cloud e de outras fontes, normalização, regras de detecção e pesquisa |
| SOAR | Playbooks de resposta e gestão de casos |
| Inteligência de ameaças | Integração de inteligência (por exemplo, da Mandiant) e enriquecimento |
| Alternativas | SIEMs de terceiros alimentados por Pub/Sub e BigQuery |

## 4. Catálogo de detecções para o Google Cloud

| ID | Detecção | Evento nos Audit Logs (método) | ATT&CK (referência) | Resposta sugerida |
|---|---|---|---|---|
| GCP-001 | Alteração de política de IAM concedendo Owner, Editor ou funções de administração | `SetIamPolicy` | T1098 | Verificar aprovação; reverter se indevido |
| GCP-002 | Criação de chave de conta de serviço | `google.iam.admin.v1.CreateServiceAccountKey` | T1098.001 | Verificar quem e por quê; remover |
| GCP-003 | Criação de conta de serviço ou uso de personificação em volume | `CreateServiceAccount`, `GenerateAccessToken` | T1078.004 | Investigar |
| GCP-004 | Alteração ou exclusão de coletores de registros e de buckets de log | `DeleteSink`, `UpdateSink`, `DeleteBucket` | T1562.008 | Tratar como incidente |
| GCP-005 | Alteração de política organizacional | `SetOrgPolicy`, `UpdatePolicy` | T1562 | Reverter; investigar |
| GCP-006 | Regra de firewall aberta à internet | `compute.firewalls.insert`, `compute.firewalls.patch` | T1562.007 | Reverter; investigar |
| GCP-007 | Bucket tornado público ou com `allUsers` | `storage.setIamPermissions` | T1530 | Reverter; avaliar exposição |
| GCP-008 | Destruição ou desabilitação de versões de chaves do KMS | `DestroyCryptoKeyVersion`, `UpdateCryptoKeyVersion` | T1485, T1490 | Restaurar a versão; investigar |
| GCP-009 | Compartilhamento de imagens ou de instantâneos com identidades externas | `compute.images.setIamPolicy`, `compute.snapshots.setIamPolicy` | T1537 | Investigar exfiltração |
| GCP-010 | Alteração de metadados de VM (chaves SSH ou scripts de inicialização) | `compute.instances.setMetadata` | T1098.004, T1059 | Verificar autorização |
| GCP-011 | Violação do VPC Service Controls (modo de teste ou imposto) | Logs de `policy` (violação de perímetro) | T1567, T1537 | Investigar identidade, origem e destino |
| GCP-012 | Criação de recursos em regiões não aprovadas ou picos de custo | `compute.instances.insert` e outros | T1496 | Investigar mineração e abuso |
| GCP-013 | Uso de credenciais de conta de serviço fora do padrão (origem nova, listagem em massa) | Achados do Event Threat Detection | T1078.004 | Desabilitar a conta; investigar (pasta 22) |
| GCP-014 | Desabilitação de serviços de segurança ou de APIs (por exemplo, SCC) | `DisableService`, alteração de configuração | T1562.001 | Tratar como incidente |

### Exemplos de filtros no Logging (linguagem de consulta)

```
# GCP-001: alterações de política de IAM com funções amplas
protoPayload.methodName="SetIamPolicy"
AND protoPayload.serviceData.policyDelta.bindingDeltas.role=("roles/owner" OR "roles/editor" OR "roles/resourcemanager.organizationAdmin")

# GCP-002: criação de chaves de contas de serviço
protoPayload.methodName="google.iam.admin.v1.CreateServiceAccountKey"

# GCP-004: alterações em coletores de registros
protoPayload.methodName=("google.logging.v2.ConfigServiceV2.DeleteSink" OR "google.logging.v2.ConfigServiceV2.UpdateSink")
```

```bash
# Executar um filtro para os últimos 7 dias (amostra) — somente leitura
gcloud logging read 'protoPayload.methodName="google.iam.admin.v1.CreateServiceAccountKey"' \
  --project=projeto-exemplo --freshness=7d --limit=20 \
  --format="table(timestamp, protoPayload.authenticationInfo.principalEmail, protoPayload.resourceName)"
```

Os nomes de métodos e os campos dependem do serviço e da versão do registro: **teste os filtros** no seu ambiente. Cada detecção deve ter **dono, severidade, resposta e teste** (pasta 13, arquivo 4; pasta 16, arquivo 5).

## 5. Resposta a incidentes no Google Cloud

As etapas gerais estão na pasta 22 e a preservação, na pasta 23. No Google Cloud:

| Cenário | Ações (as que alteram o estado estão sinalizadas) |
|---|---|
| Usuário comprometido | Suspender a conta e **redefinir os cookies de login** no console de administração do Cloud Identity ou do Workspace; revisar métodos de autenticação, grupos e atividade |
| Conta de serviço comprometida | **Desabilitar a conta ou as chaves**; remover vinculações de IAM; investigar uso; recriar sem chaves, por federação |
| VM comprometida | Isolar por **tag de quarentena** com regra de firewall de negação de alta prioridade (entrada e saída), sem desligar; capturar memória e criar instantâneos; só depois substituir (pasta 23, arquivo 3) |
| Bucket exposto | Habilitar a prevenção de acesso público; revisar os logs de acesso a dados |
| Chave KMS com destruição agendada | **Restaurar** a versão dentro do período de agendamento; investigar a identidade |
| Organização ou administrador comprometido | Acionar contas de emergência; revisar IAM, federação, políticas e projetos; contatar o suporte do Google |
| Cargas em GKE | Quarentena do pod, `cordon` do nó e preservação (pastas 20 e 23) |
| Incidente com dados | Avaliar com o jurídico e o encarregado as obrigações (pasta 22, arquivo 5) |

```bash
# ALTERA o estado (somente em incidente autorizado ou laboratório)
# Conta de serviço: desabilitar a chave e a conta
gcloud iam service-accounts keys disable ID_DA_CHAVE --iam-account=sa-api@projeto-exemplo.iam.gserviceaccount.com
gcloud iam service-accounts disable sa-api@projeto-exemplo.iam.gserviceaccount.com

# VM: aplicar a tag de quarentena (a regra de firewall de negação para a tag já deve existir, com prioridade alta)
gcloud compute instances add-tags vm-api-01 --zone=southamerica-east1-a --tags=quarentena

# Evidência: instantâneo de disco
gcloud compute disks snapshot disco-vm-api-01 --zone=southamerica-east1-a --snapshot-names=snap-evidencia-117

# KMS: restaurar uma versão de chave agendada para destruição
gcloud kms keys versions restore 1 --key=chave-extratos --keyring=chaveiro-dados --location=southamerica-east1

# Bucket: impedir o acesso público
gcloud storage buckets update gs://bucket-exemplo --public-access-prevention
```

Preserve as evidências **antes** de excluir ou reconstruir. Verifique as **retenções** dos buckets de log e exporte antes que expirem (pasta 23, arquivo 4).

## 6. Indicadores de segurança no Google Cloud

| Família | Indicador | Definição | Meta típica |
|---|---|---|---|
| Governança | Projetos sob pastas com a linha de base de políticas organizacionais | Cobertos ÷ total | 100% |
| Governança | Conformidade com o CIS (SCC) | Controles aprovados ÷ avaliados | Acima de 90% |
| Governança | Projetos com dono e labels | Com dono ÷ total | Acima de 98% |
| Identidade | Superadministradores com chaves de segurança | Conformes ÷ total | 100% |
| Identidade | Chaves de contas de serviço gerenciadas pelo usuário | Contagem | Zero em produção |
| Identidade | Vinculações com funções básicas (Owner e Editor) em produção | Contagem | Mínimo (exceções documentadas) |
| Dados | Buckets públicos e bancos com IP público | Contagem | Zero |
| Dados | Projetos de dados críticos dentro de perímetros do VPC Service Controls | Cobertos ÷ total | 100% |
| Cargas | VMs sem inicialização segura ou com IP externo não justificado | Contagem | Zero |
| Visibilidade | Projetos com Data Access habilitado nos serviços sensíveis e coletores agregados | Cobertos ÷ total | 100% |
| Operação | Achados ativos de alta e crítica severidade além do prazo | Contagem | Zero |
| Resposta | MTTA e MTTR de incidentes de alta severidade | Minutos ou horas | Dentro das metas (pasta 22, arquivo 7) |

## 7. Modelos

### 7.1 Padrão de segurança do Google Cloud por criticidade (resumo)

| Controle | Crítica | Alta | Média |
|---|---|---|---|
| Projeto em pasta com linha de base de políticas organizacionais | Obrigatório | Obrigatório | Obrigatório |
| Federação, grupos e superadministradores protegidos | Obrigatório | Obrigatório | Obrigatório |
| Sem chaves de contas de serviço; federação de identidade de carga | Obrigatório | Obrigatório | Recomendado |
| Prevenção de acesso público e acesso uniforme em buckets | Obrigatório | Obrigatório | Obrigatório |
| CMEK e projeto de chaves separado | Obrigatório (HSM ou EKM quando exigido) | Obrigatório | Recomendado |
| IP privado, Private Google Access e VPC Service Controls | Obrigatório | Obrigatório | Recomendado |
| Backups imutáveis em projeto de recuperação | Obrigatório | Obrigatório | Recomendado |
| Audit Logs agregados com Data Access nos serviços sensíveis | Obrigatório | Obrigatório | Recomendado |
| Security Command Center com edição adequada à criticidade | Obrigatório | Obrigatório | Edição Standard ou superior |
| Shielded VM, OS Login e IAP; GKE privado com Workload Identity | Obrigatório | Obrigatório | Recomendado |
| IaC com validação de políticas e federação no pipeline | Obrigatório | Obrigatório | Recomendado |

### 7.2 Lista de integração de um novo projeto

| Item | Verificação |
|---|---|
| Criado pelo processo padrão (IaC), na pasta correta | |
| Restrições organizacionais e políticas de firewall herdadas | |
| Permissões por grupos; sem funções básicas; contas de serviço dedicadas e sem chaves | |
| Audit Logs e coletores agregados; Data Access nos serviços sensíveis | |
| Security Command Center ativo; achados roteados ao dono | |
| Rede conectada à Shared VPC; sem IP externo; perímetro do VPC Service Controls, se aplicável | |
| Labels obrigatórios (dono, ambiente, criticidade e classificação) | |
| Dono, contato e calendário de revisão registrados | |

## 8. Checklist de segurança no Google Cloud

**Escopo:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 8.1 Estrutura e identidade

- [ ] Hierarquia de pastas e projetos por ambiente e função; fundação por IaC
- [ ] Superadministradores protegidos; verificação em duas etapas; federação e grupos
- [ ] Chaves de contas de serviço desabilitadas; federação de identidade de carga; privilégio mínimo
- [ ] Organization Policy (linha de base) e políticas de negação aplicadas e testadas

### 8.2 Dados, rede e cargas

- [ ] Buckets sem acesso público, CMEK quando exigido, retenção e logs de acesso; KMS separado e com rotação
- [ ] Bancos com IP privado e autenticação do IAM; backups imutáveis e testados
- [ ] Sem portas de administração abertas; IAP e OS Login; Cloud Armor; VPC Service Controls nos projetos de dados críticos
- [ ] VMs blindadas; GKE privado com Workload Identity e Binary Authorization; Cloud Run autenticado

### 8.3 Detecção, resposta e governança

- [ ] Audit Logs agregados em projeto de registros, com retenção bloqueada; Data Access nos serviços sensíveis
- [ ] Security Command Center e SIEM com catálogo de detecções validado
- [ ] Playbooks para contas de serviço, VMs, buckets, KMS e organização; evidências preservadas
- [ ] Indicadores reportados mensalmente; revisão trimestral e exercícios semestrais

## 9. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem exposição pública de dados, chaves de contas de serviço em produção ou ausência de registros críticos, com plano e prazos |
| Não conforme | Superadministradores sem proteção, buckets ou bancos expostos, chaves de contas de serviço com privilégio amplo, ausência de registros agregados ou de SCC, ou ausência de playbooks de resposta; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 10. Normas e frameworks relevantes

- CIS Google Cloud Platform Foundation Benchmark; Architecture Framework (Detecção e resposta)
- NIST SP 800-53 Rev. 5 (AU, SI, IR e CA); NIST SP 800-61; ISO/IEC 27002:2022 (8.15, 8.16 e 5.24 a 5.28)
- MITRE ATT&CK for Cloud; pastas 13, 17, 22 e 23 deste repositório

## 11. Referências

- Google Cloud. Cloud Audit Logs; Cloud Logging (log router); Security Command Center; Google Security Operations (documentação vigente).
- Pastas 13, 22 e 23 deste repositório.
