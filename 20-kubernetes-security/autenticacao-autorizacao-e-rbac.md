# Autenticação, Autorização e RBAC

> **Objetivo pedagógico:** controlar o acesso à API do Kubernetes: entender como o servidor de API autentica (certificados, OIDC, tokens de contas de serviço e integração com provedores de nuvem) e autoriza (RBAC e o autorizador de nós); escrever **RBAC de privilégio mínimo**; identificar permissões perigosas (`escalate`, `bind`, `impersonate`, `pods/exec`, leitura de Secrets e `nodes/proxy`); proteger as **contas de serviço** (token não montado por padrão e uma conta por carga); integrar com a identidade de nuvem; e auditar o RBAC com comandos de leitura.

> **Segurança:** os comandos são de leitura, com identificadores fictícios. Confirme a sintaxe e as permissões na documentação vigente.

## 1. Fluxo de uma requisição à API

```mermaid
flowchart LR
    A["Requisição ao servidor de API"] --> B["Autenticação: quem é?"]
    B --> C["Autorização: pode fazer isto? (RBAC e autorizador de nós)"]
    C --> D["Admissão: a requisição respeita as políticas? (arquivo 4)"]
    D --> E["Persistência no etcd e execução"]
    B -. "falha" .-> X["Negada (401)"]
    C -. "falha" .-> Y["Negada (403)"]
    D -. "falha" .-> Z["Rejeitada pela política"]
```

## 2. Autenticação

| Mecanismo | Uso | Observações de segurança |
|---|---|---|
| Certificados de cliente | Componentes do cluster e, em clusters simples, usuários | Difíceis de revogar e de rotacionar: **evitar para usuários humanos** |
| OIDC (OpenID Connect) | Usuários humanos, via provedor de identidade corporativo (SSO e MFA) | **Recomendado**: identidade central, MFA e desligamento imediato |
| Tokens de contas de serviço (vinculados e projetados) | Cargas que chamam a API | Tokens com audiência, validade curta e vinculados ao pod; **desde a versão 1.24 os tokens de longa duração não são mais criados automaticamente** |
| Integração com a identidade do provedor | EKS (entradas de acesso e IAM), AKS (Microsoft Entra ID) e GKE (IAM) | Usar a identidade corporativa e privilégios mínimos no provedor |
| Webhook de autenticação | Integrações customizadas | Avaliar a segurança do serviço |
| Arquivos de tokens estáticos e autenticação básica | Legado | **Não usar** |
| Acesso anônimo | Requisições sem credenciais | **Desabilitar**, salvo para endpoints de saúde estritamente necessários |

Boas práticas: **MFA** para humanos por meio do provedor de identidade, **sem credenciais compartilhadas**, acesso administrativo **temporário e com aprovação** (pasta 06, arquivo 4), e remoção do acesso no desligamento por meio do ciclo de vida de identidades.

## 3. Autorização com RBAC

| Objeto | Descrição |
|---|---|
| Role | Conjunto de permissões **em um espaço de nomes** |
| ClusterRole | Conjunto de permissões **em todo o cluster** ou sobre recursos sem espaço de nomes |
| RoleBinding | Concede uma Role (ou ClusterRole) a *subjects* em um espaço de nomes |
| ClusterRoleBinding | Concede uma ClusterRole a *subjects* em todo o cluster |
| Subject | Usuário, grupo ou conta de serviço |

### Princípios

| Princípio | Prática |
|---|---|
| Privilégio mínimo | Apenas os verbos e os recursos necessários, restritos a espaços de nomes e, se possível, a nomes de recursos |
| Preferir Role e RoleBinding | Evitar ClusterRoleBinding salvo necessidade real |
| Grupos em vez de usuários | Permissões por grupos do provedor de identidade |
| Sem curingas | Evitar `*` em verbos, em recursos e em grupos de API |
| Sem `cluster-admin` permanente | Acesso administrativo temporário e auditado |
| Revisão periódica | Permissões não usadas removidas (pasta 17, arquivo 6) |
| Separação | Funções de leitura, de operação e de administração distintas |

