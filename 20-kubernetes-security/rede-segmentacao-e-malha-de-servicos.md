# Rede, Segmentação e Malha de Serviços

> **Objetivo pedagógico:** segmentar a rede do cluster: compreender que, por padrão, **todos os pods se comunicam livremente**; aplicar **NetworkPolicy** com **negação por padrão** (ingresso e saída), permitindo apenas o necessário (incluindo DNS); escolher plugins de rede (CNI) com suporte a políticas; controlar o **ingresso** (TLS, WAF e exposição de serviços) e a **saída**; proteger o serviço de metadados da nuvem; e autenticar e autorizar a comunicação entre serviços com **mTLS e malha de serviços**.

> **Segurança:** as políticas de rede podem interromper comunicações legítimas. Teste em homologação, introduza por espaço de nomes e use ferramentas de visualização de fluxos antes de aplicar a negação por padrão.

## 1. O ponto de partida: rede plana

| Fato | Consequência |
|---|---|
| Por padrão, **qualquer pod alcança qualquer outro pod** do cluster | Um pod comprometido pode atacar todos os demais |
| Os pods podem alcançar a internet e o serviço de metadados do nó | Exfiltração e roubo de credenciais (pasta 18, arquivo 6) |
| As políticas de rede **só funcionam** se o plugin de rede (CNI) as suportar | Criar uma `NetworkPolicy` sem suporte do CNI **não tem efeito** |
| Os serviços do tipo `LoadBalancer` e `NodePort` podem expor cargas à internet | Exposição acidental |

## 2. Suporte a políticas de rede

| Ambiente | Observações |
|---|---|
| CNI com suporte a NetworkPolicy | Calico, Cilium e outros; Cilium e Calico oferecem também políticas estendidas (por exemplo, de camada 7 e por identidade) |
| EKS | O Amazon VPC CNI oferece suporte a políticas de rede nas versões recentes; alternativas: Calico e Cilium |
| AKS | Opções de políticas de rede (Azure Network Policy Manager, Calico e Cilium) |
| GKE | Políticas de rede com o plano de dados do GKE (Dataplane V2, baseado em Cilium) ou com Calico |

Confirme na documentação do seu serviço e **teste** o efeito das políticas.

## 3. NetworkPolicy: negação por padrão e permissões explícitas

### 3.1 Negar todo o ingresso e toda a saída em um espaço de nomes

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: negar-tudo-por-padrao
  namespace: extratos
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

### 3.2 Permitir a saída para o DNS do cluster

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: permitir-dns
  namespace: extratos
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

### 3.3 Permitir o ingresso à API somente a partir do controlador de ingresso

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-aceita-somente-do-ingresso
  namespace: extratos
spec:
  podSelector:
    matchLabels:
      app: api-extratos
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingresso
      ports:
        - protocol: TCP
          port: 8080
```

### 3.4 Permitir a saída da API somente ao banco de dados

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-acessa-somente-o-banco
  namespace: extratos
spec:
  podSelector:
    matchLabels:
      app: api-extratos
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: dados
          podSelector:
            matchLabels:
              app: banco-extratos
      ports:
        - protocol: TCP
          port: 5432
```

As políticas são **aditivas**: o resultado é a união das permissões de todas as políticas que selecionam o pod. Os nomes de espaços de nomes, rótulos e portas são **fictícios**. Documente o **mapa de comunicações** esperado (quem chama quem) antes de aplicar a negação por padrão.

```mermaid
flowchart LR
    A["Internet"] --> B["Ingresso: WAF e TLS (espaço de nomes ingresso)"]
    B --> C["api-extratos (espaço de nomes extratos)"]
    C --> D["banco-extratos (espaço de nomes dados, porta 5432)"]
    C --> E["DNS do cluster (kube-system, porta 53)"]
    C -. "saída para a internet: apenas por proxy ou gateway de saída com destinos aprovados" .-> F["Gateway de saída"]
    G["Outros pods e espaços de nomes"] -. "negado por padrão" .-> C
    H["Serviço de metadados da nuvem"] -. "bloqueado para pods" .-> C
```

