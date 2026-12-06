# Computação, GKE e Serverless no Google Cloud

> **Objetivo pedagógico:** proteger as cargas no Google Cloud: **Compute Engine** (VMs blindadas, OS Login, IAP, VM Manager e Confidential VMs), **GKE** (clusters privados, Workload Identity Federation, Binary Authorization e postura de segurança), **Artifact Registry** (varredura e controle de acesso), **Cloud Run** e funções (identidade, entrada, segredos e acesso à rede) e verificar as configurações com comandos de leitura.

> **Nota:** os detalhes gerais de cada tipo de carga estão nas pastas 18, 19 e 20; aqui o foco é **o que é específico do Google Cloud**. Os comandos são de leitura, com identificadores fictícios.

## 1. Compute Engine

| Controle | Prática |
|---|---|
| Imagens | Imagens endurecidas e aprovadas (Image Builder e Packer), com benchmark; famílias de imagens controladas por política (`compute.trustedImageProjects`) |
| **VMs blindadas (Shielded VM)** | Inicialização segura (Secure Boot), vTPM e monitoramento de integridade; exigir por política (`compute.requireShieldedVm`) |
| **Confidential VMs** | Memória criptografada em uso, para dados sensíveis (pasta 10, arquivo 6) |
| Acesso administrativo | **OS Login** (acesso SSH por IAM, com verificação em duas etapas opcional) e **IAP** com encaminhamento TCP; sem IP externo e sem chaves SSH em metadados |
| Conta de serviço | **Dedicada por carga**, com privilégio mínimo; evitar a conta padrão do Compute com função Editor |
| Servidor de metadados | Exige o cabeçalho `Metadata-Flavor: Google`, mas continua sendo alvo de SSRF: validar entradas e limitar o acesso de contêineres e de aplicações |
| Patches | **VM Manager** (gestão de patches e inventário do sistema operacional) e preferência por reconstrução de imagens (pasta 15, arquivo 5) |
| Vulnerabilidades | Security Command Center (Rapid Vulnerability Detection e **VM Threat Detection**, nas edições aplicáveis) |
| Criptografia de discos | Padrão do Google; **CMEK** para dados restritos (arquivo 4) |
| Instantâneos e imagens | Proteger o compartilhamento; restringir quem pode exportar |
| Metadados e scripts de inicialização | Sem segredos em metadados ou em scripts |

```bash
# VMs: IP externo, conta de serviço e inicialização segura — somente leitura
gcloud compute instances list --format="table(name, zone.basename(), networkInterfaces[0].accessConfigs[0].natIP, serviceAccounts[0].email, shieldedInstanceConfig.enableSecureBoot, shieldedInstanceConfig.enableVtpm)"

# VMs com a conta de serviço padrão do Compute (revisar privilégios) — somente leitura
gcloud compute instances list --filter="serviceAccounts.email~compute@developer.gserviceaccount.com" --format="table(name, zone.basename())"
```

## 2. Google Kubernetes Engine (GKE)

Os controles gerais estão na pasta 20. No GKE:

| Controle | Prática |
|---|---|
| Modo | **Autopilot** transfere a gestão dos nós ao Google e aplica padrões de segurança mais fortes; Standard exige gerenciar os nós |
| **Cluster privado** | Nós **sem IP público** e plano de controle com endpoint privado, ou público restrito por **redes autorizadas** |
| Identidade das cargas | **Workload Identity Federation para GKE**: mapeia contas de serviço do Kubernetes a principais do IAM, **sem chaves**; desabilitar o acesso à conta de serviço do nó por contêineres |
| Acesso ao cluster | IAM com RBAC do Kubernetes, **grupos do Google** para RBAC; revisar o uso de `cluster-admin` (pasta 20, arquivo 2) |
| Nós | **Shielded GKE Nodes**, imagens otimizadas (Container-Optimized OS), **atualização automática** e canais de lançamento (*release channels*) |
| Rede | **Dataplane V2** (baseado em eBPF) com políticas de rede; sub-redes e intervalos de pods dedicados |
| Admissão e políticas | **Policy Controller** (Gatekeeper), Pod Security Admission e **Binary Authorization** (somente imagens assinadas e atestadas) |
| Postura e detecção | **Painel de postura de segurança do GKE**, varredura de vulnerabilidades de cargas, **Container Threat Detection** (SCC) e registros de auditoria do plano de controle |
| Segredos | **Secret Manager** (complemento ou CSI driver); **criptografia de segredos na camada de aplicação** com chave do Cloud KMS |
| Registros | Logging e Monitoring habilitados, incluindo logs de auditoria do plano de controle |
| Versões | Dentro do suporte; atualizações automáticas por canal |

```bash
# GKE: cluster privado, Workload Identity, nós blindados, rede, Binary Authorization e canal de lançamento — somente leitura
gcloud container clusters describe cluster-exemplo --region=southamerica-east1 \
  --format="yaml(privateClusterConfig, workloadIdentityConfig, shieldedNodes, networkConfig.datapathProvider, binaryAuthorization, masterAuthorizedNetworksConfig, releaseChannel, securityPostureConfig)"
```

## 3. Artifact Registry e Binary Authorization

