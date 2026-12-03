# Fundamentos e Arquitetura de Segurança no Azure

> **Objetivo pedagógico:** compreender a estrutura do Azure sob a ótica de segurança (locatário Entra, grupos de gerenciamento, assinaturas, grupos de recursos e recursos); aplicar a responsabilidade compartilhada ao Azure; conhecer o mapa de serviços de segurança (Entra ID, Azure Policy, Defender for Cloud, Sentinel, Key Vault, Private Link, WAF e outros); adotar o Microsoft Cloud Security Benchmark e o pilar de segurança do Well-Architected Framework; e entender a arquitetura de **zonas de aterrissagem** (Azure Landing Zones) como base de segurança.

> **Nota:** nomes, licenciamentos e capacidades de produtos da Microsoft mudam com frequência. **Confirme na documentação vigente** antes de decidir ou implementar.

## 1. Hierarquia e limites de segurança

```mermaid
flowchart TD
    A["Locatário do Microsoft Entra ID (identidades e diretório)"] --> B["Grupo de gerenciamento raiz (Tenant Root Group)"]
    B --> C["Grupos de gerenciamento (hierarquia da organização)"]
    C --> D["Assinaturas (limite de cobrança, de cotas e de administração)"]
    D --> E["Grupos de recursos (agrupamento e ciclo de vida)"]
    E --> F["Recursos (máquinas virtuais, contas de armazenamento, bancos e outros)"]
    G["Azure RBAC, Azure Policy e bloqueios são herdados de cima para baixo"] -.-> C
    G -.-> D
    G -.-> E
```

| Nível | Função de segurança |
|---|---|
| Locatário (Microsoft Entra ID) | Diretório de identidades; **limite de identidade** da organização; funções administrativas do Entra |
| Grupos de gerenciamento | Aplicam **políticas e permissões herdadas** a várias assinaturas; base da governança |
| Assinatura | **Limite de administração, de cotas e de isolamento**; unidade de implantação de zonas de aterrissagem; separar produção e não produção |
| Grupo de recursos | Agrupa recursos com ciclo de vida comum; escopo de permissões, de bloqueios e de políticas |
| Recurso | Escopo mais granular de RBAC e de configuração |

**Princípio:** use **várias assinaturas** como limite de isolamento e de blast radius (por exemplo, por ambiente, por aplicação crítica e por função de plataforma), organizadas em **grupos de gerenciamento**.

## 2. Responsabilidade compartilhada no Azure

| Responsabilidade | IaaS (máquinas virtuais) | PaaS (App Service, SQL e outros) | SaaS (Microsoft 365) |
|---|---|---|---|
| Datacenter, hardware e rede física | Microsoft | Microsoft | Microsoft |
| Hipervisor e plataforma | Microsoft | Microsoft | Microsoft |
| Sistema operacional e patches | **Cliente** | Microsoft | Microsoft |
| Aplicação e código | **Cliente** | **Cliente** | Microsoft |
| Configuração do serviço (rede, acesso e criptografia) | **Cliente** | **Cliente** | **Cliente** (configurações do locatário) |
| Identidades e acessos | **Cliente** | **Cliente** | **Cliente** |
| Dados e classificação | **Cliente** | **Cliente** | **Cliente** |
| Dispositivos e usuários finais | **Cliente** | **Cliente** | **Cliente** |

Em todos os modelos, **identidades, dados, configuração e acesso** permanecem sob responsabilidade do cliente (pasta 02).

## 3. Mapa de serviços de segurança do Azure

