# Fundamentos e Arquitetura de Segurança no Google Cloud

> **Objetivo pedagógico:** compreender a hierarquia de recursos do Google Cloud sob a ótica de segurança, aplicar a responsabilidade compartilhada, conhecer o mapa de serviços de segurança, adotar as referências (Architecture Framework, blueprint de fundação e CIS) e projetar a estrutura de pastas e projetos como base de governança.

> **Nota:** nomes, edições e capacidades de produtos mudam com frequência. **Confirme na documentação vigente** antes de decidir ou implementar.

## 1. Hierarquia de recursos

```mermaid
flowchart TD
    A["Identidade: Cloud Identity ou Google Workspace (domínio da organização)"] --> B["Organização"]
    B --> C["Pastas (por ambiente, unidade de negócio ou função)"]
    C --> D["Projetos (limite de recursos, de APIs, de faturamento e de IAM)"]
    D --> E["Recursos (instâncias, buckets, bancos e outros)"]
    F["IAM, Organization Policy e políticas de firewall são herdados de cima para baixo"] -.-> B
    F -.-> C
    F -.-> D
```

| Nível | Função de segurança |
|---|---|
| Organização | Raiz da hierarquia, vinculada ao domínio de identidade; políticas organizacionais, acesso administrativo e registros agregados |
| Pastas | Agrupam projetos; permitem herdar políticas por ambiente ou por criticidade |
| **Projetos** | **Principal limite de isolamento**: recursos, APIs habilitadas, contas de serviço, cotas e permissões |
| Recursos | Escopo mais granular de IAM e de configuração |

**Princípio:** use **muitos projetos** (por aplicação e por ambiente), organizados em **pastas**, com políticas herdadas. Evite a organização "plana" e projetos únicos com produção e desenvolvimento misturados.

## 2. Responsabilidade compartilhada

| Responsabilidade | IaaS (Compute Engine) | PaaS e contêineres gerenciados (GKE, Cloud Run, Cloud SQL) | SaaS (Google Workspace) |
|---|---|---|---|
| Infraestrutura física, hipervisor e rede global | Google | Google | Google |
| Sistema operacional e patches | **Cliente** | Google (nós do GKE Autopilot e serviços gerenciados) ou compartilhada | Google |
| Aplicação e código | **Cliente** | **Cliente** | Google |
| Configuração, rede e acesso | **Cliente** | **Cliente** | **Cliente** |
| Identidades e permissões | **Cliente** | **Cliente** | **Cliente** |
| Dados e classificação | **Cliente** | **Cliente** | **Cliente** |

O Google descreve o modelo como **responsabilidade compartilhada** e, em alguns materiais, como **destino compartilhado** (*shared fate*), com **blueprints e padrões seguros** fornecidos ao cliente (pasta 02).

## 3. Mapa de serviços de segurança

| Domínio | Serviços principais |
|---|---|
| Identidade e acesso | Cloud Identity e Google Workspace, **IAM** (políticas de permissão, de negação e limites de acesso de principais), **Workload Identity Federation**, Workforce Identity Federation, Privileged Access Manager, IAP |
| Governança | **Organization Policy Service**, Cloud Asset Inventory, Policy Intelligence (Analyzer, Troubleshooter, Simulator), Assured Workloads, tags e labels |
| Dados e chaves | **Cloud KMS** (Autokey, HSM, EKM), Secret Manager, Sensitive Data Protection, Backup and DR |
| Rede e borda | VPC, políticas de firewall, **VPC Service Controls**, Private Service Connect, Cloud Armor, Cloud NGFW, Cloud DNS, Cloud NAT |
| Computação e contêineres | Shielded VM, Confidential VM, VM Manager, GKE, Artifact Registry, Binary Authorization, Cloud Run |
| Detecção e resposta | Cloud Audit Logs, Cloud Logging, **Security Command Center**, Google Security Operations (SIEM e SOAR) |
| Transparência e soberania | Access Transparency, Access Approval, Key Access Justifications, Assured Workloads |

## 4. Referências de segurança

| Referência | Uso |
|---|---|
| Google Cloud Architecture Framework (pilar de segurança, privacidade e conformidade) | Princípios e práticas de arquitetura |
| **Enterprise Foundations Blueprint** (Google Cloud) | Arquitetura de referência e código em Terraform para a fundação: hierarquia, redes, registros, políticas e segurança |
| CIS Google Cloud Platform Foundation Benchmark | Linha de base técnica independente |
| Security Command Center (verificações de conformidade) | Mapeamentos a CIS, NIST, PCI DSS e outros |
| Linha de base da organização (pasta 12) | Controles BSL mapeados aos controles do Google Cloud |

## 5. Estrutura de fundação recomendada

