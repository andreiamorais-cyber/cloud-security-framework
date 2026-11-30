# Plano de Controle, etcd, kubelet e Nós

> **Objetivo pedagógico:** endurecer o núcleo do cluster: restringir a **exposição do servidor de API** (endpoint privado e origens permitidas), habilitar e configurar a **auditoria** (sem registrar o conteúdo de Secrets), proteger o **etcd** (rede, autenticação, criptografia de Secrets em repouso com KMS e backups), configurar o **kubelet** com autenticação e autorização, endurecer os **nós** e manter uma **política de versões** dentro do suporte, com verificações por provedor e por benchmarks.

> **Segurança:** os comandos são de leitura, com identificadores fictícios. Alterações no plano de controle são sensíveis: teste em homologação e aplique por infraestrutura como código.

## 1. Servidor de API

| Controle | Prática |
|---|---|
| Exposição | **Endpoint privado** ou acesso restrito por lista de origens permitidas; nunca aberto à internet sem necessidade; acesso por VPN, por conexão dedicada ou por bastião |
| Autenticação | OIDC e identidade do provedor; acesso anônimo desabilitado (arquivo 2) |
| Autorização | Modos `Node` e `RBAC`; sem modos permissivos (como `AlwaysAllow`) |
| Admissão | Controladores de admissão habilitados, incluindo `NodeRestriction` (limita o que o kubelet pode alterar), Pod Security e políticas (arquivo 4) |
| TLS | Comunicação criptografada com certificados válidos |
| Auditoria | Política de auditoria e envio ao SIEM (item 2) |
| Limites | Proteção contra abuso (limites de requisições e de tempo) |
| Perfilamento e depuração | Interfaces desabilitadas em produção |

| Provedor | Como restringir o acesso ao servidor de API |
|---|---|
| EKS | Acesso ao endpoint público desabilitado ou restrito a CIDRs; acesso privado habilitado |
| AKS | Cluster privado e/ou intervalos de IP autorizados |
| GKE | Cluster privado e redes autorizadas do plano de controle |

```bash
# EKS: versão, exposição do endpoint, CIDRs permitidos, registros do plano de controle e criptografia de Secrets — somente leitura
aws eks describe-cluster --name cluster-exemplo --query "cluster.{versao:version, endpointPublico:resourcesVpcConfig.endpointPublicAccess, endpointPrivado:resourcesVpcConfig.endpointPrivateAccess, cidrsPublicos:resourcesVpcConfig.publicAccessCidrs, registros:logging.clusterLogging, criptografia:encryptionConfig}"

# AKS: cluster privado, versão, RBAC e integração com o Entra ID — somente leitura
az aks show --resource-group rg-exemplo --name aks-exemplo --query "{privado:apiServerAccessProfile.enablePrivateCluster, intervalosAutorizados:apiServerAccessProfile.authorizedIpRanges, versao:kubernetesVersion, rbac:enableRbac, entra:aadProfile.managed}"

# GKE: cluster privado, redes autorizadas, criptografia de Secrets, nós protegidos e identidade de carga — somente leitura
gcloud container clusters describe cluster-exemplo --region=REGIAO \
  --format="yaml(privateClusterConfig, masterAuthorizedNetworksConfig, databaseEncryption, shieldedNodes, workloadIdentityConfig)"
```

Os nomes de campos variam por versão e por provedor: confirme na documentação.

## 2. Auditoria do plano de controle

A auditoria registra **quem fez o quê, quando e de onde** no servidor de API. É essencial para a detecção e para a investigação (arquivo 7).

| Prática | Descrição |
|---|---|
| Habilitar os registros do plano de controle | Em serviços gerenciados, habilitar os tipos de registros (por exemplo, no EKS: `api`, `audit`, `authenticator`, `controllerManager` e `scheduler`; no AKS e no GKE, configurações de diagnóstico e registros de auditoria) |
| Política de auditoria adequada | Registrar eventos relevantes sem gerar volume excessivo |
| **Não registrar o conteúdo de Secrets** | Usar o nível `Metadata` para Secrets e ConfigMaps: níveis que registram o corpo das requisições e das respostas expõem os valores nos registros |
| Envio ao SIEM | Centralização com retenção e integridade (pasta 13) |
| Proteção dos registros | Acesso restrito, imutabilidade e alertas de desativação |

### Exemplo de política de auditoria (ilustrativo)

