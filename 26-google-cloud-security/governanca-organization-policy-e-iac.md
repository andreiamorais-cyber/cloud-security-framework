# Governança: Organization Policy e IaC

> **Objetivo pedagógico:** impor e verificar a linha de base de segurança no Google Cloud: usar o **Organization Policy Service** (restrições, herança, modo de teste e exceções por tags), consultar e monitorar o ambiente com o **Cloud Asset Inventory**, implantar infraestrutura por **IaC** (Terraform, blueprints e pipelines) com validação de políticas, e medir a conformidade.

> **Segurança:** restrições organizacionais **alteram o comportamento do ambiente**. Teste em pasta de laboratório, use o **modo de teste (dry run)** e introduza em etapas (pasta 17, arquivo 3). Os comandos de aplicação alteram o estado.

## 1. Organization Policy Service

| Conceito | Descrição |
|---|---|
| **Restrição** (*constraint*) | Tipo de controle sobre um serviço ou recurso (booleano ou lista de valores permitidos ou negados) |
| Política organizacional | Aplica uma restrição em um nó da hierarquia, **herdada** pelos descendentes (pode ser herdada, mesclada ou substituída) |
| Restrições gerenciadas e personalizadas | Além das predefinidas, é possível definir restrições personalizadas sobre campos de recursos |
| **Modo de teste (dry run)** | Registra as violações **sem impor**, para medir o impacto antes de aplicar |
| Tags | Permitem aplicar políticas condicionalmente (por exemplo, exceções por ambiente) |
| Diferença para o IAM | O IAM define **quem** pode fazer algo; a política organizacional define **o que** pode ser configurado, independentemente de quem seja |

### Restrições recomendadas como linha de base

| Restrição | Objetivo |
|---|---|
| `iam.disableServiceAccountKeyCreation` | Impedir chaves de contas de serviço de longa duração |
| `iam.allowedPolicyMemberDomains` | Limitar o IAM a identidades do domínio da organização |
| `iam.automaticIamGrantsForDefaultServiceAccounts` | Impedir a concessão automática de função Editor às contas padrão |
| `gcp.resourceLocations` | Limitar as regiões (residência e abuso) |
| `storage.publicAccessPrevention` | **Impedir o acesso público** a buckets |
| `storage.uniformBucketLevelAccess` | Exigir acesso uniforme em nível de bucket (sem ACLs) |
| `sql.restrictPublicIp` | Impedir IP público no Cloud SQL |
| `compute.vmExternalIpAccess` | Controlar quais VMs podem ter IP externo |
| `compute.requireOsLogin` | Exigir OS Login para acesso SSH por IAM |
| `compute.requireShieldedVm` | Exigir VMs blindadas |
| `compute.skipDefaultNetworkCreation` | Não criar a rede padrão (ampla e permissiva) |
| `compute.disableSerialPortAccess` | Desabilitar o acesso à porta serial |
| `gcp.restrictNonCmekServices` e `gcp.restrictCmekCryptoKeyProjects` | Exigir chaves do cliente e limitar de onde vêm |
| Restrições de entrada e de saída de serviços serverless | Controlar a exposição de Cloud Run e de funções |

Os nomes e a disponibilidade das restrições variam: **confirme na documentação** (as predefinidas são listadas em `gcloud org-policies list-custom-constraints` e na referência de restrições).

### Exemplos de política (arquivos YAML)

```yaml
# politica-chaves-sa.yaml: impedir a criação de chaves de contas de serviço
name: organizations/123456789012/policies/iam.disableServiceAccountKeyCreation
spec:
  rules:
  - enforce: true
```

```yaml
# politica-dominio.yaml: limitar o IAM ao domínio da organização (identificador do cliente do Cloud Identity)
name: organizations/123456789012/policies/iam.allowedPolicyMemberDomains
spec:
  rules:
  - values:
      allowedValues:
      - C0abc1234
```

```bash
# ALTERA o estado (laboratório ou mudança aprovada): aplicar uma política organizacional
gcloud org-policies set-policy politica-chaves-sa.yaml

# Verificar a política efetiva em um projeto, considerando a herança — somente leitura
gcloud org-policies describe iam.disableServiceAccountKeyCreation --project=projeto-exemplo --effective
```

Para testar antes de impor, use o campo `dryRunSpec` na política (em vez de `spec`) e acompanhe as violações nos registros de auditoria de política negada.

