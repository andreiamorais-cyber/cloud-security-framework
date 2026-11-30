# Segredos, Dados e Cadeia de Suprimentos no Kubernetes

> **Objetivo pedagógico:** proteger o que o cluster guarda e o que ele executa: entender os limites dos **Secrets** do Kubernetes (codificados em base64, e não criptografados por padrão) e adotar **cofres externos** (External Secrets Operator e Secrets Store CSI Driver); proteger **volumes, instantâneos e backups**; verificar **imagens** na admissão; tratar a segurança de **Helm, manifestos e operadores**; usar **GitOps** com controle de mudanças; e verificar manifestos com ferramentas de análise.

> **Segurança:** os comandos listam apenas **metadados** de Secrets, sem exibir valores. Os exemplos usam identificadores fictícios. Confirme a sintaxe e as versões na documentação.

## 1. Secrets do Kubernetes: o que são e o que não são

| Fato | Consequência |
|---|---|
| Os valores são armazenados em **base64**, que é **codificação, e não criptografia** | Quem lê o objeto lê o segredo |
| Por padrão, ficam em texto claro no etcd | Criptografia em repouso deve ser configurada (arquivo 3) |
| Qualquer pessoa com `get`, `list` ou `watch` em Secrets no espaço de nomes lê os valores | RBAC mínimo e cofres externos (arquivo 2) |
| Quem pode **criar pods** em um espaço de nomes pode montar os Secrets daquele espaço de nomes | Controle de criação de pods e admissão (arquivo 4) |
| Segredos em variáveis de ambiente aparecem em depuração, em registros e em processos filhos | Preferir arquivos montados em memória |
| Os manifestos com segredos em repositórios de código | Vazamento; nunca versionar segredos em texto claro |

## 2. Estratégias para segredos

| Estratégia | Descrição | Observações |
|---|---|---|
| Cofre externo com sincronização (External Secrets Operator) | O operador busca os segredos em um cofre (AWS Secrets Manager, Azure Key Vault, Google Secret Manager ou HashiCorp Vault) e cria Secrets no cluster | Os valores **ainda existem como Secrets** no cluster: proteger com criptografia e RBAC |
| Montagem direta do cofre (Secrets Store CSI Driver) | Os segredos são montados como volumes nos pods, a partir do cofre, **sem** necessariamente criar Secrets | Reduz a presença de segredos no etcd; opção de sincronização para Secrets, se necessário |
| Credenciais dinâmicas e de curta duração | Cofres emitem credenciais por carga, com validade curta (por exemplo, para bancos de dados) | Reduz o impacto de vazamentos |
| Identidade da carga em vez de segredos | Pods acessam serviços de nuvem com identidade federada, sem chaves (pasta 18, arquivo 6) | Preferível sempre que possível |
| Segredos selados (Sealed Secrets) | Segredos criptografados, que podem ser versionados com segurança em repositórios, e só são decifrados no cluster | Útil para GitOps; gerenciar as chaves do controlador |
| Criptografia de Secrets no etcd com KMS | Proteção em repouso (arquivo 3) | Complementar |

### Exemplo: ExternalSecret (External Secrets Operator, ilustrativo)

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: credencial-banco
  namespace: extratos
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: cofre-corporativo
    kind: ClusterSecretStore
  target:
    name: credencial-banco
  data:
    - secretKey: senha
      remoteRef:
        key: producao/extratos/banco
        property: senha
```

A versão da API e os campos variam conforme a versão do operador: confirme na documentação. O **repositório de segredos** (`ClusterSecretStore`) é, ele próprio, um ponto crítico: restrinja quem pode criá-lo e quais espaços de nomes podem usá-lo.

### Práticas de consumo

| Prática | Descrição |
|---|---|
| Montar como arquivos, e não como variáveis de ambiente | Menor exposição; uso de `tmpfs` |
| Secrets imutáveis quando possível | Evita alterações inesperadas |
| Um Secret por finalidade e por carga | Privilégio mínimo |
| Rotação automática | Cofres e reinício controlado dos pods ao rotacionar |
| Sem segredos em ConfigMaps, rótulos, anotações ou registros | Esses objetos não têm a mesma proteção |
| Varredura de segredos em manifestos e repositórios | Pipeline (pasta 21) |
| Resposta a exposição | Rotação imediata e investigação de uso |

```bash
# Lista de Secrets (somente metadados: espaço de nomes, nome e tipo; NÃO exibe os valores) — somente leitura
kubectl get secrets -A -o custom-columns=ESPACO:.metadata.namespace,NOME:.metadata.name,TIPO:.type

