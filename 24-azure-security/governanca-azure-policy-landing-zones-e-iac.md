# Governança: Azure Policy, Landing Zones e IaC

> **Objetivo pedagógico:** impor e verificar a linha de base de segurança no Azure: organizar a **governança por grupos de gerenciamento**, escrever e atribuir **Azure Policy** (definições, iniciativas, efeitos, exceções e tarefas de remediação), usar **bloqueios de recursos** e **etiquetas**, consultar o ambiente com o **Azure Resource Graph**, implantar infraestrutura por **IaC** (Bicep e Terraform, módulos verificados e implantações com pilhas), e medir a conformidade.

> **Segurança:** políticas com efeito `Deny` e `DeployIfNotExists` **alteram o comportamento do ambiente**. Teste em um grupo de gerenciamento de laboratório, comece com `Audit`, e implante gradualmente (pasta 17, arquivo 3).

## 1. Azure Policy: conceitos

| Conceito | Descrição |
|---|---|
| Definição de política | Regra que avalia propriedades de recursos (condição `if`) e define o efeito (`then`) |
| Iniciativa (conjunto de políticas) | Agrupa várias definições em um objetivo (por exemplo, a iniciativa do **Microsoft Cloud Security Benchmark**) |
| Atribuição | Aplica uma definição ou iniciativa a um **escopo** (grupo de gerenciamento, assinatura, grupo de recursos), com **herança** |
| Parâmetros | Tornam a definição reutilizável (por exemplo, o efeito e as regiões permitidas) |
| Isenção (*exemption*) | Exclusão temporária ou permanente de um escopo ou recurso, com justificativa e **data de expiração** |
| Tarefa de remediação | Corrige recursos existentes não conformes (para efeitos que modificam ou implantam) |
| Conformidade | Estado agregado dos recursos em relação às políticas, visível no Policy e no Defender for Cloud |

### Efeitos mais usados

| Efeito | Comportamento | Uso |
|---|---|---|
| `Audit` | Registra o recurso não conforme, sem impedir | Introdução e visibilidade |
| `AuditIfNotExists` | Audita quando um recurso relacionado não existe (por exemplo, extensão ou configuração de diagnóstico ausente) | Verificar configurações complementares |
| `Deny` | **Impede** a criação ou a alteração que viole a política | Prevenção (por exemplo, acesso público a armazenamento) |
| `Modify` | Altera propriedades ou etiquetas durante a criação ou a atualização | Adicionar etiquetas, habilitar propriedades de segurança |
| `DeployIfNotExists` | Implanta um recurso relacionado se ausente (por exemplo, configurações de diagnóstico e agentes) | Garantir registros e proteções |
| `Disabled` | Desabilita a avaliação | Testes e exceções controladas |

### Exemplo de definição: negar acesso público a *blobs* em contas de armazenamento

```json
{
  "properties": {
    "displayName": "Contas de armazenamento nao devem permitir acesso publico a blobs",
    "mode": "Indexed",
    "parameters": {
      "efeito": {
        "type": "String",
        "allowedValues": ["Audit", "Deny", "Disabled"],
        "defaultValue": "Audit",
        "metadata": { "displayName": "Efeito" }
      }
    },
    "policyRule": {
      "if": {
        "allOf": [
          { "field": "type", "equals": "Microsoft.Storage/storageAccounts" },
          { "field": "Microsoft.Storage/storageAccounts/allowBlobPublicAccess", "notEquals": false }
        ]
      },
      "then": { "effect": "[parameters('efeito')]" }
    }
  }
}
```

O efeito padrão é `Audit`: **inicie em auditoria**, trate as exceções e só então altere o parâmetro para `Deny` na atribuição. O nome do alias e o comportamento devem ser confirmados na documentação (aliases de propriedades variam por provedor de recursos). Existem **definições internas** para a maioria desses controles: **prefira as internas** e as iniciativas prontas, e crie políticas personalizadas apenas para requisitos específicos.

### Políticas e iniciativas recomendadas como linha de base