| Domínio | Serviços principais |
|---|---|
| Identidade e acesso | Microsoft Entra ID (acesso condicional, MFA, proteção de identidade, Privileged Identity Management, identidades gerenciadas e identidades de carga), Azure RBAC |
| Governança | Grupos de gerenciamento, Azure Policy, bloqueios de recursos, etiquetas, Azure Resource Graph, Cost Management |
| Dados e chaves | Azure Key Vault e Managed HSM, criptografia de armazenamento e de discos, Azure Backup, Microsoft Purview |
| Rede | Redes virtuais, NSG, Azure Firewall, Private Link, Azure Bastion, Application Gateway com WAF, Front Door com WAF, proteção contra DDoS |
| Computação e contêineres | Defender for Servers, Trusted Launch, atualização gerenciada, AKS, Azure Container Registry, App Service, Functions e Container Apps |
| Postura e proteção | Microsoft Defender for Cloud (CSPM e proteção de cargas), pontuação segura |
| Detecção e resposta | Azure Monitor, Log Analytics, Microsoft Sentinel, Microsoft Defender XDR |
| Conformidade | Defender for Cloud (conformidade regulatória), Microsoft Purview, Service Trust Portal |

## 4. Referências de segurança

| Referência | Uso |
|---|---|
| Microsoft Cloud Security Benchmark (MCSB) | Conjunto de controles e orientações de segurança para o Azure e outras nuvens, mapeado a CIS, NIST e PCI DSS; é a **iniciativa padrão** avaliada pelo Defender for Cloud |
| CIS Microsoft Azure Foundations Benchmark | Linha de base técnica independente |
| Azure Well-Architected Framework (pilar de segurança) | Princípios e revisão de arquitetura de cargas |
| Cloud Adoption Framework (CAF) | Estratégia, governança e zonas de aterrissagem |
| Padrões regulatórios no Defender for Cloud | Painéis de conformidade (ISO/IEC 27001, NIST SP 800-53, PCI DSS e outros) |
| Linha de base da organização (pasta 12) | Controles BSL mapeados aos controles do Azure |

## 5. Zonas de aterrissagem do Azure (*Azure Landing Zones*)

Uma **zona de aterrissagem** é um ambiente preparado, escalável e seguro para hospedar cargas, com **governança, identidade, rede, segurança e gestão** estabelecidas. A arquitetura de referência do CAF organiza a hierarquia assim:

```mermaid
flowchart TD
    A["Grupo de gerenciamento raiz da organização"] --> B["Plataforma"]
    A --> C["Zonas de aterrissagem (cargas)"]
    A --> D["Sandbox (experimentação isolada)"]
    A --> E["Descomissionadas"]
    B --> B1["Identidade"]
    B --> B2["Conectividade (hub de rede, firewall e DNS)"]
    B --> B3["Gestão (registros, monitoramento e automação)"]
    C --> C1["Corp (cargas internas, conectadas por rede privada)"]
    C --> C2["Online (cargas expostas à internet)"]
```

| Elemento | Segurança embutida |
|---|---|
| Hierarquia de grupos de gerenciamento | Políticas e permissões herdadas por tipo de carga |
| Assinaturas de plataforma | Identidade, conectividade e gestão separadas das cargas |
| Assinaturas de zonas de aterrissagem | Uma por aplicação ou por conjunto, com isolamento e limites |
| Políticas atribuídas por grupo de gerenciamento | Regiões permitidas, acesso público negado, registros obrigatórios e iniciativas de segurança |
| Rede em hub e spokes (ou rede de área ampla virtual) | Tráfego inspecionado e controle de saída centralizados |
| Gestão centralizada de registros | Espaço de trabalho do Log Analytics e Sentinel na assinatura de gestão |
| Automação por IaC | Implantação reprodutível, revisada e verificada (arquivo 3) |
| Acessos de emergência e privilégio sob demanda | Entra ID e PIM (arquivo 2) |

Há **aceleradores** e módulos de referência (por exemplo, a arquitetura de referência e os **Azure Verified Modules**) que implementam essa estrutura em Bicep e Terraform. Adapte a hierarquia ao tamanho e à regulação da organização.

## 6. Regiões, residência e soberania