## 4. Ingresso: exposição segura

| Controle | Prática |
|---|---|
| Controladores de ingresso e Gateway API | Pontos únicos de entrada, com TLS, WAF e autenticação quando aplicável |
| TLS | Certificados gerenciados, versões modernas e renovação automática (pasta 10, arquivo 4) |
| Evitar `NodePort` e `LoadBalancer` diretos para cargas internas | Expor apenas pelo ingresso; balanceadores **internos** para serviços privados (por anotações do provedor) |
| Limites e proteção | Limitação de taxa e proteção contra abuso na borda (pasta 08, arquivo 4) |
| Segmentação do próprio controlador | O controlador de ingresso é alvo de alto valor: privilégios mínimos, atualização e isolamento |
| Interfaces administrativas | Painéis e consoles (por exemplo, painéis de monitoramento) **não** devem ficar expostos publicamente |
| Admissão | Política que impede serviços públicos sem aprovação (arquivo 4) |

## 5. Saída (egress)

| Controle | Prática |
|---|---|
| Negar a saída por padrão | Política de rede de saída por espaço de nomes |
| Gateways de saída e proxies | Tráfego externo passa por um ponto controlado, com lista de destinos e registros |
| Filtros por nome de domínio | Políticas por FQDN (por exemplo, em Cilium e em firewalls do provedor) |
| Bloquear o serviço de metadados | Política de rede que impede os pods de alcançar o endereço de metadados (pasta 18, arquivo 6) |
| DNS | Controle e registro das consultas; detecção de domínios suspeitos (pasta 08, arquivo 6) |
| Detecção | Alertas para conexões a destinos incomuns, mineração e comando e controle (pasta 18, arquivo 3) |

## 6. Malha de serviços e mTLS

Uma **malha de serviços** (por exemplo, Istio e Linkerd) adiciona uma camada de rede que oferece **criptografia e autenticação mútua (mTLS)** entre serviços, **autorização por identidade** e **observabilidade**, sem alterar as aplicações.

| Capacidade | Valor de segurança |
|---|---|
| mTLS automático | Criptografa o tráfego leste-oeste e autentica os dois lados |
| Identidade de carga | Certificados de curta duração por carga (padrões como SPIFFE; pasta 18, arquivo 6) |
| Políticas de autorização | "O serviço A pode chamar a operação X do serviço B", e não "qualquer pod interno" |
| Observabilidade | Métricas, rastreamento e registros de acesso para a detecção |
| Controle de saída | Gateways de saída e registro de destinos |
| Riscos e custos | Complexidade operacional, consumo de recursos e componentes de alto privilégio que precisam de atualização e de proteção |

### Exemplo: exigir mTLS no espaço de nomes (Istio, ilustrativo)

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: padrao
  namespace: extratos
spec:
  mtls:
    mode: STRICT
```

A versão da API e os recursos variam conforme a versão do Istio: confirme na documentação. Combine mTLS com **políticas de autorização** (por identidade de serviço) e com políticas de rede (defesa em profundidade: a rede restringe **o que alcança**, e a malha autentica **quem** chama).

## 7. Teste das políticas em laboratório

| Teste | Resultado esperado |
|---|---|
| De um pod de teste em outro espaço de nomes, tentar acessar a API de extratos | Bloqueado |
| De um pod da API, tentar acessar um serviço de outro espaço de nomes não autorizado | Bloqueado |
| De um pod da API, tentar acessar o banco na porta 5432 | Permitido |
| De um pod, tentar acessar o endereço do serviço de metadados | Bloqueado |
| De um pod, tentar acessar um destino externo não aprovado | Bloqueado |

```bash
# Teste de conectividade a partir de um pod de laboratório (ALTERA o cluster apenas criando e removendo um pod temporário; use em homologação)
kubectl run teste-rede -n extratos --rm -it --restart=Never --image=docker.io/library/busybox:1.36 -- \
  sh -c 'wget -qO- --timeout=3 http://servico-nao-autorizado.outro-ns.svc.cluster.local:8080 || echo "Acesso bloqueado (esperado)"'
