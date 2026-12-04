# 25 Segurança na AWS

## Objetivo

Aplicar os princípios de segurança em nuvem à Amazon Web Services: compreender a estrutura de contas, a AWS Organizations e a Security Reference Architecture, proteger identidades com IAM, IAM Identity Center e acesso privilegiado, impor padrões por SCPs, RCPs, Control Tower e IaC, proteger dados (S3, KMS, Secrets Manager e bancos), segmentar redes e proteger a borda, proteger computação, contêineres e funções, e operar com CloudTrail, GuardDuty, Security Hub, detecção, resposta e indicadores.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Fundamentos e arquitetura de contas"] --> B["2. Identidade e IAM"]
    B --> C["3. Governança e IaC"]
    C --> D["4. Proteção de dados"]
    D --> E["5. Rede e borda"]
    E --> F["6. Computação, contêineres e serverless"]
    F --> G["7. Monitoramento e resposta"]
    G --> H["8. Casos e erros comuns"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-e-arquitetura-de-seguranca-na-aws.md](fundamentos-e-arquitetura-de-seguranca-na-aws.md) | Responsabilidade compartilhada, contas, Organizations, SRA, serviços de segurança e regiões |
| 2 | [identidade-iam-identity-center-e-acesso-privilegiado.md](identidade-iam-identity-center-e-acesso-privilegiado.md) | Conta raiz, Identity Center, papéis, políticas, Access Analyzer e identidades de carga |
| 3 | [governanca-organizations-control-tower-e-iac.md](governanca-organizations-control-tower-e-iac.md) | SCPs, RCPs, Control Tower, Config, etiquetas e CloudFormation com cfn-guard |
| 4 | [protecao-de-dados-s3-kms-secrets-e-bancos.md](protecao-de-dados-s3-kms-secrets-e-bancos.md) | S3, KMS, Secrets Manager, RDS, DynamoDB, EBS, AWS Backup e Macie |
| 5 | [rede-e-protecao-de-borda-na-aws.md](rede-e-protecao-de-borda-na-aws.md) | VPC, grupos de segurança, endpoints, Network Firewall, WAF, Shield e Session Manager |
| 6 | [computacao-conteineres-e-serverless-na-aws.md](computacao-conteineres-e-serverless-na-aws.md) | EC2, ECS, EKS, ECR, Lambda e Systems Manager |
| 7 | [monitoramento-guardduty-security-hub-resposta-e-checklist.md](monitoramento-guardduty-security-hub-resposta-e-checklist.md) | CloudTrail, GuardDuty, Security Hub, Inspector, detecções, resposta, indicadores e checklist |
| 8 | [casos-de-uso-e-erros-comuns-em-seguranca-na-aws.md](casos-de-uso-e-erros-comuns-em-seguranca-na-aws.md) | Casos fictícios, erros comuns, exercícios e perguntas de revisão |

## Princípios da pasta

- Contas como limite de segurança: separar produção, não produção, registros e ferramentas de segurança
- Identidade em primeiro lugar: sem chaves de longa duração, MFA resistente a phishing e privilégio mínimo
- Barreiras preventivas em nível de organização (SCPs, RCPs e políticas declarativas) e verificação contínua
- Acesso privado por padrão: endpoints de VPC, bloqueio de acesso público e criptografia com chaves próprias
- Registros organizacionais em conta separada e imutáveis
- Nomes e capacidades de serviços mudam com frequência: confirmar sempre na documentação vigente da AWS

## Relação com outras pastas

- 02: responsabilidade compartilhada
- 03 e 12: governança e linha de base de controles
- 06 e 07: identidade e Zero Trust
- 08 a 10: rede, dados e criptografia
- 13: monitoramento
- 17: postura (Security Hub CSPM e Config)
- 18 a 21: cargas, contêineres, Kubernetes e DevSecOps
- 22 e 23: resposta a incidentes e forense
- 24 e 26: Azure e Google Cloud (comparação)

## Referências

- AWS Security Reference Architecture (SRA)
- AWS Well-Architected Framework: pilar de segurança
- AWS Foundational Security Best Practices (FSBP) e CIS AWS Foundations Benchmark
- AWS Security Incident Response Guide
- Documentação de IAM, Organizations, Control Tower, GuardDuty e Security Hub