| Controle | Efeito típico |
|---|---|
| Locais (regiões) permitidos | `Deny` |
| Acesso público a armazenamento e a bancos desabilitado | `Deny` ou `Audit` |
| Exigir HTTPS e TLS mínimo em serviços | `Deny` |
| Exigir configurações de diagnóstico para registros centralizados | `DeployIfNotExists` |
| Exigir Private Link e proibir acesso por rede pública em PaaS críticos | `Deny` ou `Audit` |
| Proibir portas de administração abertas à internet em NSG | `Deny` |
| Exigir etiquetas (dono, ambiente, criticidade e classificação) | `Modify` ou `Deny` |
| Exigir Trusted Launch e criptografia em hosts | `Audit` ou `Deny` |
| Habilitar planos do Defender for Cloud | `DeployIfNotExists` |
| Iniciativa MCSB atribuída ao grupo de gerenciamento raiz | `Audit` |
| Políticas de Kubernetes (Azure Policy para AKS) | `Audit` e `Deny` (pasta 20) |

## 2. Governança por grupos de gerenciamento

| Prática | Descrição |
|---|---|
| Atribuir políticas nos grupos de gerenciamento | Herança para todas as assinaturas, com políticas mais restritivas em grupos de produção |
| Separar políticas por tipo de carga | Corp, Online, Sandbox e Descomissionadas (arquivo 1, item 5) |
| Isenções com prazo | Revisadas periodicamente; relatório de isenções ativas e vencidas |
| Controle de quem altera políticas | Funções restritas (Proprietário de Política de Recursos) com PIM e auditoria |
| Políticas como código | Definições, atribuições e isenções em repositório, com revisão e pipeline (pasta 21) |
| Teste de políticas | Em grupo de laboratório, com recursos conformes e não conformes |
| Monitoramento de alterações | Alerta para exclusão ou alteração de atribuições e isenções (arquivo 7) |

## 3. Bloqueios de recursos e etiquetas

| Recurso | Descrição | Uso |
|---|---|---|
| Bloqueio `CanNotDelete` | Impede a **exclusão** do recurso ou do grupo | Recursos críticos (Key Vault, armazenamento de registros e redes) |
| Bloqueio `ReadOnly` | Impede alterações e exclusões | Configurações estáveis; atenção a efeitos colaterais em serviços |
| Etiquetas | Metadados (dono, ambiente, criticidade, classificação de dados, centro de custo) | Governança, roteamento de achados e automação (pasta 15, arquivo 2) |

**Atenção:** bloqueios **não** substituem RBAC: quem tem permissão de administrar bloqueios pode removê-los. Restrinja essa permissão e monitore.

## 4. Azure Resource Graph: consultas de governança e de segurança

O Resource Graph permite consultar **todos os recursos de várias assinaturas** com KQL, de forma rápida (inventário e verificações).

```bash
# Contas de armazenamento que permitem acesso público a blobs (todas as assinaturas acessíveis) — somente leitura
az graph query -q "
resources
| where type =~ 'microsoft.storage/storageaccounts'
| where properties.allowBlobPublicAccess == true
| project nome=name, grupo=resourceGroup, assinatura=subscriptionId, local=location"

# Regras de entrada de NSG abertas para a internet (qualquer origem) — somente leitura
az graph query -q "
resources
| where type =~ 'microsoft.network/networksecuritygroups'
| mv-expand regra = properties.securityRules
| where regra.properties.access == 'Allow' and regra.properties.direction == 'Inbound'
| where regra.properties.sourceAddressPrefix in ('*', 'Internet', '0.0.0.0/0')
| project nsg=name, regra=tostring(regra.name), porta=tostring(regra.properties.destinationPortRange), assinatura=subscriptionId"

# Recursos sem a etiqueta de dono — somente leitura
az graph query -q "
resources
| where isnull(tags['dono']) or tags['dono'] == ''
| summarize quantidade=count() by type
| order by quantidade desc"
```

## 5. Infraestrutura como código no Azure