| Controle | Prática |
|---|---|
| Acesso | IAM mínimo por repositório; quem **publica** (pipeline) difere de quem **puxa** (cargas); sem acesso público |
| Rede | Acesso por Private Google Access e perímetros de VPC Service Controls |
| Varredura | **Varredura de vulnerabilidades** (Artifact Analysis), ao publicar e continuamente; políticas de bloqueio |
| Imutabilidade | Tags imutáveis em repositórios de produção; referências por **resumo** (*digest*) |
| Assinatura e atestação | **Binary Authorization** com atestadores (assinaturas por Cloud KMS) e políticas de implantação; imagens apenas de repositórios aprovados (pasta 19, arquivo 3) |
| Cadeia de suprimentos | Geração de proveniência (SLSA) por Cloud Build e SBOMs (pasta 15, arquivo 6) |
| Políticas de limpeza | Remoção de imagens antigas |
| Cache e espelhamento | Repositórios remotos para imagens públicas, com varredura e aprovação |

```bash
# Repositórios do Artifact Registry — somente leitura
gcloud artifacts repositories list --format="table(name.basename(), format, location, mode)"
```

## 4. Cloud Run e funções

Os controles gerais estão na pasta 18, arquivo 4. No Google Cloud:

| Controle | Prática |
|---|---|
| Identidade | **Conta de serviço dedicada por serviço**, com permissões mínimas (não a conta padrão do Compute) |
| Invocação | Exigir autenticação (`roles/run.invoker` por principal específico); **não** conceder a função a `allUsers`, exceto em serviços intencionalmente públicos, com Cloud Armor e validação |
| **Entrada** (*ingress*) | Preferir **interna** ou **interna e via balanceador de carga** (com Cloud Armor), em vez de pública |
| Rede | **Direct VPC egress** ou conectores de acesso a VPC para acesso privado; controlar a saída |
| Segredos | Montar do **Secret Manager** (variáveis ou volumes), em vez de variáveis em texto claro |
| Imagens | Registros privados, imagens mínimas, **Binary Authorization** |
| Código e dependências | Varredura de dependências e de imagens no pipeline (pasta 21) |
| Escala e limites | Número máximo de instâncias e de concorrência, contra abuso e custos |
| Gatilhos | Validação de eventos e de esquemas (pasta 18, arquivo 4); Pub/Sub e Eventarc com identidades de entrega mínimas |
| Registros | Logs de solicitação e de auditoria |

```bash
# Cloud Run: conta de serviço, entrada e política de invocação (procurar allUsers) — somente leitura
gcloud run services describe servico-extratos --region=southamerica-east1 \
  --format="yaml(spec.template.spec.serviceAccountName, metadata.annotations)"
gcloud run services get-iam-policy servico-extratos --region=southamerica-east1
```

## 5. Outras cargas

| Serviço | Pontos de atenção |
|---|---|
| App Engine | Contas de serviço, regras de firewall do App Engine, IAP e versões de runtime suportadas |
| Dataflow, Dataproc e Composer | Contas de serviço por trabalho, redes privadas, CMEK e perímetros |
| Vertex AI | Redes privadas, contas de serviço mínimas, CMEK, perímetros e controle de dados de treinamento (pasta 17, arquivo 6) |
| Batch e Cloud Workstations | Contas dedicadas, redes privadas e imagens aprovadas |

## 6. Exemplo prático: padrão de cargas de uma plataforma de pagamentos

| Carga | Controles aplicados |
|---|---|
| VMs legadas | Imagem endurecida, Shielded VM obrigatória por política, OS Login e IAP sem IP externo, VM Manager, conta de serviço dedicada |
| GKE de produção | Autopilot, cluster privado com redes autorizadas, Workload Identity Federation, Dataplane V2 com políticas de rede, Policy Controller, Binary Authorization, criptografia de segredos com KMS |
| Artifact Registry | Varredura contínua, tags imutáveis, atestação por Cloud KMS e verificação na admissão |
| Cloud Run (APIs internas) | Conta de serviço por serviço, entrada interna via balanceador com Cloud Armor, segredos do Secret Manager, Direct VPC egress |
| Resultado | 100% das cargas críticas com detecção em execução; 0 VMs com IP externo desnecessário; 0 serviços do Cloud Run invocáveis por `allUsers` sem justificativa | |

## 7. Casos de uso corporativos

- Padrão de segurança por tipo de carga (VM, GKE e Cloud Run), implantado por módulos de IaC.
- Políticas organizacionais para Shielded VM, OS Login e IP externo.
- Integração do Security Command Center às cargas, com roteamento aos donos.

## 8. Normas e frameworks relevantes

- CIS Google Cloud Platform Foundation Benchmark; CIS Kubernetes Benchmark (GKE); Architecture Framework
- NIST SP 800-190; NIST SP 800-53 Rev. 5 (CM, SI e SC); ISO/IEC 27002:2022 (8.7, 8.9 e 8.19)
- Pastas 15, 18, 19 e 20 deste repositório

## 9. Checklist operacional: computação, GKE e serverless

- [ ] VMs: imagens aprovadas, Shielded VM, OS Login, IAP sem IP externo, conta de serviço dedicada, VM Manager e detecção
- [ ] GKE: cluster privado, Workload Identity Federation, Dataplane V2, Policy Controller, Binary Authorization, nós atualizados, segredos protegidos e registros
- [ ] Artifact Registry: acesso mínimo, varredura contínua, imutabilidade, assinatura e verificação
- [ ] Cloud Run e funções: conta de serviço por serviço, invocação autenticada, entrada interna ou via balanceador, segredos em cofre e limites
- [ ] Restrições organizacionais que impõem os padrões; verificações periódicas
- [ ] Revisão trimestral dos padrões de cargas

## 10. Referências

- Google Cloud. Compute Engine security; GKE security overview; Artifact Registry; Binary Authorization; Cloud Run security (documentação vigente).
- Pastas 15, 18, 19, 20 e 21 deste repositório.