### Exemplo de permissão mínima: uma carga que lê uma configuração específica

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: sa-api-extratos
  namespace: extratos
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: leitor-de-configuracao
  namespace: extratos
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    resourceNames: ["config-extratos"]
    verbs: ["get", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: api-extratos-le-configuracao
  namespace: extratos
subjects:
  - kind: ServiceAccount
    name: sa-api-extratos
    namespace: extratos
roleRef:
  kind: Role
  name: leitor-de-configuracao
  apiGroup: rbac.authorization.k8s.io
```

Muitas cargas **não precisam chamar a API do Kubernetes**: nesses casos, não conceda nenhuma permissão e **não monte o token** da conta de serviço.

## 4. Permissões perigosas

| Permissão | Risco | Orientação |
|---|---|---|
| `*` em recursos e verbos | Equivale a administrador | Proibir; substituir por permissões específicas |
| `escalate` e `bind` em roles e bindings | Permitem conceder permissões maiores que as próprias | Restringir a administradores controlados |
| `impersonate` | Permite agir como outro usuário, grupo ou conta de serviço | Restringir fortemente |
| Criação e edição de roles e bindings | Escalonamento de privilégio | Apenas administradores, com revisão |
| `get`, `list` e `watch` em Secrets | **Leitura de credenciais** (o `list` expõe todos os valores do espaço de nomes) | Conceder de forma mínima; preferir cofres externos (arquivo 6) |
| `create` em pods, deployments, cronjobs e jobs | Executar código arbitrário, inclusive montando Secrets e caminhos do host | Combinar com admissão (arquivo 4) |
| `pods/exec`, `pods/attach` e `pods/portforward` | Acesso interativo aos pods | Restringir a funções de suporte, com auditoria |
| `nodes/proxy` | Acesso à API do kubelet, que pode permitir execução em pods | Proibir para usuários comuns |
| `serviceaccounts/token` (criação) | Emitir tokens de contas de serviço | Restringir |
| Edição de webhooks de admissão e de CRDs | Contornar políticas e persistir | Restringir a administradores da plataforma |
| `persistentvolumes` e `hostPath` | Acesso ao sistema de arquivos do nó | Restringir e usar admissão |

## 5. Contas de serviço

| Prática | Descrição |
|---|---|
| Uma conta de serviço por carga | Evitar a conta `default` e contas compartilhadas |
| A conta `default` sem permissões | Nenhum binding para ela |
| Não montar o token quando não for necessário | `automountServiceAccountToken: false` na conta de serviço e no pod |
| Tokens de curta duração (projetados) | Com audiência definida; evitar Secrets de tokens de longa duração |
| Federação com a identidade de nuvem | Pods acessam o provedor com identidade própria: IRSA ou EKS Pod Identity (AWS), Workload Identity (Azure) e Workload Identity Federation (GKE) (pasta 18, arquivo 6) |
| Proteção contra roubo de token | Detecção de uso de tokens fora do pod; rede restrita; imagens sem shell |
| Revisão | Contas de serviço sem uso ou com permissões amplas removidas |

## 6. Integração com a identidade do provedor de nuvem

| Provedor | Integração de acesso de usuários | Observações |
|---|---|---|
| EKS | Entradas de acesso (*access entries*) vinculadas a principais do IAM e políticas de acesso; o mapa de configuração `aws-auth` é o mecanismo legado | Conceder acesso por grupos e por funções; evitar o grupo `system:masters` |
| AKS | Integração gerenciada com o Microsoft Entra ID, com RBAC do Kubernetes e opção de RBAC do Azure | Usar grupos do Entra ID; desabilitar contas locais quando possível |
| GKE | Papéis do IAM e RBAC do Kubernetes | Conceder o mínimo no IAM e refinar com RBAC |

## 7. Auditoria do RBAC com comandos de leitura

```bash
# Subjects com administrador do cluster (cluster-admin) — somente leitura (requer jq)
kubectl get clusterrolebindings -o json | jq -r '.items[]
  | select(.roleRef.name=="cluster-admin")
  | [.metadata.name, ((.subjects // []) | map(.kind + ":" + .name) | join(","))] | @tsv'

# Permissões efetivas de uma conta de serviço em um espaço de nomes — somente leitura
kubectl auth can-i --list --as=system:serviceaccount:extratos:sa-api-extratos -n extratos

# Pods que usam a conta de serviço padrão — somente leitura
kubectl get pods -A -o json | jq -r '.items[]
  | select(.spec.serviceAccountName=="default")
  | [.metadata.namespace, .metadata.name] | @tsv'

# Quem pode ler Secrets em um espaço de nomes (requer o plugin kubectl-who-can) — somente leitura
kubectl who-can get secrets -n extratos
```

Ferramentas complementares: **kubectl-who-can**, **rbac-tool**, **Kubescape**, **KubiScan** e os relatórios do KSPM (pasta 17, arquivo 6). Revise os resultados de forma periódica e **após mudanças**.

## 8. Padrões inseguros comuns

| Padrão | Risco | Correção |
|---|---|---|
| `ClusterRoleBinding` a `cluster-admin` para pipelines e equipes | Controle total do cluster | Roles específicas por espaço de nomes; acesso temporário |
| Grupo `system:authenticated` ou `system:unauthenticated` com permissões | Acesso amplo ou anônimo | Remover bindings para esses grupos |
| Roles com `*` | Privilégios excessivos | Enumerar permissões mínimas |
| Contas de serviço compartilhadas entre aplicações | Impacto ampliado de um comprometimento | Uma por carga |
| Token da conta de serviço montado em todos os pods | Roubo de credenciais | Não montar quando não necessário |
| Credenciais de longa duração em arquivos kubeconfig | Vazamento persistente | OIDC e credenciais temporárias |
| Permissão de leitura de Secrets ampla | Exposição de credenciais | Cofres externos e RBAC mínimo |
| Acesso anônimo habilitado | Acesso sem autenticação | Desabilitar |

## 9. Exemplo prático: redução de privilégios em um cluster de pagamentos

| Item | Antes | Depois |
|---|---|---|
| Administradores do cluster | 23 usuários e 14 contas de serviço | 4 acessos temporários, por aprovação, via provedor de identidade |
| Autenticação humana | Certificados e kubeconfigs compartilhados | OIDC com MFA e grupos |
| Contas de serviço | 71% dos pods com a conta `default` e token montado | Uma conta por carga; 94% sem token montado |
| Leitura de Secrets | 38 subjects com `get` ou `list` em Secrets | 6, restritos a espaços de nomes e a nomes específicos |
| Permissões perigosas | 9 roles com `*`; 5 com `escalate` ou `bind` | 0 com `*`; 1 com `bind` para a equipe de plataforma |
| Verificação | Revisão trimestral com kubectl-who-can e Kubescape | Desvios tratados em até 30 dias |
| Resultado | Superfície de escalonamento por RBAC reduzida em 85%; um teste de intrusão não conseguiu obter administrador a partir de um pod comprometido | |

## 10. Casos de uso corporativos

- Modelo de RBAC padronizado por função (leitura, operação e administração) por espaço de nomes.
- Acesso administrativo temporário e auditado aos clusters.
- Revisão periódica de permissões e de contas de serviço.

## 11. Normas e frameworks relevantes

- CIS Kubernetes Benchmark (seção 5.1, políticas RBAC e contas de serviço); NSA e CISA, Kubernetes Hardening Guidance (autenticação e autorização)
- NIST SP 800-53 Rev. 5 (AC-2, AC-3, AC-5 e AC-6); NIST SP 800-204B (autenticação e autorização em microsserviços)
- ISO/IEC 27002:2022 (5.15 a 5.18, 8.2 e 8.5); CSA CCM v4 (IAM)

## 12. Checklist operacional: identidade e RBAC

- [ ] Autenticação humana por OIDC com MFA; sem certificados nem credenciais compartilhadas; acesso anônimo desabilitado
- [ ] Acesso administrativo temporário, com aprovação e auditoria; `cluster-admin` sem bindings permanentes
- [ ] RBAC de privilégio mínimo por espaço de nomes; sem curingas; sem bindings para `system:authenticated` ou `system:unauthenticated`
- [ ] Permissões perigosas (`escalate`, `bind`, `impersonate`, Secrets, `pods/exec` e `nodes/proxy`) restritas e revisadas
- [ ] Uma conta de serviço por carga; conta `default` sem permissões; token montado apenas quando necessário
- [ ] Federação de identidade dos pods com o provedor; sem chaves estáticas
- [ ] Revisão periódica do RBAC com ferramentas e relatórios de postura
- [ ] Remoção de acessos no desligamento e revisão de contas de serviço sem uso

## 13. Referências

- Kubernetes. Using RBAC Authorization; Authenticating; Managing Service Accounts (kubernetes.io/docs).
- Documentação de EKS (entradas de acesso), AKS (integração com o Entra ID) e GKE (IAM e RBAC) (versões vigentes).
- Aqua Security. kubectl-who-can; Kubescape (documentação).
- Pastas 06, 17 e 18 deste repositório.