| Ferramenta | Uso e segurança |
|---|---|
| **Bicep** | Linguagem declarativa nativa para o Azure Resource Manager; módulos reutilizáveis; verificação de linting |
| **Terraform** (provedor AzureRM e AzAPI) | Multinuvem; estado remoto protegido em armazenamento do Azure com criptografia, bloqueio e acesso restrito (pasta 21, arquivo 5) |
| **Azure Verified Modules (AVM)** | Módulos verificados e mantidos, alinhados às melhores práticas, para Bicep e Terraform |
| **Pilhas de implantação** (*deployment stacks*) | Gerenciam um conjunto de recursos como unidade, com controle de exclusão e de alterações (negação de modificações fora da pilha) |
| **Template specs** | Modelos versionados e compartilhados no Azure |
| **Azure Blueprints** | Recurso em **descontinuação**: a Microsoft recomenda migrar para template specs e pilhas de implantação; confirme o calendário |
| Pipelines (GitHub Actions e Azure DevOps) | Implantação por **federação de identidade de carga**, com permissões mínimas por ambiente (pasta 21, arquivo 4) |

### Exemplo de módulo Bicep seguro por padrão: conta de armazenamento

```bicep
@description('Nome da conta de armazenamento (3 a 24 caracteres, minusculas e numeros)')
param nome string
param local string = resourceGroup().location
param etiquetas object = {}

resource conta 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: nome
  location: local
  tags: etiquetas
  sku: {
    name: 'Standard_GRS'
  }
  kind: 'StorageV2'
  properties: {
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    defaultToOAuthAuthentication: true
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    publicNetworkAccess: 'Disabled'
    networkAcls: {
      defaultAction: 'Deny'
      bypass: 'AzureServices'
    }
  }
}
```

O exemplo desabilita o acesso público, o acesso por chave compartilhada e o acesso pela rede pública: **requer** pontos de extremidade privados e identidades com RBAC para acessar os dados (arquivo 4). A versão da API do recurso muda: confirme na documentação. Complemente com criptografia com chave do cliente, retenção e exclusão suave, e configurações de diagnóstico, conforme a classificação dos dados.

### Verificação no pipeline

```bash
# Compilar e validar o Bicep (somente leitura sobre os arquivos)
az bicep build --file armazenamento.bicep
# Simular a implantação sem aplicar (what-if) — mostra o que seria criado, alterado ou excluído
az deployment group what-if --resource-group rg-exemplo --template-file armazenamento.bicep --parameters nome=stexemplo001
```

Combine com análise estática de IaC (por exemplo, Checkov e PSRule para Azure), políticas sobre o plano (OPA e Conftest) e **revisão do `what-if`** antes de aplicar (pasta 17, arquivo 3; pasta 21, arquivo 5).

## 6. Conformidade e relatórios

```bash
# Resumo de conformidade de políticas em um grupo de gerenciamento (somente leitura)
az policy state summarize --management-group ID-DO-GRUPO \
  --query "results.{naoConformes:nonCompliantResources, politicasNaoConformes:nonCompliantPolicies}"

# Recursos não conformes com detalhes (amostra) — somente leitura
az policy state list --management-group ID-DO-GRUPO --filter "complianceState eq 'NonCompliant'" \
  --query "[].{recurso:resourceId, politica:policyDefinitionName}" --top 20 --output table
```

O **Defender for Cloud** apresenta a conformidade pelos padrões regulatórios e pela iniciativa do MCSB, com a **pontuação segura** e as recomendações (arquivo 7). Exporte periodicamente para análise e evidências.

## 7. Análise de recomendações com DuckDB

`recomendacoes.csv` (fictício, exportado do Defender for Cloud):

```
assinatura,recomendacao,severidade,recurso,estado,dias_aberta,dono
sub-prod-pagamentos,Contas de armazenamento devem restringir acesso por rede,alta,stextratos01,Unhealthy,45,Pagamentos
sub-prod-pagamentos,MFA deve estar habilitado para contas com permissoes de proprietario,alta,usuario-admin-07,Unhealthy,12,Plataforma
sub-prod-dados,Bancos SQL devem ter auditoria habilitada,media,sql-relatorios,Unhealthy,90,Dados
sub-dev-geral,Portas de gerenciamento devem ser fechadas em VMs,alta,vm-teste-09,Unhealthy,120,Sistemas
sub-prod-dados,Cofres de chaves devem ter protecao contra exclusao,alta,kv-dados,Healthy,0,Dados
```

