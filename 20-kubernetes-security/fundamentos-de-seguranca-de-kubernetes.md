# Fundamentos de Segurança de Kubernetes

> **Objetivo pedagógico:** compreender a arquitetura do Kubernetes sob a ótica de segurança (plano de controle, nós e complementos); aplicar o modelo 4C (nuvem, cluster, contêiner e código); distinguir as responsabilidades em clusters gerenciados e autogerenciados; reconhecer as superfícies de ataque e as ameaças típicas; conhecer os padrões de referência (CIS, NSA e CISA, NIST e a documentação oficial); e organizar os controles por domínio.

## 1. Arquitetura e componentes

| Componente | Função | Importância para a segurança |
|---|---|---|
| kube-apiserver | Ponto único de entrada da API; autentica, autoriza e admite todas as requisições | O alvo principal: quem o controla controla o cluster |
| etcd | Armazena o estado do cluster, inclusive os Secrets | Acesso direto equivale a acesso total a configuração e a segredos |
| kube-scheduler | Decide onde os pods executam | Influencia o isolamento entre cargas (por exemplo, por taints e afinidades) |
| kube-controller-manager | Executa os controladores (réplicas, contas de serviço e outros) | Credenciais e privilégios amplos |
| cloud-controller-manager | Integra com o provedor de nuvem | Permissões na conta de nuvem |
| kubelet | Agente em cada nó; executa os pods e expõe uma API | Acesso ao kubelet permite executar comandos em pods do nó |
| kube-proxy e CNI | Rede de serviços e de pods | Segmentação e políticas de rede dependem do plugin |
| Runtime de contêineres | containerd ou CRI-O | Isolamento das cargas (pasta 19) |
| Complementos | DNS, controladores de ingresso, malhas de serviços, operadores e painéis | Frequentemente com privilégios altos e superfície própria |

```mermaid
flowchart TD
    U["Usuários, pipelines e contas de serviço"] --> A["kube-apiserver: autenticação, autorização (RBAC) e admissão"]
    A --> E[("etcd: estado do cluster e Secrets")]
    A --> C["Controladores e scheduler"]
    A --> K["kubelet em cada nó"]
    K --> R["Runtime de contêineres"]
    R --> P["Pods e contêineres"]
    P --> N["Rede: CNI, políticas de rede e serviços"]
    P --> S["Segredos, volumes e identidade da carga"]
    X["Superfícies de ataque: API, etcd, kubelet, painéis, pods, rede e cadeia de suprimentos"] -. "alvos" .-> A
    X -. "alvos" .-> K
    X -. "alvos" .-> P
```

## 2. O modelo 4C

A documentação do Kubernetes organiza a segurança em camadas concêntricas, em que cada camada depende da segurança da externa:

| Camada | Escopo | Exemplos de controles |
|---|---|---|
| Nuvem (*Cloud*) ou infraestrutura | Contas, redes, identidade e serviços do provedor ou do datacenter | Pastas 05 a 10 e 17; acesso privado ao servidor de API; identidade das cargas |
| Cluster | Plano de controle, nós, RBAC, admissão, rede e segredos | Arquivos 2 a 6 desta pasta |
| Contêiner | Imagens, privilégios e execução | Pasta 19 |
| Código | Aplicação, dependências e APIs | Pastas 15 e 21 |

## 3. Responsabilidade compartilhada

| Responsabilidade | Cluster gerenciado (EKS, AKS e GKE) | Cluster autogerenciado |
|---|---|---|
| Disponibilidade e correção do plano de controle | **Provedor** | Cliente |
| Proteção do etcd (acesso e backups do plano de controle) | **Provedor** | Cliente |
| Configuração de acesso ao servidor de API (rede pública ou privada e endereços permitidos) | **Cliente** | Cliente |
| Autenticação e autorização (identidades, RBAC e integração com o provedor de identidade) | **Cliente** | Cliente |
| Registros de auditoria do plano de controle | Provedor disponibiliza; **cliente habilita e analisa** | Cliente |
| Nós (sistema operacional e atualização) | Compartilhada: nós gerenciados pelo provedor ou pelo cliente, conforme o modelo | Cliente |
| Versões do Kubernetes e dos complementos | **Cliente** decide e executa as atualizações dentro das janelas de suporte | Cliente |
| Admissão, Pod Security e políticas | **Cliente** | Cliente |
| Rede (políticas de rede, ingresso e saída) | **Cliente** | Cliente |
| Segredos, imagens e cargas | **Cliente** | Cliente |

Mesmo em clusters totalmente gerenciados, **a maior parte dos incidentes decorre de configurações e de identidades do cliente**.

## 4. Ameaças e técnicas

