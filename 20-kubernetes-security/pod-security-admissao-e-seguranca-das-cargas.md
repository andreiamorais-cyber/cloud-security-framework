# Pod Security, Admissão e Segurança das Cargas

> **Objetivo pedagógico:** impor, por política, a execução segura das cargas: entender os **Pod Security Standards** (privileged, baseline e restricted) e o **Pod Security Admission**, configurar o `securityContext` de pods e de contêineres, usar **ValidatingAdmissionPolicy** (CEL), **Kyverno** e **OPA Gatekeeper** para políticas próprias (registros aprovados, proibição de `latest`, limites de recursos e outras), aplicar **RuntimeClass** para isolamento reforçado, introduzir as políticas **em etapas** (auditoria, aviso e imposição) e verificar o resultado com comandos de leitura.

## 1. Controle de admissão

Os **controladores de admissão** avaliam cada requisição de criação ou de alteração de objetos **depois** da autenticação e da autorização, e podem **negar** ou **modificar** o objeto. Transformam padrões de segurança em **regras impostas**, e não em recomendações.

| Mecanismo | Descrição | Uso |
|---|---|---|
| Pod Security Admission (PSA) | Controlador nativo que aplica os **Pod Security Standards** por espaço de nomes | Linha de base de segurança de pods |
| ValidatingAdmissionPolicy (VAP) | Políticas declarativas **nativas** escritas em CEL (Common Expression Language), sem webhooks externos (estável a partir da versão 1.30) | Regras próprias simples e de baixa latência |
| Kyverno | Motor de políticas nativo do Kubernetes, com validação, mutação, geração e verificação de imagens, em YAML | Políticas expressivas sem linguagem nova |
| OPA Gatekeeper | Políticas em Rego, com modelos de restrições | Organizações que já usam o OPA |
| Webhooks de admissão personalizados | Serviços próprios | Casos específicos; atenção à disponibilidade e à segurança do webhook |

**Cuidado:** os webhooks de admissão são **componentes críticos**: se indisponíveis, podem bloquear implantações (ou, com política de falha permissiva, deixar passar violações). Defina a política de falha, a alta disponibilidade e as exceções de espaços de nomes do sistema.

## 2. Pod Security Standards

| Perfil | Descrição | Uso |
|---|---|---|
| `privileged` | Sem restrições | Cargas de infraestrutura confiáveis, em espaços de nomes dedicados |
| `baseline` | Impede escalonamentos de privilégio conhecidos, com poucas restrições | Padrão mínimo para aplicações em geral |
| `restricted` | Segue as boas práticas de endurecimento: usuário sem privilégios, sem elevação, capacidades removidas e seccomp | **Padrão recomendado** para aplicações |

| Requisito do perfil `restricted` (resumo) | Exemplo |
|---|---|
| Não executar como administrador | `runAsNonRoot: true` |
| Sem elevação de privilégios | `allowPrivilegeEscalation: false` |
| Capacidades removidas | `capabilities.drop: ["ALL"]` |
| Perfil seccomp definido | `seccompProfile.type: RuntimeDefault` |
| Sem volumes perigosos | Sem `hostPath` e outros tipos restritos |
| Sem namespaces do host | Sem `hostNetwork`, `hostPID` e `hostIPC` |
| Sem contêineres privilegiados | `privileged` ausente ou falso |

### Aplicação por rótulos do espaço de nomes

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: extratos
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

| Modo | Efeito |
|---|---|
| `enforce` | **Rejeita** pods que violam o perfil |
| `audit` | Permite, mas registra a violação nos registros de auditoria |
| `warn` | Permite, mas mostra um aviso ao usuário |

**Introdução gradual:** aplique `audit` e `warn` primeiro, corrija as violações e só então ative `enforce`. Exceções (por exemplo, para cargas de infraestrutura) devem ser **documentadas**, em espaços de nomes dedicados.

## 3. `securityContext` seguro

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-extratos
  namespace: extratos
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-extratos
  template:
    metadata:
      labels:
        app: api-extratos
    spec:
      serviceAccountName: sa-api-extratos
      automountServiceAccountToken: false
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: api
          image: registro.exemplo.org/extratos/servico@sha256:RESUMO_DA_IMAGEM
          ports:
            - containerPort: 8080
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir:
            medium: Memory
            sizeLimit: 64Mi