```yaml
apiVersion: audit.k8s.io/v1
kind: Policy
omitStages:
  - RequestReceived
rules:
  # Ruído de baixo valor
  - level: None
    users: ["system:kube-proxy"]
    verbs: ["watch"]
    resources:
      - group: ""
        resources: ["endpoints", "services", "services/status"]
  # Secrets, ConfigMaps e tokens: apenas metadados (nunca o conteúdo)
  - level: Metadata
    resources:
      - group: ""
        resources: ["secrets", "configmaps", "serviceaccounts/token"]
  # Acesso interativo a pods: registrar a requisição
  - level: Request
    resources:
      - group: ""
        resources: ["pods/exec", "pods/attach", "pods/portforward"]
  # Alterações de RBAC: registrar requisição e resposta
  - level: RequestResponse
    resources:
      - group: "rbac.authorization.k8s.io"
  # Demais eventos: metadados
  - level: Metadata
```

Em serviços gerenciados, a política de auditoria costuma ser **definida pelo provedor**; habilite os registros e analise-os. Em clusters autogerenciados, configure o arquivo e o destino no servidor de API.

## 3. etcd

| Controle | Prática |
|---|---|
| Acesso | Somente o servidor de API acessa o etcd; autenticação por certificados de cliente; portas (2379 e 2380) isoladas por rede |
| Criptografia em trânsito | TLS entre os membros do etcd e com o servidor de API |
| **Criptografia de Secrets em repouso** | Configurar a criptografia de recursos `secrets` no servidor de API, de preferência com um **provedor KMS** (chaves gerenciadas no KMS da nuvem ou em HSM), e não com chaves locais em arquivo |
| Backups | Criptografados, com acesso restrito e testados (restauração) |
| Isolamento | Nós de etcd dedicados e protegidos (clusters autogerenciados) |
| Em serviços gerenciados | O provedor protege o etcd; o cliente habilita a criptografia de Secrets com chaves próprias, quando oferecida |

### Exemplo de configuração de criptografia de Secrets com KMS (clusters autogerenciados, ilustrativo)

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - kms:
          apiVersion: v2
          name: kms-exemplo
          endpoint: unix:///var/run/kmsplugin/socket.sock
          timeout: 3s
      - identity: {}
```

O provedor `identity` ao final permite **ler** dados ainda não criptografados durante a migração; após regravar todos os Secrets, remova-o. Após habilitar a criptografia, **regrave os Secrets existentes** para que sejam criptografados. Em serviços gerenciados, use o recurso nativo (por exemplo, a criptografia de envelope com chaves do cliente).

## 4. kubelet

O kubelet expõe uma API (porta 10250) que, mal protegida, permite **executar comandos e ler dados dos pods do nó**.

| Controle | Prática |
|---|---|
| Autenticação | Acesso anônimo **desabilitado**; autenticação por certificados e por webhook |
| Autorização | Modo `Webhook` (delegando ao servidor de API) |
| Porta somente leitura | Desabilitada (porta 10255) |
| Certificados | Rotação automática |
| Proteção de parâmetros do kernel | Impedir que o kubelet inicie com parâmetros divergentes dos exigidos |
| Rede | Portas do kubelet acessíveis apenas pelo plano de controle |
| `NodeRestriction` | Limita o que cada kubelet pode ler e alterar |

### Exemplo de configuração do kubelet (ilustrativo)

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
authentication:
  anonymous:
    enabled: false
  webhook:
    enabled: true
authorization:
  mode: Webhook
readOnlyPort: 0
protectKernelDefaults: true
rotateCertificates: true
```

## 5. Nós

| Controle | Prática |
|---|---|
| Sistema operacional | Otimizado para contêineres, mínimo e imutável (pasta 19, arquivo 5); atualização por substituição de nós |
| Acesso | Sem SSH; sessões gerenciadas, com MFA e registro |
| Isolamento por sensibilidade | Grupos de nós distintos para cargas sensíveis, com *taints*, tolerâncias e seletores |
| Identidade do nó | Papel do nó com permissões mínimas; **serviço de metadados protegido** contra os pods (pasta 18, arquivo 6) |
| Inicialização confiável | Secure Boot, vTPM e integridade (pasta 18, arquivo 2) |
| Agentes | Detecção em execução (pasta 18, arquivo 3) |
| Rede | Nós em sub-redes privadas; saída controlada |
| Criptografia | Discos criptografados |
| Descartabilidade | Nós substituídos regularmente, sem alterações manuais |

## 6. Versões e atualizações