```sql
-- Recomendações não conformes de severidade alta, por assinatura e dono, com idade média
SELECT assinatura, dono, count(*) AS abertas, round(avg(dias_aberta), 1) AS idade_media_dias, max(dias_aberta) AS maior_idade
FROM read_csv_auto('recomendacoes.csv')
WHERE estado = 'Unhealthy' AND severidade = 'alta'
GROUP BY assinatura, dono
ORDER BY maior_idade DESC;

-- Recomendações abertas além do prazo de referência (alta: 30 dias; média: 90 dias)
SELECT recomendacao, severidade, recurso, dono, dias_aberta
FROM read_csv_auto('recomendacoes.csv')
WHERE estado = 'Unhealthy'
  AND dias_aberta > CASE severidade WHEN 'alta' THEN 30 WHEN 'media' THEN 90 ELSE 180 END
ORDER BY dias_aberta DESC;
```

## 8. Exemplo prático: governança de uma organização com 31 assinaturas

| Etapa | Ação | Resultado |
|---|---|---|
| Hierarquia | Grupos de gerenciamento por zona de aterrissagem (plataforma, Corp, Online, Sandbox e Descomissionadas) | 31 assinaturas reorganizadas em 8 semanas |
| Políticas | Iniciativa do MCSB em `Audit` no grupo raiz; políticas de regiões permitidas, acesso público negado e registros obrigatórios | 4.100 recursos não conformes identificados |
| Introdução gradual | `Audit`, comunicação às equipes e `Deny` para acesso público e portas de administração | 312 violações corrigidas antes da imposição; sem interrupções |
| Isenções | 17 isenções documentadas, com prazo de 6 meses | Relatório mensal de isenções |
| Etiquetas | Política `Modify` e `Deny` para dono, ambiente e criticidade | 98% dos recursos com dono |
| IaC | Módulos AVM e pipelines com `what-if` e verificação de políticas | 85% das implantações por IaC em 6 meses |
| Bloqueios | `CanNotDelete` em Key Vaults, redes de hub e contas de registros | Nenhuma exclusão acidental |
| Resultado | Conformidade com a iniciativa de 54% para 93%; tempo para criar uma nova zona de aterrissagem de semanas para 2 dias | |

## 9. Casos de uso corporativos

- Biblioteca de políticas e iniciativas como código, com testes, isenções e relatórios.
- Zonas de aterrissagem implantadas por módulos verificados e pipelines com `what-if`.
- Painel de conformidade por grupo de gerenciamento, assinatura e equipe.

## 10. Normas e frameworks relevantes

- Microsoft Cloud Security Benchmark (controles de governança e de postura); CIS Microsoft Azure Foundations Benchmark; Azure Well-Architected Framework
- NIST SP 800-53 Rev. 5 (CM-2, CM-6 e CA-7); NIST SP 800-128; ISO/IEC 27002:2022 (8.9)
- CSA CCM v4 (CCC e IVS); pastas 12 e 17 deste repositório

## 11. Checklist operacional: governança e IaC

- [ ] Hierarquia de grupos de gerenciamento por zonas de aterrissagem, com políticas atribuídas e herdadas
- [ ] Iniciativa do MCSB e políticas próprias atribuídas; introdução em `Audit`, depois `Deny`, com comunicação às equipes
- [ ] Políticas de regiões, de acesso público, de TLS, de Private Link, de portas de administração, de etiquetas e de registros
- [ ] Isenções com justificativa, dono e expiração; relatório periódico
- [ ] Bloqueios em recursos críticos; permissão de gerenciar bloqueios e políticas restrita (PIM) e monitorada
- [ ] Consultas do Resource Graph para inventário e verificações contínuas
- [ ] IaC como caminho único: módulos verificados, `what-if`, políticas sobre o plano e pipelines com identidade federada
- [ ] Conformidade acompanhada por indicadores e analisada periodicamente
- [ ] Revisão trimestral de políticas e de isenções

## 12. Referências

- Microsoft. Azure Policy; Azure Resource Graph; Bicep; Azure Verified Modules; Deployment Stacks (documentação vigente).
- Microsoft. Cloud Adoption Framework: Azure Landing Zones.
- Pastas 12, 17 e 21 deste repositório.