| Aspecto | Orientação |
|---|---|
| Regiões do Brasil | Brazil South e Brazil Southeast, para requisitos de residência de dados no país (pasta 09, arquivo 6) |
| Restrição por política | Política de **locais permitidos** impede a criação de recursos em regiões não aprovadas |
| Replicação e redundância | Opções de redundância geográfica movem dados para regiões pareadas: confirmar a localização antes de habilitar |
| Serviços globais | Alguns serviços (por exemplo, Microsoft Entra ID e Front Door) têm tratamento de dados distinto: revisar a documentação de residência |
| Controles adicionais | Chaves gerenciadas pelo cliente, computação confidencial, Customer Lockbox e documentação de conformidade (Service Trust Portal) |
| Transferência internacional | Avaliar a LGPD e os instrumentos aplicáveis (pasta 09, arquivo 6) |

## 7. Verificações de leitura iniciais

```bash
# Assinaturas acessíveis e estado (somente leitura)
az account list --query "[].{nome:name, id:id, estado:state, locatario:tenantId}" --output table

# Grupos de gerenciamento da organização (somente leitura)
az account management-group list --query "[].{nome:displayName, id:name}" --output table

# Planos do Defender for Cloud habilitados na assinatura atual (somente leitura)
az security pricing list --query "value[].{plano:name, nivel:pricingTier}" --output table

# Atribuições de Azure Policy no escopo de um grupo de gerenciamento (somente leitura)
az policy assignment list --scope /providers/Microsoft.Management/managementGroups/ID-DO-GRUPO \
  --query "[].{nome:displayName, politica:policyDefinitionId}" --output table
```

## 8. Exemplo prático: avaliação inicial de uma organização no Azure

| Pergunta | Resposta encontrada | Risco |
|---|---|---|
| Como estão organizadas as assinaturas? | 31 assinaturas sob o grupo raiz, sem hierarquia; produção e desenvolvimento misturados em 9 | Herança de governança ausente; isolamento fraco |
| Há políticas atribuídas em nível de organização? | Nenhuma; algumas políticas por assinatura | Padrões não impostos |
| Quantas contas têm funções privilegiadas permanentes? | 26 proprietários permanentes em assinaturas de produção | Superfície de privilégio ampla |
| Registros e monitoramento centralizados? | Parcial: 40% dos recursos com configurações de diagnóstico | Visibilidade limitada |
| Acesso público a serviços PaaS? | 58 contas de armazenamento e 14 bancos com acesso por rede pública | Exposição |
| Planos do Defender for Cloud? | Apenas o gratuito (CSPM básico) | Proteção de cargas ausente |
| Resultado | Plano de 6 meses: hierarquia de zonas de aterrissagem, políticas por grupo de gerenciamento, PIM, registros centralizados e acesso privado | |

## 9. Casos de uso corporativos

- Arquitetura de zonas de aterrissagem com governança, identidade, rede, segurança e gestão.
- Mapeamento da linha de base da organização (BSL) ao MCSB e às políticas do Azure.
- Estratégia de assinaturas por ambiente e por criticidade.

## 10. Normas e frameworks relevantes

- Microsoft Cloud Security Benchmark; CIS Microsoft Azure Foundations Benchmark; Azure Well-Architected Framework; Cloud Adoption Framework
- NIST SP 800-53 Rev. 5; ISO/IEC 27001:2022 e 27017:2015; CSA CCM v4
- Lei 13.709/2018 (LGPD); Resolução CMN 4.893/2021 e Resolução BCB 85/2021 (serviços de nuvem)

## 11. Checklist operacional: fundamentos

- [ ] Hierarquia de grupos de gerenciamento e de assinaturas desenhada (zonas de aterrissagem), com isolamento por ambiente e criticidade
- [ ] Responsabilidade compartilhada por tipo de serviço documentada
- [ ] Mapa de serviços de segurança e planos do Defender for Cloud definidos por criticidade
- [ ] MCSB e linha de base da organização mapeados; política de regiões permitidas
- [ ] Residência e soberania de dados avaliadas (LGPD)
- [ ] Revisão anual da arquitetura

## 12. Referências

- Microsoft. Microsoft Cloud Security Benchmark; Cloud Adoption Framework (Azure Landing Zones); Azure Well-Architected Framework (documentação vigente).
- CIS. CIS Microsoft Azure Foundations Benchmark.
- Pastas 02, 03, 05 e 12 deste repositório.