```mermaid
flowchart TD
    A["Organização"] --> B["Pasta Comum: projetos de registros, de segurança, de segredos e de faturamento"]
    A --> C["Pasta Rede: projetos de rede compartilhada (hub), DNS e interconexão"]
    A --> D["Pasta Produção: projetos das aplicações"]
    A --> E["Pasta Não produção e Desenvolvimento"]
    A --> F["Pasta Sandbox e pasta de projetos descomissionados"]
```

| Elemento | Segurança embutida |
|---|---|
| Projeto de registros da organização | Recebe os registros agregados, com acesso restrito e retenção imutável |
| Projeto de segurança (Security Command Center e SIEM) | Ferramentas e papéis de segurança centralizados |
| Rede compartilhada (Shared VPC) | Rede e firewall gerenciados centralmente; projetos de serviço sem poder sobre a rede |
| Pastas por ambiente | Políticas organizacionais mais rígidas em produção |
| Projetos por aplicação e ambiente | Raio de impacto reduzido |
| IaC (Terraform) e pipeline | Fundação reproduzível e revisada (arquivo 3) |
| Grupos de identidade por função | Permissões atribuídas a grupos, e não a pessoas |

## 6. Regiões, residência e soberania

| Aspecto | Orientação |
|---|---|
| Região do Brasil | São Paulo (`southamerica-east1`), para requisitos de residência no país (pasta 09, arquivo 6) |
| Restrição por política | Restrição organizacional de **localizações de recursos** (`gcp.resourceLocations`) |
| Multirregiões e dualregiões | Armazenamento multirregional replica dados entre locais: confirmar a localização |
| Assured Workloads | Pacotes de controles por regime (por exemplo, residência e acesso por pessoal) |
| Controles adicionais | Chaves do cliente (CMEK e EKM), Access Transparency e Access Approval |
| Transferência internacional | Avaliar a LGPD e os instrumentos aplicáveis |

## 7. Verificações de leitura iniciais

```bash
# Organização, pastas e projetos (somente leitura)
gcloud organizations list
gcloud resource-manager folders list --organization=123456789012
gcloud projects list --format="table(projectId, name, parent.id, lifecycleState)"

# Políticas organizacionais definidas na organização (somente leitura)
gcloud org-policies list --organization=123456789012

# Perímetros de VPC Service Controls (somente leitura; requer o identificador da política de acesso)
gcloud access-context-manager perimeters list --policy=POLICY_ID
```

## 8. Exemplo prático: avaliação inicial de uma organização

| Pergunta | Resposta encontrada | Risco |
|---|---|---|
| Como estão organizados os projetos? | 120 projetos diretamente sob a organização; produção e testes misturados em 18 | Herança de governança ausente |
| Políticas organizacionais? | Nenhuma restrição aplicada | Padrões não impostos |
| Contas de serviço? | 340, com 90 chaves de usuário de mais de 1 ano | Credenciais de longa duração |
| Registros? | Admin Activity ativo; Data Access desabilitado; sem agregação | Visibilidade limitada |
| Security Command Center? | Edição Standard, sem ações | Detecção limitada |
| Acesso público? | 23 buckets com acesso público e 14 instâncias do Cloud SQL com IP público | Exposição |
| Resultado | Plano de 6 meses: fundação por blueprint, Organization Policy, federação de identidade, registros agregados e SCC Premium ou Enterprise para as cargas críticas | |

## 9. Casos de uso corporativos

- Fundação do Google Cloud por blueprint e Terraform, com pastas e projetos por ambiente.
- Mapeamento da linha de base da organização (BSL) ao CIS e às políticas organizacionais.
- Estratégia de regiões permitidas e de residência de dados.

## 10. Normas e frameworks relevantes

- Google Cloud Architecture Framework; CIS Google Cloud Platform Foundation Benchmark
- NIST SP 800-53 Rev. 5; ISO/IEC 27001:2022, 27017:2015 e 27018:2019; CSA CCM v4
- LGPD; Resolução CMN 4.893/2021 e Resolução BCB 85/2021

## 11. Checklist operacional: fundamentos

- [ ] Hierarquia de pastas e projetos desenhada por ambiente e função; projetos por aplicação
- [ ] Responsabilidade compartilhada por tipo de serviço documentada
- [ ] Fundação (registros, segurança, rede compartilhada e identidade) implantada por IaC
- [ ] Referências (Architecture Framework e CIS) mapeadas à linha de base da organização
- [ ] Residência e soberania avaliadas (LGPD); localizações permitidas definidas
- [ ] Revisão anual da arquitetura

## 12. Referências

- Google Cloud. Architecture Framework: Security, privacy, and compliance; Enterprise Foundations Blueprint; Resource hierarchy (documentação vigente).
- CIS. CIS Google Cloud Platform Foundation Benchmark.
- Pastas 02, 03, 05 e 12 deste repositório.
