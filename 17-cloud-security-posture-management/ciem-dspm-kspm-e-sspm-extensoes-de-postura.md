# CIEM, DSPM, KSPM e SSPM: Extensões de Postura

> **Objetivo pedagógico:** estender a gestão de postura às camadas em que o risco se concentra: **identidades e permissões (CIEM)**, **dados (DSPM)**, **Kubernetes (KSPM)** e **aplicações SaaS (SSPM)**; conhecer o que cada uma verifica, as ferramentas e os comandos de leitura, os padrões de referência (CIS e CISA SCuBA), e a convergência em plataformas CNAPP; e reconhecer a postura de recursos de IA como extensão em evolução.

> **Segurança:** os comandos são de leitura, com identificadores fictícios. Confirme a sintaxe, as permissões e as versões na documentação vigente.

## 1. Visão geral

| Extensão | Pergunta central | Principais verificações | Pasta de referência |
|---|---|---|---|
| CIEM | Quem pode fazer o quê, e quanto disso é realmente necessário? | Permissões excessivas e não usadas, caminhos de escalonamento, confianças entre contas, contas de serviço e chaves antigas | 06 |
| DSPM | Onde estão os dados sensíveis e quem ou o que pode alcançá-los? | Descoberta e classificação, exposição, dados "sombra", acessos excessivos, criptografia e retenção | 09 e 10 |
| KSPM | O cluster está configurado com segurança? | RBAC, admissão, políticas de rede, privilégios de pods, exposição da API e versões | 19 e 20 |
| SSPM | As aplicações SaaS estão configuradas com segurança? | MFA e acesso condicional, compartilhamentos, consentimentos de aplicativos, registros e integrações | 12, arquivo 6 |
| AI-SPM | Os recursos de IA estão protegidos? | Inventário de modelos e endpoints, acessos a dados de treino e de inferência, exposição e registros | 12 e 18 |

```mermaid
flowchart TD
    A["Postura em nuvem (CSPM): configuração de recursos"] --> B["CIEM: identidades e permissões"]
    A --> C["DSPM: dados e sua exposição"]
    A --> D["KSPM: clusters e cargas"]
    A --> E["SSPM: aplicações SaaS"]
    A --> F["AI-SPM: modelos, endpoints e dados de IA"]
    B --> G["Grafo de segurança compartilhado: caminhos de ataque, combinações tóxicas e priorização"]
    C --> G
    D --> G
    E --> G
    F --> G
```

## 2. CIEM: gestão de direitos de infraestrutura

| Tema | Descrição |
|---|---|
| Permissões efetivas | Resultado da combinação de políticas, limites, condições e herança, que determina o que a identidade pode fazer de fato |
| Permissões excessivas e não usadas | Identidades com permissões que nunca usam; reduzir ao necessário, com base no uso observado |
| Caminhos de escalonamento | Combinações de permissões que permitem obter privilégios maiores (por exemplo, criar ou alterar políticas e passar funções) |
| Confianças entre contas | Papéis assumíveis por contas externas, com ou sem condições |
| Identidades de carga e contas de serviço | Muitas e raramente revisadas; permissões herdadas de modelos antigos |
| Credenciais antigas | Chaves de longa duração sem uso ou sem rotação |
| Acessos externos | Recursos compartilhados com contas ou com a internet |

```bash
# AWS: analisadores do IAM Access Analyzer (acesso externo e acesso não usado) e achados (somente leitura)
aws accessanalyzer list-analyzers --query "analyzers[].[name,type,status]" --output table
aws accessanalyzer list-findings-v2 --analyzer-arn ARN-DO-ANALISADOR --max-results 20 \
  --query "findings[].[resourceType,status,findingType]" --output table

# Google Cloud: recomendações de redução de permissões do recomendador de IAM (somente leitura)
gcloud recommender recommendations list --project=ID-DO-PROJETO --location=global \
  --recommender=google.iam.policy.Recommender --format="table(name.basename(),description)"

# Azure: atribuições de funções com privilégio alto no escopo da assinatura (somente leitura)
az role assignment list --all --query "[?roleDefinitionName=='Owner' || roleDefinitionName=='Contributor'].{principal:principalName, funcao:roleDefinitionName, escopo:scope}" --output table
```

Práticas: reduzir permissões **com base no uso real** (por etapas e com monitoramento), exigir condições nas confianças entre contas, eliminar chaves de longa duração, adotar acesso privilegiado temporário e revisar periodicamente (pasta 06, arquivos 3 a 6).

## 3. DSPM: postura de segurança de dados