| Ameaça | Descrição | Técnica (exemplo) |
|---|---|---|
| Servidor de API exposto com autenticação fraca ou acesso anônimo | Controle do cluster | T1190 |
| Painel ou interface de administração exposto | Acesso sem autenticação adequada | T1133 |
| Credenciais de contas de serviço roubadas | Uso de tokens de pods comprometidos | T1528, T1078 |
| Permissões RBAC excessivas | Escalonamento a administrador do cluster | T1098 |
| Criação de pods privilegiados ou com montagens do host | Escape para o nó | T1610, T1611 |
| Execução de comandos em pods (`exec`) | Acesso a segredos e a dados | T1609 |
| Acesso ao kubelet | Execução e leitura de dados nos pods do nó | T1613 |
| Leitura de Secrets e do etcd | Exposição de credenciais | T1552.007 |
| Movimentação lateral por rede plana | Acesso a outros serviços e ao serviço de metadados | T1021, T1552.005 |
| Imagens e *charts* maliciosos | Cadeia de suprimentos | T1195, T1525 |
| Mineração de criptomoedas | Abuso de recursos | T1496 |
| Persistência por CronJobs, webhooks e CRDs | Permanência no cluster | T1053, T1543 |

Referências de ameaças: a **matriz MITRE ATT&CK para contêineres** e a **Threat Matrix for Kubernetes** (Microsoft).

## 5. Domínios de controles

| Domínio | Controles principais | Arquivo |
|---|---|---|
| Identidade e acesso | Autenticação forte, RBAC mínimo e contas de serviço | 2 |
| Plano de controle e nós | Servidor de API privado, auditoria, etcd, kubelet e nós endurecidos | 3 |
| Cargas | Pod Security, securityContext e admissão | 4 |
| Rede | NetworkPolicy, malha de serviços e controle de saída | 5 |
| Dados e cadeia | Segredos externos, criptografia, imagens verificadas e GitOps | 6 |
| Visibilidade e resposta | Auditoria, detecção, contenção e avaliação contínua | 7 |

## 6. Padrões e referências

| Referência | Uso |
|---|---|
| CIS Kubernetes Benchmark e variantes para EKS, AKS e GKE | Linha de base técnica verificável |
| NSA e CISA: Kubernetes Hardening Guidance | Orientações de endurecimento: pods, rede, autenticação, auditoria e atualizações |
| Documentação do Kubernetes: Security Checklist e Pod Security Standards | Referência oficial |
| NIST SP 800-190 e NIST SP 800-204 (série) | Contêineres e microsserviços |
| MITRE ATT&CK for Containers; Threat Matrix for Kubernetes | Ameaças e detecções |
| CSA CCM v4 e PCI SSC (orientações para contêineres e orquestração) | Conformidade |

## 7. Exemplo prático: diagnóstico inicial de um ambiente com Kubernetes

| Pergunta | Resposta encontrada | Risco |
|---|---|---|
| O servidor de API é acessível da internet? | Em 3 de 8 clusters, sem restrição de origem | Exposição do plano de controle |
| Quantos subjects têm administrador do cluster? | 23 usuários e 14 contas de serviço | Privilégios excessivos |
| Pods usam a conta de serviço padrão com token montado? | 71% | Roubo de credenciais em pods comprometidos |
| Há políticas de admissão ou Pod Security? | Nenhuma | Pods privilegiados permitidos |
| Há políticas de rede? | Em 2 de 8 clusters | Rede plana |
| Os Secrets são criptografados no etcd e acessados por RBAC mínimo? | Não verificado; leitura ampla de Secrets | Vazamento de credenciais |
| Os registros de auditoria estão habilitados e enviados ao SIEM? | Parcialmente | Atividade maliciosa invisível |
| Versões dentro do suporte? | 2 clusters fora do suporte | Vulnerabilidades sem correção |
| Resultado | Plano de 6 meses com prioridades nos controles de acesso ao servidor de API, RBAC, admissão, rede e auditoria | |

## 8. Casos de uso corporativos

- Padrão de segurança de Kubernetes por criticidade do cluster, com linha de base verificável (CIS e política como código).
- Avaliação de maturidade dos clusters por domínio de controles.
- Modelo de multi-inquilinato: um cluster por sensibilidade ou isolamento por espaços de nomes e políticas, conforme o risco.

## 9. Normas e frameworks relevantes

- CIS Kubernetes Benchmark; NSA e CISA, Kubernetes Hardening Guidance; NIST SP 800-190; NIST SP 800-204 (série); NIST SP 800-53 Rev. 5 (AC, CM, SC e AU)
- ISO/IEC 27002:2022 (8.2, 8.9, 8.15, 8.20 a 8.22); CSA CCM v4 (IVS, IAM e LOG); MITRE ATT&CK for Containers

## 10. Checklist operacional: fundamentos

- [ ] Inventário de clusters, de versões, de ambientes, de donos e de complementos
- [ ] Responsabilidades por modelo (gerenciado ou autogerenciado) documentadas
- [ ] Padrão de segurança por criticidade, baseado em CIS e em orientações oficiais
- [ ] Modelo de ameaças dos clusters (ATT&CK para contêineres e Threat Matrix para Kubernetes)
- [ ] Decisão de multi-inquilinato e de isolamento por sensibilidade
- [ ] Revisão anual do padrão

## 11. Referências

- Kubernetes. Security Checklist e Pod Security Standards (kubernetes.io/docs).
- NSA e CISA. Kubernetes Hardening Guidance (versão 1.2, 2022).
- CIS. CIS Kubernetes Benchmark.
- Microsoft. Threat Matrix for Kubernetes; MITRE. ATT&CK for Containers.
- Pastas 05, 17, 18 e 19 deste repositório.
