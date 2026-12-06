# 26 Segurança no Google Cloud

## Objetivo

Aplicar os princípios de segurança em nuvem ao Google Cloud: compreender a hierarquia de recursos (organização, pastas e projetos), proteger identidades com Cloud Identity, IAM e contas de serviço, impor padrões por Organization Policy e IaC, proteger dados (Cloud Storage, Cloud KMS, Secret Manager e bancos), segmentar redes com VPC, firewall e VPC Service Controls, proteger computação, GKE e serverless, e operar com Cloud Audit Logs, Security Command Center, detecção, resposta e indicadores.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos e hierarquia"] --> B["2. Identidade e IAM"]
    B --> C["3. Governança e IaC"]
    C --> D["4. Proteção de dados"]
    D --> E["5. Rede e VPC Service Controls"]
    E --> F["6. Computação, GKE e serverless"]
    F --> G["7. Monitoramento e resposta"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-e-arquitetura-de-seguranca-no-google-cloud.md](fundamentos-e-arquitetura-de-seguranca-no-google-cloud.md) | Responsabilidade compartilhada, hierarquia, fundação segura e serviços de segurança |
| 2 | [identidade-iam-contas-de-servico-e-acesso-privilegiado.md](identidade-iam-contas-de-servico-e-acesso-privilegiado.md) | Cloud Identity, IAM, políticas de negação, contas de serviço e federação |
| 3 | [governanca-organization-policy-e-iac.md](governanca-organization-policy-e-iac.md) | Organization Policy, Cloud Asset Inventory, Terraform e Policy Intelligence |
| 4 | [protecao-de-dados-storage-kms-secrets-e-bancos.md](protecao-de-dados-storage-kms-secrets-e-bancos.md) | Cloud Storage, Cloud KMS, Secret Manager, BigQuery, Cloud SQL e backups |
| 5 | [rede-vpc-service-controls-e-protecao-de-borda.md](rede-vpc-service-controls-e-protecao-de-borda.md) | VPC, firewall, Private Google Access, VPC Service Controls, Cloud Armor e IAP |
| 6 | [computacao-gke-e-serverless-no-google-cloud.md](computacao-gke-e-serverless-no-google-cloud.md) | Compute Engine, GKE, Artifact Registry, Cloud Run e funções |
| 7 | [monitoramento-security-command-center-resposta-e-checklist.md](monitoramento-security-command-center-resposta-e-checklist.md) | Audit Logs, Security Command Center, detecções, resposta, indicadores e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-seguranca-no-google-cloud.md](casos-de-uso-e-erros-comuns-em-seguranca-no-google-cloud.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- Hierarquia como instrumento de governança: políticas e permissões herdadas de organização e pastas
- Sem chaves de contas de serviço: federação de identidade de carga e identidades anexadas
- Organization Policy como barreira preventiva; Security Command Center como verificação contínua
- Perímetros de dados com VPC Service Controls e acesso privado a serviços Google
- Cloud Audit Logs centralizados e imutáveis, com logs de acesso a dados habilitados onde necessário
- Nomes, edições e capacidades de produtos mudam com frequência: confirmar sempre na documentação vigente do Google Cloud

## Relação com outras pastas

- 02, 03 e 12: responsabilidade compartilhada, governança e linha de base
- 06 e 07: identidade e Zero Trust
- 08 a 10: rede, dados e criptografia
- 13 e 17: monitoramento e postura
- 18 a 21: cargas, contêineres, Kubernetes e DevSecOps
- 22 e 23: resposta a incidentes e forense
- 24 e 25: Azure e AWS (comparação)

## Referências

- Google Cloud Architecture Framework: pilar de segurança, privacidade e conformidade
- Google Cloud Enterprise Foundations Blueprint
- CIS Google Cloud Platform Foundation Benchmark
- Documentação de IAM, Organization Policy, Security Command Center e VPC Service Controls
