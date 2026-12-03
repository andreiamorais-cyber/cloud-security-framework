# 24 Segurança no Azure

## Objetivo

Aplicar os princípios de segurança em nuvem ao Microsoft Azure: compreender a hierarquia (locatário, grupos de gerenciamento, assinaturas e grupos de recursos) e a responsabilidade compartilhada, proteger identidades com Microsoft Entra ID, RBAC e acesso privilegiado, impor padrões por Azure Policy e zonas de aterrissagem, proteger dados (armazenamento, Key Vault e bancos), segmentar redes e proteger a borda, proteger computação, contêineres e PaaS, e operar com Microsoft Defender for Cloud, Microsoft Sentinel, detecção, resposta e indicadores.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos e arquitetura"] --> B["2. Identidade e RBAC"]
    B --> C["3. Governança, Policy e IaC"]
    C --> D["4. Proteção de dados"]
    D --> E["5. Rede e borda"]
    E --> F["6. Computação, contêineres e PaaS"]
    F --> G["7. Monitoramento, Defender e Sentinel"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-e-arquitetura-de-seguranca-no-azure.md](fundamentos-e-arquitetura-de-seguranca-no-azure.md) | Hierarquia, responsabilidade compartilhada, serviços de segurança, benchmark e zonas de aterrissagem |
| 2 | [identidade-entra-id-rbac-e-acesso-privilegiado.md](identidade-entra-id-rbac-e-acesso-privilegiado.md) | Entra ID, acesso condicional, MFA, PIM, identidades de carga e RBAC |
| 3 | [governanca-azure-policy-landing-zones-e-iac.md](governanca-azure-policy-landing-zones-e-iac.md) | Grupos de gerenciamento, Azure Policy, bloqueios, etiquetas, Bicep e Resource Graph |
| 4 | [protecao-de-dados-storage-key-vault-e-bancos.md](protecao-de-dados-storage-key-vault-e-bancos.md) | Contas de armazenamento, Key Vault, SQL, Cosmos DB, criptografia e backup |
| 5 | [rede-e-protecao-de-borda-no-azure.md](rede-e-protecao-de-borda-no-azure.md) | VNets, NSG, Azure Firewall, Private Link, WAF, DDoS, Bastion e logs de fluxo |
| 6 | [computacao-conteineres-e-paas-no-azure.md](computacao-conteineres-e-paas-no-azure.md) | Máquinas virtuais, AKS, ACR, App Service, Functions e Container Apps |
| 7 | [monitoramento-defender-sentinel-resposta-e-checklist.md](monitoramento-defender-sentinel-resposta-e-checklist.md) | Azure Monitor, Defender for Cloud, Sentinel, detecções em KQL, resposta, indicadores e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-seguranca-no-azure.md](casos-de-uso-e-erros-comuns-em-seguranca-no-azure.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- A identidade é o perímetro: Microsoft Entra ID, MFA resistente a phishing, acesso condicional e privilégio sob demanda
- Governança por política: o que pode ser criado é definido por Azure Policy, não por recomendação
- Acesso privado por padrão: desabilitar o acesso público de serviços PaaS e usar Private Link
- Chaves, segredos e certificados em Key Vault, com RBAC, proteção contra exclusão e registros
- Registros habilitados por padrão: Activity Log, configurações de diagnóstico e Log Analytics centralizados
- Nomes e capacidades de produtos mudam com frequência: confirmar sempre na documentação vigente da Microsoft

## Relação com outras pastas

- 02: responsabilidade compartilhada
- 03 e 12: governança e linha de base de controles
- 06 e 07: identidade e Zero Trust
- 08 a 10: rede, dados e criptografia
- 13: monitoramento
- 17: postura (Defender CSPM)
- 18 a 21: cargas, contêineres, Kubernetes e DevSecOps
- 22 e 23: resposta a incidentes e forense
- 25 e 26: AWS e Google Cloud (comparação)

## Referências

- Microsoft Cloud Security Benchmark (MCSB)
- Microsoft Cloud Adoption Framework: zonas de aterrissagem do Azure
- Azure Well-Architected Framework: pilar de segurança
- CIS Microsoft Azure Foundations Benchmark
- Documentação do Microsoft Entra, do Defender for Cloud e do Microsoft Sentinel