## 2. Cloud Asset Inventory e Policy Intelligence

| Capacidade | Uso |
|---|---|
| **Cloud Asset Inventory** | Inventário de recursos e de políticas de IAM e organizacionais em toda a organização; busca, exportação para o BigQuery e **feeds** para mudanças em tempo quase real |
| Busca de recursos | Respostas rápidas (por exemplo, "todos os buckets", "todas as instâncias com IP externo") |
| Policy Analyzer, Troubleshooter e Simulator | Análise de acesso, depuração e simulação de mudanças (arquivo 2) |
| Recomendadores | Permissões não usadas, firewall e outras otimizações |
| Exportação para o BigQuery | Análise histórica e relatórios de conformidade |

```bash
# Buckets da organização (inventário) — somente leitura
gcloud asset search-all-resources --scope=organizations/123456789012 \
  --asset-types="storage.googleapis.com/Bucket" --format="table(name, location, project)"

# Instâncias com IP externo (superfície exposta) — somente leitura
gcloud asset search-all-resources --scope=organizations/123456789012 \
  --asset-types="compute.googleapis.com/Instance" --query="additionalAttributes.externalIPs:*" \
  --format="table(name, location, project)"
```

## 3. Etiquetas, tags e governança de recursos

| Prática | Descrição |
|---|---|
| **Labels** | Metadados para custo, dono e classificação (dono, ambiente, criticidade e classificação de dados; pasta 15, arquivo 2) |
| **Tags** (recursos de gerenciamento de recursos) | Pares de chave e valor **com controle de acesso e herança**, usados em políticas organizacionais condicionais, firewalls e IAM |
| Imposição | Políticas e pipelines que exigem labels; verificações por Asset Inventory e SCC |
| Projetos e pastas com dono | Cada projeto tem dono, contato e criticidade registrados |

## 4. IaC no Google Cloud

| Ferramenta | Uso e segurança |
|---|---|
| **Terraform** (provedores `google` e `google-beta`) | Padrão de fato; **estado remoto** em bucket do Cloud Storage com criptografia, versionamento, bloqueio e acesso restrito (pasta 21, arquivo 5) |
| **Blueprints e módulos** (Enterprise Foundations Blueprint, Cloud Foundation Toolkit e Cloud Foundation Fabric) | Fundação segura e módulos reutilizáveis |
| **Config Connector e Config Controller** | Gestão de recursos por manifestos do Kubernetes |
| **Infrastructure Manager** | Implantação gerenciada de Terraform (confirme a disponibilidade) |
| **Policy Controller** (Gatekeeper) | Políticas para clusters (arquivo 6) |
| Pipelines (Cloud Build, GitHub Actions e GitLab) | Implantação por **federação de identidade de carga**, com contas de serviço mínimas por ambiente (pasta 21, arquivo 4) |

### Exemplo de módulo Terraform seguro por padrão: bucket do Cloud Storage

```hcl
variable "nome_do_bucket" { type = string }
variable "chave_kms"      { type = string }

resource "google_storage_bucket" "dados" {
  name                        = var.nome_do_bucket
  location                    = "southamerica-east1"
  uniform_bucket_level_access = true
  public_access_prevention    = "enforced"

  versioning {
    enabled = true
  }

  encryption {
    default_kms_key_name = var.chave_kms
  }

  labels = {
    dono         = "equipe-exemplo"
    classificacao = "restrito"
  }
}
```

### Verificação no pipeline

```bash
# Formatação, validação e plano (o plano não altera nada)
terraform fmt -check
terraform validate
terraform plan -out=plano.tfplan

# Análise estática de IaC (ferramenta de terceiros; exemplo)
checkov -d . --framework terraform
```

Combine com **validação de políticas sobre o plano** (OPA e Conftest, ou a validação de políticas do Google Cloud) e **revisão obrigatória** do plano antes de aplicar (pasta 17, arquivo 3; pasta 21, arquivo 5).

## 5. Conformidade e relatórios

| Fonte | Uso |
|---|---|
| **Security Command Center** | Achados de configuração (Security Health Analytics), verificações de conformidade com CIS, NIST e PCI DSS, e priorização (arquivo 7) |
| Cloud Asset Inventory exportado ao BigQuery | Relatórios de inventário e de políticas |
| Organization Policy (violações em modo de teste) | Medição de impacto |
| Assured Workloads | Monitoramento de conformidade de ambientes regulados |
| Relatórios de conformidade do Google | Documentação de certificações e controles (Compliance Reports Manager) |