```

Pontos de atenção: `readOnlyRootFilesystem` exige volumes graváveis para diretórios temporários (como o `emptyDir` em memória); o resumo da imagem é fictício; ajuste os recursos à carga real.

## 4. ValidatingAdmissionPolicy (nativa, com CEL)

Exemplo de política que exige imagens de um registro aprovado e proíbe a etiqueta `latest` em Deployments, **inicialmente em modo de aviso e auditoria**:

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: imagens-aprovadas-e-sem-latest
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["deployments"]
  validations:
    - expression: "object.spec.template.spec.containers.all(c, c.image.startsWith('registro.exemplo.org/'))"
      message: "Use apenas imagens do registro aprovado (registro.exemplo.org)."
    - expression: "object.spec.template.spec.containers.all(c, !c.image.endsWith(':latest'))"
      message: "A etiqueta latest é proibida: use uma versão fixa ou o resumo da imagem."
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: imagens-aprovadas-e-sem-latest
spec:
  policyName: imagens-aprovadas-e-sem-latest
  validationActions: ["Warn", "Audit"]
  matchResources:
    namespaceSelector:
      matchLabels:
        ambiente: producao
```

Quando a auditoria mostrar que não há violações legítimas, altere `validationActions` para `["Deny"]` (ou `["Deny", "Audit"]`). Para outros tipos de carga (Pods, StatefulSets, DaemonSets, Jobs e CronJobs), crie regras equivalentes; modelos mais completos tratam todos os tipos.

## 5. Kyverno e Gatekeeper

| Aspecto | Kyverno | OPA Gatekeeper |
|---|---|---|
| Linguagem | YAML declarativo | Rego (modelos de restrição e restrições) |
| Funções | Validar, **mutar**, gerar recursos e verificar assinaturas de imagens | Validar e, com extensões, mutar |
| Curva de aprendizado | Menor para equipes de Kubernetes | Maior, porém mais flexível |
| Verificação de imagens | Integrada (`verifyImages`, pasta 19, arquivo 3) | Por integrações |
| Relatórios | Relatórios de políticas nativos | Auditoria periódica das restrições |

Políticas úteis para qualquer motor:

| Política | Objetivo |
|---|---|
| Exigir `restricted` (ou `baseline`) | Padrão de segurança dos pods |
| Proibir pods privilegiados, `hostNetwork`, `hostPID`, `hostIPC` e `hostPath` | Evitar o escape para o nó |
| Exigir `runAsNonRoot`, `allowPrivilegeEscalation: false` e capacidades removidas | Execução restritiva |
| Exigir limites de recursos | Evitar abuso e esgotamento |
| Registros de imagens aprovados, sem `latest`, preferencialmente por resumo | Cadeia de suprimentos |
| Exigir imagens assinadas por identidade esperada | Origem e integridade |
| Exigir rótulos obrigatórios (dono, ambiente e criticidade) | Governança e roteamento de achados |
| Proibir serviços do tipo `LoadBalancer` públicos sem aprovação | Exposição |
| Proibir `exec` e acesso a Secrets por contas de serviço de cargas, via RBAC | Reduzir o impacto |

## 6. Isolamento reforçado com RuntimeClass

O **RuntimeClass** permite selecionar o runtime de contêineres por pod, por exemplo, **gVisor** ou **Kata Containers**, para cargas não confiáveis (pasta 19, arquivo 4).

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: sandbox-gvisor
handler: runsc
---
# No pod ou no template: spec.runtimeClassName: sandbox-gvisor
```

O `handler` depende da configuração do runtime nos nós. Combine com **taints** e seletores para que apenas nós preparados executem essas cargas.

## 7. Cotas, limites e isolamento de recursos

| Objeto | Função |
|---|---|
| ResourceQuota | Limita o consumo total de recursos e de objetos por espaço de nomes |
| LimitRange | Define valores padrão e máximos por contêiner |
| PriorityClass | Protege cargas críticas contra o despejo |
| Pod Disruption Budget | Garante disponibilidade durante manutenção |
| Taints e tolerâncias, afinidades | Isolam cargas por nó |

## 8. Verificações de leitura

```bash
# Espaços de nomes e rótulos de Pod Security — somente leitura
kubectl get ns -L pod-security.kubernetes.io/enforce -L pod-security.kubernetes.io/audit -L pod-security.kubernetes.io/warn

# Pods privilegiados ou com namespaces do host — somente leitura (requer jq)
kubectl get pods -A -o json | jq -r '.items[]
  | select((.spec.hostNetwork==true) or (.spec.hostPID==true) or (.spec.hostIPC==true)
           or any(.spec.containers[]; .securityContext.privileged==true))
  | [.metadata.namespace, .metadata.name] | @tsv'

# Pods com volumes hostPath — somente leitura
kubectl get pods -A -o json | jq -r '.items[]
  | select(any(.spec.volumes[]?; .hostPath != null))
  | [.metadata.namespace, .metadata.name] | @tsv'