| Capacidade | Descrição |
|---|---|
| Descoberta e inventário de dados | Identificar armazenamentos, bancos e cópias (inclusive "dados sombra" em ambientes de teste, instantâneos e exportações) |
| Classificação | Detectar dados pessoais e sensíveis (por exemplo, CPF) e atribuir classificação (pasta 09, arquivo 2) |
| Exposição | Verificar acesso público, compartilhamentos externos e redes alcançáveis |
| Acessos | Quem e quais identidades acessam dados sensíveis, e se isso é necessário |
| Criptografia e chaves | Dados sensíveis sem criptografia ou com chaves inadequadas |
| Retenção e localização | Dados fora da política de retenção ou em regiões não permitidas (pasta 09, arquivos 5 e 6) |
| Linhagem | Origem e destinos dos dados; cópias e derivados |

| Provedor | Ferramentas de descoberta e classificação (categorias) |
|---|---|
| AWS | Amazon Macie (descoberta de dados sensíveis em armazenamento de objetos) |
| Azure | Microsoft Purview e Defender CSPM (descoberta e exposição de dados) |
| Google Cloud | Sensitive Data Protection (inspeção e classificação) |
| Multinuvem | Plataformas DSPM de terceiros, com descoberta sem agentes e contexto de acesso |

Cuidados: a descoberta **lê dados** para classificá-los; avalie o **risco e a base legal** (LGPD), restrinja o acesso aos resultados e minimize a retenção das amostras.

## 4. KSPM: postura de Kubernetes

| Área | Verificações |
|---|---|
| Plano de controle | Servidor de API não exposto à internet, autenticação, registros de auditoria habilitados e versões suportadas |
| RBAC | Funções e vínculos mínimos; sem `cluster-admin` desnecessário; revisão de contas de serviço |
| Admissão e políticas | Pod Security, políticas de admissão e proibição de contêineres privilegiados |
| Rede | Políticas de rede que negam por padrão; segmentação entre espaços de nomes |
| Cargas | Imagens de registros aprovados, sem `latest`, com limites de recursos e sistema de arquivos somente leitura |
| Segredos | Uso de cofre externo e criptografia dos segredos do cluster |
| Nós | Imagens atualizadas e endurecidas; acesso restrito |
| Registros e detecção | Auditoria do cluster centralizada (pasta 13) |

```bash
# Verificação de postura do cluster com Kubescape (estrutura de referência da NSA; somente leitura; exige acesso ao cluster)
kubescape scan framework nsa

# Permissões efetivas de uma conta de serviço (somente leitura; exige permissão de consulta de autorização)
kubectl auth can-i --list --as=system:serviceaccount:extratos:app-extratos -n extratos

# Verificação de configuração e de imagens com Trivy (resumo)
trivy k8s --report summary cluster
```

Padrões de referência: **CIS Kubernetes Benchmark** (com ferramentas como kube-bench e Kubescape) e os benchmarks dos serviços gerenciados de cada provedor. Detalhes em pasta 20.

## 5. SSPM: postura de SaaS

| Área | Verificações |
|---|---|
| Identidade | MFA obrigatório, SSO, acesso condicional, contas administrativas protegidas e contas órfãs |
| Compartilhamento | Arquivos e espaços compartilhados com a internet ou com domínios externos |
| Consentimentos e integrações | Aplicativos de terceiros com permissões amplas (*consent phishing*); tokens e chaves de integração |
| Registros | Auditoria habilitada, com retenção e envio ao SIEM |
| Configuração de segurança | Políticas de senha, retenção de dados, controles de download e de compartilhamento |
| Dados | Classificação e proteção de dados sensíveis |
| Terceiros | Avaliação do fornecedor (pasta 16, arquivo 6) |

| Referência | Descrição |
|---|---|
| CIS Microsoft 365 Foundations Benchmark | Linha de base de configuração do Microsoft 365 |
| CISA SCuBA (Secure Cloud Business Applications) | Projeto da CISA com linhas de base de configuração de segurança para Microsoft 365 e Google Workspace, e ferramentas de avaliação como o ScubaGear |
| Pontuações de segurança dos próprios serviços | Secure Score do Microsoft 365 e verificações de integridade de segurança do Google Workspace |

```powershell
# Exemplo ilustrativo (somente leitura): avaliação de uma organização do Microsoft 365 com o ScubaGear
# Requer o módulo instalado e autorização; confirme os parâmetros na documentação da versão
Invoke-SCuBA -ProductNames aad, defender, exo
```

## 6. Postura de recursos de IA (AI-SPM)