## 6. Análise de achados com DuckDB

`achados_scc.csv` (fictício, exportado):

```
projeto,categoria,severidade,estado,recurso,dias_aberto,dono
prod-pagamentos,PUBLIC_BUCKET_ACL,alta,ACTIVE,bucket-extratos,45,Pagamentos
prod-pagamentos,SERVICE_ACCOUNT_KEY_NOT_ROTATED,media,ACTIVE,sa-api,200,Plataforma
prod-dados,SQL_PUBLIC_IP,alta,ACTIVE,sql-relatorios,90,Dados
dev-geral,OPEN_SSH_PORT,alta,ACTIVE,fw-teste,120,Sistemas
prod-dados,KMS_KEY_NOT_ROTATED,media,INACTIVE,chave-dados,0,Dados
```

```sql
-- Achados ativos por severidade e dono, com a idade máxima
SELECT severidade, dono, count(*) AS ativos, max(dias_aberto) AS maior_idade_dias
FROM read_csv_auto('achados_scc.csv')
WHERE estado = 'ACTIVE'
GROUP BY severidade, dono
ORDER BY CASE severidade WHEN 'critica' THEN 1 WHEN 'alta' THEN 2 WHEN 'media' THEN 3 ELSE 4 END, maior_idade_dias DESC;

-- Achados fora do prazo de referência (crítica: 7 dias; alta: 30; média: 90)
SELECT projeto, categoria, severidade, dono, dias_aberto
FROM read_csv_auto('achados_scc.csv')
WHERE estado = 'ACTIVE'
  AND dias_aberto > CASE severidade WHEN 'critica' THEN 7 WHEN 'alta' THEN 30 WHEN 'media' THEN 90 ELSE 180 END
ORDER BY dias_aberto DESC;
```

## 7. Exemplo prático: governança de uma organização com 120 projetos

| Etapa | Ação | Resultado |
|---|---|---|
| Hierarquia | Pastas por ambiente e função; projetos movidos | 120 projetos reorganizados em 8 semanas |
| Restrições | Linha de base em **modo de teste**, depois imposta por pasta | 1.900 violações medidas; 640 corrigidas antes da imposição |
| Chaves de contas de serviço | Criação desabilitada e migração para federação | 92% das chaves eliminadas |
| Acesso público | `storage.publicAccessPrevention`, `sql.restrictPublicIp` e `compute.vmExternalIpAccess` | 0 buckets públicos e 0 bancos com IP público (exceções documentadas) |
| IaC | Terraform com módulos seguros, validação de políticas e federação | 80% das implantações por IaC em 6 meses |
| Resultado | Conformidade com o CIS de 48% para 91%; novo projeto conforme em 1 dia | |

## 8. Casos de uso corporativos

- Biblioteca de restrições e de políticas de negação versionadas, com testes em modo de teste.
- Fundação por blueprint e módulos Terraform, com pipeline de validação.
- Painel de conformidade por pasta, projeto e equipe.

## 9. Normas e frameworks relevantes

- Google Cloud Architecture Framework; CIS Google Cloud Platform Foundation Benchmark
- NIST SP 800-53 Rev. 5 (CM-2, CM-6 e CA-7); NIST SP 800-128; ISO/IEC 27002:2022 (8.9)
- CSA CCM v4 (CCC e IVS); pastas 12 e 17 deste repositório

## 10. Checklist operacional: governança e IaC

- [ ] Organization Policy com a linha de base aplicada por pasta, introduzida em modo de teste
- [ ] Exceções por tags, documentadas e revisadas
- [ ] Cloud Asset Inventory com exportação e feeds; consultas de inventário recorrentes
- [ ] Labels e tags obrigatórios; dono por projeto
- [ ] IaC como caminho único: módulos seguros, validação de políticas, revisão do plano e federação no pipeline
- [ ] Conformidade acompanhada por indicadores e evidências
- [ ] Revisão trimestral de políticas e de exceções

## 11. Referências

- Google Cloud. Organization Policy Service; Cloud Asset Inventory; Policy Intelligence; Terraform on Google Cloud (documentação vigente).
- Google Cloud. Enterprise Foundations Blueprint.
- Pastas 12, 17 e 21 deste repositório.
