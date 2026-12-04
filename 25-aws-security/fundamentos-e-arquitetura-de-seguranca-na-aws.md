# Fundamentos e Arquitetura de Segurança na AWS

> **Objetivo pedagógico:** compreender a estrutura da AWS sob a ótica de segurança (contas, AWS Organizations, unidades organizacionais, regiões e serviços globais e regionais); aplicar a responsabilidade compartilhada; conhecer o mapa de serviços de segurança (IAM, KMS, GuardDuty, Security Hub, Config, CloudTrail, WAF e outros); adotar as referências (AWS Security Reference Architecture, Well-Architected, FSBP e CIS); e entender a arquitetura de contas como base de segurança.

> **Nota:** nomes, capacidades e licenciamentos de serviços da AWS mudam com frequência (por exemplo, a evolução do Security Hub). **Confirme na documentação vigente** antes de decidir ou implementar.

## 1. A conta como limite de segurança

Na AWS, a **conta** é o principal limite de **isolamento de identidade, de recursos, de cotas e de faturamento**. Muitos incidentes graves poderiam ter sido contidos por uma separação adequada de contas.

```mermaid
flowchart TD
    A["AWS Organizations: conta de gerenciamento (usar o mínimo possível)"] --> B["UO Segurança"]
    A --> C["UO Infraestrutura"]
    A --> D["UO Cargas (workloads)"]
    A --> E["UO Sandbox"]
    A --> F["UO Suspensas e políticas em preparação"]
    B --> B1["Conta Security Tooling: GuardDuty, Security Hub, Detective e Config agregados"]
    B --> B2["Conta Log Archive: CloudTrail e logs imutáveis"]
    C --> C1["Conta de rede: Transit Gateway, inspeção e DNS"]
    C --> C2["Conta de serviços compartilhados: pipelines, imagens e diretórios"]
    D --> D1["Contas de produção por aplicação"]
    D --> D2["Contas de homologação e desenvolvimento"]
```

| Conta | Função de segurança |
|---|---|
| Conta de gerenciamento da organização | Cria contas e aplica políticas; **sem cargas de trabalho**, com acesso mínimo e monitoramento rigoroso |
| **Log Archive** | Recebe os registros organizacionais (CloudTrail, Config e fluxos); acesso restrito; armazenamento imutável |
| **Security Tooling** (ou Audit) | Administração delegada dos serviços de segurança (GuardDuty, Security Hub, Inspector, Macie, Detective e Access Analyzer); papéis de resposta e de leitura |
| Conta de rede | Conectividade central, inspeção e controle de saída |
| Contas de serviços compartilhados | Pipelines, registros de imagens e serviços comuns |
| Contas de carga | Uma por aplicação e por ambiente (produção separada de não produção), limitando o raio de impacto |
| Sandbox | Experimentação com políticas restritivas e limites de custo |

**Princípio:** use **muitas contas**, organizadas por **UOs**, com políticas herdadas (SCPs e RCPs); a criação de contas é automatizada e já nasce com a linha de base de segurança.

## 2. Responsabilidade compartilhada na AWS

| Responsabilidade | Serviços de infraestrutura (EC2, VPC) | Serviços de contêineres (ECS e EKS) | Serviços gerenciados (S3, RDS, Lambda, DynamoDB) |
|---|---|---|---|
| Infraestrutura física, hipervisor e rede global | AWS | AWS | AWS |
| Plataforma e correções do serviço | Cliente (sistema operacional e aplicações) | Compartilhada (nós e imagens são do cliente, exceto no Fargate) | AWS |
| Configuração, rede e acesso | **Cliente** | **Cliente** | **Cliente** |
| Identidades e permissões (IAM) | **Cliente** | **Cliente** | **Cliente** |
| Dados, classificação e criptografia | **Cliente** | **Cliente** | **Cliente** |
| Código e aplicações | **Cliente** | **Cliente** | **Cliente** |

A AWS descreve a divisão como **segurança "da" nuvem (AWS)** e **segurança "na" nuvem (cliente)** (pasta 02). Na prática, a maioria dos incidentes decorre de **identidades e configurações do cliente**.

## 3. Mapa de serviços de segurança da AWS

| Domínio | Serviços principais |
|---|---|
| Identidade e acesso | IAM (usuários, grupos, papéis e políticas), **IAM Identity Center**, STS, IAM Access Analyzer, IAM Roles Anywhere, Cognito (identidades de aplicações) |
| Governança | AWS Organizations (SCPs, RCPs, políticas declarativas, de etiquetas e de backup), Control Tower, Config, Service Catalog, Firewall Manager, Audit Manager |
| Proteção de dados | KMS, CloudHSM, Secrets Manager, Systems Manager Parameter Store, ACM, Macie, S3 Block Public Access, AWS Backup |
| Rede e borda | VPC, grupos de segurança e NACLs, endpoints de VPC (PrivateLink), Network Firewall, Transit Gateway, WAF, Shield, CloudFront, Route 53 Resolver DNS Firewall, Verified Access |
| Computação | Nitro, Systems Manager (Session Manager, Patch Manager), Inspector, ECR, ECS, EKS e Lambda |
| Detecção e resposta | CloudTrail, CloudWatch, **GuardDuty**, **Security Hub**, Detective, Security Lake, EventBridge, AWS Security Incident Response |
| Conformidade | AWS Artifact, Audit Manager, Config (pacotes de conformidade), Security Hub (padrões) |

## 4. Referências de segurança