# Tokens de contas de serviço de longa duração (Secrets do tipo service-account-token) — indicam credenciais persistentes — somente leitura
kubectl get secrets -A --field-selector type=kubernetes.io/service-account-token \
  -o custom-columns=ESPACO:.metadata.namespace,NOME:.metadata.name
```

## 3. Dados persistentes, instantâneos e backups

| Aspecto | Prática |
|---|---|
| Criptografia de volumes | Classes de armazenamento (`StorageClass`) com criptografia habilitada e chaves gerenciadas pelo cliente (pasta 10) |
| Isolamento | Volumes por carga e por espaço de nomes; evitar o compartilhamento entre aplicações de sensibilidades diferentes |
| Permissões | Propriedade e permissões alinhadas ao usuário da carga (`fsGroup`) |
| `hostPath` | Proibir (arquivo 4) |
| Instantâneos | Controle de quem pode criar e restaurar (`VolumeSnapshot`); criptografia e retenção |
| Backups do cluster e dos dados | Ferramentas como o Velero, com backups **criptografados, imutáveis e isolados**, acesso restrito e **restauração testada** (pasta 09) |
| Segredos nos backups | Os backups do cluster contêm Secrets: proteger como dados críticos |
| Retenção e eliminação | Remover volumes e instantâneos ao descomissionar, com eliminação segura |

## 4. Cadeia de suprimentos no Kubernetes

| Elemento | Risco | Controle |
|---|---|---|
| Imagens de contêineres | Imagens maliciosas, adulteradas ou vulneráveis | Registros aprovados, assinatura, resumo e varredura (pasta 19, arquivo 3; pasta 15, arquivo 6) |
| Verificação na admissão | Implantar imagens não autorizadas | Verificação de assinaturas com Kyverno (`verifyImages`), `policy-controller` do Sigstore ou Ratify |
| Charts do Helm | Código de terceiros com permissões amplas e valores padrão inseguros | Origem confiável, revisão do conteúdo, fixação de versões, hospedagem em registro OCI e verificação de assinaturas e de proveniência |
| Manifestos e Kustomize | Configurações inseguras | Verificação com ferramentas de análise e políticas de admissão |
| Operadores e CRDs de terceiros | Controladores com privilégios altos e novas superfícies de API | Avaliação do fornecedor, privilégios mínimos, atualização e monitoramento (pasta 16, arquivo 6) |
| Complementos (ingresso, malha, CNI e monitoramento) | Vulnerabilidades e privilégios altos | Inventário, atualização e isolamento |
| Pipelines e GitOps | Alteração indevida do que é implantado | Revisão obrigatória, commits assinados, proteção de ramos e identidades mínimas |
| Dependências e bases | Componentes vulneráveis ou maliciosos | SBOM, varredura e catálogo aprovado (pasta 15) |

### GitOps com segurança

| Prática | Descrição |
|---|---|
| Repositório como fonte da verdade | O estado desejado do cluster fica no Git; ferramentas (por exemplo, Argo CD e Flux) reconciliam |
| Revisão e proteção de ramos | Alterações por *pull request*, com revisão e verificações automáticas |
| Commits assinados e verificados | Rastreabilidade da autoria |
| Permissões mínimas do agente de GitOps | O agente tem poder amplo no cluster: restringir por espaço de nomes e por projeto |
| Segredos fora do repositório (ou selados) | Nunca em texto claro |
| Detecção de deriva | Alterações manuais são detectadas e revertidas (pasta 17, arquivo 5) |
| Separação de ambientes | Repositórios e permissões distintos para produção |

## 5. Verificação de manifestos e de *charts*

| Ferramenta | Função |
|---|---|
| Kubescape | Verifica manifestos, *charts* e clusters contra estruturas (NSA, MITRE e CIS) |
| kube-linter | Linter de manifestos e de *charts* do Helm, com verificações de segurança |
| Polaris | Verificações de boas práticas e de segurança |
| Trivy (configuração) e Checkov | Verificação de configuração e de infraestrutura como código |
| kubeconform | Validação de esquemas de manifestos |
| Conftest | Políticas próprias em Rego sobre manifestos (pasta 19, arquivo 6) |

```bash
# Verificações de manifestos no pipeline (somente leitura sobre os arquivos)
kube-linter lint manifests/
kubescape scan framework nsa manifests/
trivy config --severity HIGH,CRITICAL manifests/
```

## 6. Exemplo prático: cofre externo e imagens verificadas

| Item | Antes | Depois |
|---|---|---|
| Segredos | Secrets em texto claro versionados no repositório; senhas em variáveis de ambiente | Cofre externo com identidade de carga; montagem em arquivos temporários; rotação de 30 dias |
| Secrets no etcd | Sem criptografia | Criptografia com chaves do cliente |
| RBAC | 38 subjects com acesso de leitura a Secrets | 6 subjects, restritos |
| Tokens de longa duração | 17 Secrets de tokens de contas de serviço | 0 (tokens projetados de curta duração) |
| Backups | Sem criptografia, com acesso amplo | Criptografados, imutáveis e isolados, com restauração testada |
| Imagens | Qualquer registro permitido | Apenas registro aprovado, com assinatura verificada na admissão |
| Charts | 11 *charts* de terceiros sem revisão | Revisados, versionados, hospedados em registro interno e verificados |
| GitOps | Alterações diretas por `kubectl` | Alterações por *pull request*, com revisão e detecção de deriva |
| Resultado | 100% dos segredos em cofre; 0 segredos em repositórios; implantação de imagens não autorizadas impedida | |

## 7. Casos de uso corporativos

- Plataforma de segredos integrada à identidade das cargas, com rotação e auditoria.
- Política de verificação de imagens e de *charts* para todos os clusters.
- GitOps com revisão, commits assinados e detecção de deriva.

## 8. Normas e frameworks relevantes

- CIS Kubernetes Benchmark (seção 5.4, gestão de segredos; 5.5, gestão de confiança em imagens); NSA e CISA, Kubernetes Hardening Guidance; Kubernetes: Good practices for Secrets
- NIST SP 800-190; NIST SP 800-218 (SSDF) e NIST SP 800-161 Rev. 1; NIST SP 800-53 Rev. 5 (SC-12, SC-28, SI-7 e SR)
- ISO/IEC 27002:2022 (8.24, 8.28 e 5.21); SLSA; Sigstore; OWASP Kubernetes Security Cheat Sheet

## 9. Checklist operacional: segredos, dados e cadeia de suprimentos

- [ ] Secrets criptografados em repouso e protegidos por RBAC mínimo; nenhum segredo em repositórios, ConfigMaps ou variáveis expostas
- [ ] Cofre externo com identidade da carga, credenciais dinâmicas e rotação; segredos montados como arquivos temporários
- [ ] Sem tokens de contas de serviço de longa duração
- [ ] Volumes criptografados, isolados por carga e sem `hostPath`
- [ ] Backups e instantâneos criptografados, imutáveis, com acesso restrito e restauração testada
- [ ] Imagens de registros aprovados, assinadas e verificadas na admissão
- [ ] Charts, operadores, CRDs e complementos avaliados, versionados, atualizados e monitorados
- [ ] GitOps com revisão, commits assinados, permissões mínimas do agente e detecção de deriva
- [ ] Manifestos e charts verificados por ferramentas e por políticas no pipeline
- [ ] Revisão trimestral

## 10. Referências

- Kubernetes. Good practices for Kubernetes Secrets; Encrypting Confidential Data at Rest (kubernetes.io/docs).
- External Secrets Operator (external-secrets.io); Secrets Store CSI Driver (secrets-store-csi-driver.sigs.k8s.io); Sealed Secrets; Velero (documentação).
- Argo CD e Flux (documentação); Kubescape, kube-linter, Polaris e Trivy (documentação).
- Pastas 09, 10, 15, 17, 18, 19 e 21 deste repositório.