# Contêineres sem limites de memória — somente leitura
kubectl get pods -A -o json | jq -r '.items[] | . as $p | .spec.containers[]
  | select(.resources.limits.memory == null)
  | [$p.metadata.namespace, $p.metadata.name, .name] | @tsv'
```

Ferramentas de verificação de manifestos e do cluster: **Kubescape**, **kube-linter**, **Polaris**, **Trivy** e **Checkov** (arquivo 7).

```mermaid
flowchart TD
    A["Requisição de criação ou alteração (kubectl, pipeline ou GitOps)"] --> B["Autenticação e autorização (RBAC)"]
    B --> C["Mutação: valores padrão e ajustes (por exemplo, Kyverno)"]
    C --> D["Validação: Pod Security Admission, ValidatingAdmissionPolicy, Kyverno e Gatekeeper"]
    D --> E{"Conforme?"}
    E -- "Sim" --> F["Objeto persistido e pod agendado"]
    E -- "Não" --> G["Negado, ou avisado e registrado em modo de transição"]
    G --> H["Equipe corrige o manifesto; indicadores de violações acompanhados"]
```

## 9. Exemplo prático: introdução do padrão `restricted` em oito clusters

| Fase | Ação | Resultado |
|---|---|---|
| Semana 1 | Rótulos `audit` e `warn` em `restricted` em todos os espaços de nomes de aplicações | 412 cargas em violação (72% por falta de `runAsNonRoot` e de capacidades removidas) |
| Semanas 2 a 6 | Modelos de Helm e de Kustomize ajustados; equipes corrigem; exceções documentadas em 9 espaços de nomes de infraestrutura | 38 violações restantes |
| Semana 7 | `enforce: restricted` em produção; `baseline` para os 9 espaços de infraestrutura | Nenhuma interrupção |
| Semana 8 | Política VAP: registros aprovados, sem `latest` e limites de recursos, em Warn e Audit; depois Deny | 17 violações corrigidas antes da imposição |
| Continuamente | Relatórios mensais de violações e de exceções | Pods privilegiados em produção: 11 para 0 |
| Resultado | 96% das cargas conformes com `restricted`; implantações fora do padrão são impedidas | |

## 10. Casos de uso corporativos

- Padrão de segurança de pods imposto por admissão em todos os clusters.
- Biblioteca de políticas versionada, testada e aplicada por GitOps.
- Isolamento reforçado de cargas não confiáveis com RuntimeClass.

## 11. Normas e frameworks relevantes

- Pod Security Standards e Pod Security Admission (Kubernetes); CIS Kubernetes Benchmark (seção 5.2, políticas de pods; 5.7, políticas gerais); NSA e CISA, Kubernetes Hardening Guidance (segurança de pods)
- NIST SP 800-190; NIST SP 800-53 Rev. 5 (CM-6, CM-7, AC-6 e SC-39); ISO/IEC 27002:2022 (8.9, 8.19 e 8.27)
- Documentação de ValidatingAdmissionPolicy, Kyverno, OPA Gatekeeper e RuntimeClass

## 12. Checklist operacional: Pod Security e admissão

- [ ] Pod Security Admission com `restricted` (ou `baseline`) por espaço de nomes, introduzido em `audit` e `warn` antes de `enforce`
- [ ] `securityContext` seguro em todas as cargas: sem administrador, sem elevação, capacidades removidas, seccomp e raiz somente leitura
- [ ] Políticas de admissão para registros aprovados, sem `latest`, limites de recursos, rótulos obrigatórios e proibição de `hostPath`, namespaces do host e privilégios
- [ ] Webhooks de admissão com alta disponibilidade, política de falha definida e exceções para espaços de nomes do sistema
- [ ] Exceções documentadas, com dono, justificativa e revisão; espaços de nomes de infraestrutura segregados
- [ ] RuntimeClass e nós dedicados para cargas não confiáveis
- [ ] ResourceQuota, LimitRange e PriorityClass configurados
- [ ] Verificação contínua dos clusters e dos manifestos; indicadores de violações acompanhados
- [ ] Revisão trimestral das políticas

## 13. Referências

- Kubernetes. Pod Security Standards; Pod Security Admission; Validating Admission Policy; RuntimeClass (kubernetes.io/docs).
- Kyverno (kyverno.io) e OPA Gatekeeper (open-policy-agent.github.io/gatekeeper) (documentação).
- NSA e CISA. Kubernetes Hardening Guidance.
- Pastas 15, 18 e 19 deste repositório.