| Prática | Descrição |
|---|---|
| Política de suporte | O Kubernetes mantém suporte de correções para as versões menores mais recentes, por aproximadamente 14 meses cada; versões fora do suporte **não recebem correções de segurança** |
| Calendário | Planejar as atualizações para manter os clusters dentro do suporte; os provedores publicam calendários de suporte das suas versões |
| Ordem | Plano de controle, depois nós e complementos, em ambientes de homologação antes de produção |
| Complementos | Controladores de ingresso, malhas de serviços, CNI e operadores também precisam de atualização |
| Incompatibilidades | Verificar APIs descontinuadas antes de atualizar |
| Automatização | Janelas de manutenção, canais de lançamento e atualização automática de nós, quando adequado |
| Indicador | Clusters fora do suporte (meta: zero) |

## 7. Verificação com benchmarks

```bash
# CIS Kubernetes Benchmark com kube-bench (execute com autorização, no nó apropriado; confirme os alvos na versão instalada)
kube-bench run --targets master,etcd,node,policies

# Em serviços gerenciados, use o perfil do benchmark do serviço (EKS, AKS ou GKE), conforme a documentação do kube-bench
```

Em serviços gerenciados, **a maior parte dos controles do plano de controle e do etcd não é verificável pelo cliente**: os benchmarks específicos de EKS, AKS e GKE focam nos controles sob responsabilidade do cliente (nós, RBAC, rede, registros e configuração).

## 8. Exemplo prático: endurecimento do plano de controle de oito clusters

| Item | Antes | Depois |
|---|---|---|
| Servidor de API | 3 clusters com endpoint público sem restrição | Endpoint privado em 7 e acesso por VPN e bastião; o oitavo restrito a CIDRs corporativos |
| Auditoria | Registros do plano de controle desabilitados em 5 clusters | Habilitados em todos, com envio ao SIEM e alertas |
| Secrets em repouso | Sem criptografia de envelope | Criptografia com chaves do cliente (KMS) e regravação dos Secrets |
| kubelet | Porta somente leitura habilitada em nós autogerenciados | Desabilitada; autenticação e autorização por webhook |
| Nós | Imagens de uso geral com SSH | Sistema otimizado e imutável, sem SSH, substituído mensalmente |
| Versões | 2 clusters fora do suporte | Todos dentro do suporte, com calendário trimestral |
| Resultado | Superfície do plano de controle reduzida em 80%; todos os eventos administrativos auditáveis | |

## 9. Casos de uso corporativos

- Padrão de configuração de clusters por infraestrutura como código, com verificação contínua.
- Auditoria do plano de controle integrada ao SIEM, com detecções específicas (arquivo 7).
- Calendário de atualizações de clusters e de complementos.

## 10. Normas e frameworks relevantes

- CIS Kubernetes Benchmark (seções 1 a 4: plano de controle, etcd, configuração do plano de controle e nós) e variantes para EKS, AKS e GKE
- NSA e CISA, Kubernetes Hardening Guidance; NIST SP 800-53 Rev. 5 (CM-6, SC-8, SC-12, SC-28 e AU-2)
- ISO/IEC 27002:2022 (8.9, 8.15, 8.20 e 8.24); CSA CCM v4 (IVS, CEK e LOG)

## 11. Checklist operacional: plano de controle e nós

- [ ] Servidor de API privado ou restrito por origens; acesso por canais controlados; acesso anônimo desabilitado
- [ ] Modos de autorização `Node` e `RBAC`; admissão com `NodeRestriction` e políticas habilitadas
- [ ] Registros de auditoria habilitados, sem o conteúdo de Secrets, enviados ao SIEM e protegidos
- [ ] Secrets criptografados em repouso com KMS (chaves do cliente); backups do etcd criptografados e testados (autogerenciados)
- [ ] kubelet com autenticação, autorização por webhook, porta somente leitura desabilitada e rotação de certificados
- [ ] Nós mínimos, imutáveis, sem SSH, com metadados protegidos, isolados por sensibilidade e substituídos regularmente
- [ ] Clusters e complementos dentro do suporte, com calendário de atualizações
- [ ] Benchmarks executados periodicamente e desvios tratados
- [ ] Revisão trimestral da configuração dos clusters

## 12. Referências

- Kubernetes. Securing a Cluster; Encrypting Confidential Data at Rest; Kubelet authentication and authorization; Auditing (kubernetes.io/docs).
- Documentação de Amazon EKS, Azure AKS e Google GKE sobre clusters privados, registros e criptografia de Secrets (versões vigentes).
- Aqua Security. kube-bench (documentação).
- Pastas 13, 17, 18 e 19 deste repositório.