| Aspecto | Verificações |
|---|---|
| Inventário | Modelos, endpoints, conjuntos de dados de treino e de inferência, e serviços de IA gerenciados |
| Acessos | Identidades e permissões a modelos, a dados e a chaves de APIs |
| Exposição | Endpoints públicos, limites de taxa e autenticação |
| Dados | Dados sensíveis em conjuntos de treino e em *prompts*; retenção e registros |
| Cadeia de suprimentos | Modelos e componentes de origem externa (pasta 15, arquivo 6) |
| Governança | Políticas de uso aceitável, avaliação de riscos e conformidade |

Trata-se de uma área em evolução: acompanhe a documentação dos provedores e as orientações de governança de IA da organização.

## 7. Convergência: CNAPP

| Capacidade | Valor da convergência |
|---|---|
| Contexto compartilhado | Postura, identidades, dados, vulnerabilidades e execução em um mesmo grafo |
| Priorização unificada | Caminhos de ataque que atravessam camadas (por exemplo, uma vulnerabilidade, um papel amplo e dados sensíveis) |
| Do código à nuvem | Associação entre achados de IaC e de código com recursos em produção |
| Fluxo de trabalho único | Tíquetes, donos e indicadores consolidados |
| Riscos da convergência | Dependência de um fornecedor, privilégios concentrados e funcionalidades de profundidade desigual; avaliar capacidade por capacidade |

## 8. Exemplo prático: extensões aplicadas a uma plataforma de dados

| Camada | Achado | Ação |
|---|---|---|
| CIEM | 214 identidades de serviço com permissões não usadas há mais de 90 dias; 6 papéis assumíveis por contas externas sem condições | Redução por uso real, em ondas; condições nas confianças |
| DSPM | 17 armazenamentos com dados pessoais em ambientes de desenvolvimento e 4 exportações antigas com dados reais | Remoção, mascaramento e política de dados de teste |
| KSPM | API de um cluster de homologação acessível de fora; 3 contas de serviço com `cluster-admin` | Acesso privado; funções mínimas |
| SSPM | 9 aplicativos conectados com permissões amplas no SaaS de colaboração; compartilhamentos públicos de 41 arquivos | Revisão de consentimentos; política de compartilhamento |
| Convergência | O grafo mostrou 3 caminhos até os dados pessoais, passando por um papel amplo e por uma vulnerabilidade explorada | Priorização das 3 correções; caminhos eliminados em 9 dias |

## 9. Casos de uso corporativos

- Revisões periódicas de permissões baseadas em uso real, integradas à governança de identidades.
- Mapeamento contínuo de dados sensíveis e de sua exposição.
- Avaliação contínua de SaaS críticos por linhas de base e por controles complementares do cliente.

## 10. Normas e frameworks relevantes

- CIS Kubernetes Benchmark; CIS Microsoft 365 Foundations Benchmark; CISA SCuBA; NSA e CISA, Kubernetes Hardening Guidance
- NIST SP 800-53 Rev. 5 (AC-2, AC-6, CM-6 e SC-7); NIST SP 800-210 (controle de acesso para computação em nuvem); ISO/IEC 27002:2022 (5.15 a 5.18, 8.2 e 8.3)
- CSA CCM v4 (IAM, DSP e IVS); LGPD (arts. 6º, 46 e 47)

## 11. Checklist operacional: extensões de postura

- [ ] CIEM: permissões efetivas, excesso e não uso, caminhos de escalonamento, confianças entre contas e chaves antigas monitorados
- [ ] DSPM: inventário e classificação de dados, exposição, acessos, dados sombra e retenção; base legal e minimização na própria descoberta
- [ ] KSPM: CIS Kubernetes Benchmark, RBAC, admissão, políticas de rede e versões verificados continuamente
- [ ] SSPM: linhas de base dos SaaS críticos (identidade, compartilhamento, consentimentos e registros) verificadas
- [ ] Postura de recursos de IA incluída no inventário e nas verificações
- [ ] Contexto unificado (grafo) para priorizar entre camadas; avaliação capacidade por capacidade em plataformas convergentes
- [ ] Achados das extensões integrados ao fluxo único de tíquetes, donos e indicadores
- [ ] Revisão semestral da cobertura das extensões

## 12. Referências

- CIS. CIS Kubernetes Benchmark e CIS Microsoft 365 Foundations Benchmark.
- CISA. Secure Cloud Business Applications (SCuBA) e ScubaGear (documentação).
- NSA e CISA. Kubernetes Hardening Guidance.
- Documentação de IAM Access Analyzer, Amazon Macie, Microsoft Purview, Google Sensitive Data Protection e IAM Recommender (versões vigentes).
- Pastas 06, 09, 12, 18, 19 e 20 deste repositório.