| Referência | Uso |
|---|---|
| **AWS Security Reference Architecture (SRA)** | Arquitetura de referência de contas, de serviços e de implantação dos serviços de segurança em uma organização |
| AWS Well-Architected Framework (pilar de segurança) | Princípios e revisão de cargas (identidade, detecção, proteção de infraestrutura, proteção de dados e resposta a incidentes) |
| **AWS Foundational Security Best Practices (FSBP)** | Controles por serviço, verificados pelo Security Hub |
| CIS AWS Foundations Benchmark | Linha de base técnica independente |
| AWS Security Incident Response Guide | Orientações e cenários de resposta (pasta 22) |
| Linha de base da organização (pasta 12) | Controles BSL mapeados aos controles da AWS |

## 5. Escopo global versus regional

| Aspecto | Observação |
|---|---|
| Serviços **globais** | IAM, Organizations, Route 53, CloudFront e WAF para CloudFront operam em escopo global (CloudFront e seus registros têm particularidades de região), com a identidade e as políticas válidas em todas as regiões |
| Serviços **regionais** | A maioria dos recursos (EC2, S3 buckets, RDS, Lambda e outros) existe em uma região; **GuardDuty, Security Hub, Config e CloudTrail devem ser habilitados em todas as regiões**, inclusive nas não usadas, para detectar abuso |
| Regiões **opcionais** (*opt-in*) | Regiões mais recentes são desabilitadas por padrão: manter desabilitadas se não usadas |
| Restrição por política | SCP que limita as regiões permitidas (arquivo 2) |
| Brasil | Região **São Paulo (`sa-east-1`)** para requisitos de residência de dados no país (pasta 09, arquivo 6) |
| Replicação | Replicação entre regiões (S3, bancos e backups) deve respeitar a residência de dados |

## 6. Verificações de leitura iniciais

```bash
# Identidade atual e conta (somente leitura)
aws sts get-caller-identity

# Estrutura da organização: contas e unidades organizacionais (somente leitura; na conta de gerenciamento ou administradora delegada)
aws organizations list-accounts --query "Accounts[].[Id,Name,Status]" --output table
aws organizations list-roots --query "Roots[].[Id,Name]" --output table

# Administradores delegados dos serviços de segurança (somente leitura)
aws organizations list-delegated-administrators --query "DelegatedAdministrators[].[Id,Name]" --output table

# Estado dos serviços de segurança na região atual (somente leitura)
aws guardduty list-detectors
aws securityhub describe-hub --query "[HubArn,AutoEnableControls]" --output table
aws cloudtrail describe-trails --query "trailList[].[Name,IsOrganizationTrail,IsMultiRegionTrail,LogFileValidationEnabled]" --output table
```

## 7. Exemplo prático: avaliação inicial de uma organização na AWS

| Pergunta | Resposta encontrada | Risco |
|---|---|---|
| Como estão organizadas as contas? | 48 contas sob a raiz, sem UOs por função; produção e desenvolvimento misturados em 12 | Herança de governança ausente; raio de impacto amplo |
| Há SCPs ou políticas organizacionais? | Apenas a política padrão `FullAWSAccess` | Nenhuma barreira preventiva |
| Como estão as contas raiz? | 9 contas com chaves de acesso da raiz ativas e 14 sem MFA | Risco crítico |
| Registros organizacionais? | CloudTrail por conta, parcial; sem conta de arquivamento de registros | Visibilidade e integridade limitadas |
| GuardDuty e Security Hub? | Habilitados em 15 contas e em uma região | Cobertura parcial |
| Regiões em uso? | Atividade em 11 regiões, 8 sem justificativa | Abuso (mineração) possível |
| Resultado | Plano de 6 meses: estrutura de UOs e contas pela SRA, SCPs, proteção das contas raiz, CloudTrail organizacional em conta de arquivamento e serviços de segurança em todas as regiões | |

## 8. Casos de uso corporativos

- Arquitetura de contas e de UOs baseada na SRA, com criação de contas automatizada.
- Mapeamento da linha de base da organização (BSL) ao FSBP, ao CIS e às políticas da AWS.
- Estratégia de regiões permitidas e de residência de dados.

## 9. Normas e frameworks relevantes

- AWS Security Reference Architecture; AWS Well-Architected Framework (pilar de segurança); CIS AWS Foundations Benchmark; AWS Foundational Security Best Practices
- NIST SP 800-53 Rev. 5; ISO/IEC 27001:2022 e 27017:2015; CSA CCM v4
- LGPD; Resolução CMN 4.893/2021 e Resolução BCB 85/2021 (serviços de nuvem)

## 10. Checklist operacional: fundamentos

- [ ] Estrutura de contas e UOs desenhada (SRA): gerenciamento, Log Archive, Security Tooling, rede, serviços compartilhados e cargas por aplicação e ambiente
- [ ] Responsabilidade compartilhada por tipo de serviço documentada
- [ ] Serviços de segurança habilitados em todas as contas e regiões, com administração delegada
- [ ] FSBP, CIS e linha de base da organização mapeados; regiões permitidas definidas
- [ ] Residência e soberania de dados avaliadas (LGPD)
- [ ] Revisão anual da arquitetura

## 11. Referências

- AWS. Security Reference Architecture; Well-Architected Framework (Security Pillar); Organizing Your AWS Environment Using Multiple Accounts (documentação vigente).
- CIS. CIS Amazon Web Services Foundations Benchmark.
- Pastas 02, 03, 05 e 12 deste repositório.