```

Use imagens de teste de origem confiável e **limpe** os pods temporários. Ferramentas de observabilidade de fluxos (por exemplo, Hubble no Cilium) ajudam a **descobrir o mapa de comunicações** antes de aplicar a negação por padrão.

## 8. Exemplo prático: segmentação de um cluster de pagamentos

| Etapa | Ação | Resultado |
|---|---|---|
| Descoberta | Observabilidade de fluxos por 3 semanas para mapear as comunicações reais | 214 fluxos legítimos entre 38 serviços; 29 fluxos inesperados investigados |
| Negação por padrão | Políticas de negação de ingresso e de saída por espaço de nomes, em etapas, com permissões explícitas e DNS | 94% dos espaços de nomes com negação por padrão em 8 semanas |
| Ingresso | Tráfego externo somente pelo controlador de ingresso, com WAF e TLS; 6 serviços de balanceador público removidos | Superfície de exposição reduzida em 70% |
| Saída | Gateway de saída com lista de destinos aprovados; metadados bloqueados para pods | 0 saídas diretas à internet |
| Malha de serviços | mTLS estrito e autorização por identidade para os 12 serviços de pagamentos | Tráfego interno criptografado e autenticado |
| Resultado | Em um teste de intrusão, um pod comprometido não conseguiu alcançar outros serviços nem o serviço de metadados | |

## 9. Casos de uso corporativos

- Negação por padrão e permissões explícitas por serviço, versionadas junto às aplicações.
- Gateway de saída e filtros por domínio para cargas críticas.
- Malha de serviços com mTLS e autorização por identidade para sistemas de pagamentos.

## 10. Normas e frameworks relevantes

- Kubernetes: Network Policies; CIS Kubernetes Benchmark (seção 5.3, políticas de rede e CNI); NSA e CISA, Kubernetes Hardening Guidance (segmentação e isolamento de rede)
- NIST SP 800-207 (Zero Trust); NIST SP 800-204A e 800-204B (malhas de serviços e microsserviços); NIST SP 800-53 Rev. 5 (SC-7, SC-8 e AC-4)
- ISO/IEC 27002:2022 (8.20 a 8.22); CSA CCM v4 (IVS)

## 11. Checklist operacional: rede

- [ ] CNI com suporte a políticas de rede confirmado e testado
- [ ] Negação por padrão de ingresso e de saída por espaço de nomes, com permissões explícitas e DNS
- [ ] Mapa de comunicações documentado e verificado por observabilidade de fluxos
- [ ] Ingresso por pontos controlados, com TLS e WAF; serviços internos sem exposição pública; interfaces administrativas privadas
- [ ] Saída por gateways ou proxies com destinos aprovados; serviço de metadados bloqueado para pods
- [ ] mTLS e autorização por identidade entre serviços críticos (malha de serviços ou equivalente)
- [ ] Testes periódicos das políticas (positivos e negativos)
- [ ] Alertas para conexões anômalas e mudanças em políticas de rede
- [ ] Revisão trimestral das políticas

## 12. Referências

- Kubernetes. Network Policies; Services, Load Balancing, and Networking (kubernetes.io/docs).
- Documentação de Calico, Cilium (e Hubble), Istio e Linkerd (versões vigentes).
- Chandramouli, R.; Butcher, Z. NIST SP 800-204A: Building Secure Microservices-based Applications Using Service-Mesh Architecture. 2020.
- Pastas 07, 08, 10 e 18 deste repositório.
