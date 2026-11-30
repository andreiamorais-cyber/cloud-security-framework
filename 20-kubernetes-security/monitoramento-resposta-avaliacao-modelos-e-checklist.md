# Monitoramento, Resposta, Avaliação, Modelos e Checklist

> **Objetivo pedagógico:** operar a segurança de clusters no dia a dia: coletar e analisar os **registros de auditoria** e de execução, aplicar um **catálogo de detecções de Kubernetes**, usar serviços e ferramentas de **detecção** dos provedores e de código aberto, **conter** pods e nós comprometidos sem destruir evidências, **avaliar** continuamente com benchmarks e ferramentas, definir **indicadores**, analisar eventos de auditoria com DuckDB, e usar modelos e um checklist completo.

> **Segurança:** as ações de contenção abaixo **alteram o cluster**. Use-as em incidentes autorizados, conforme o plano de resposta (pasta 22), ou em laboratório. Os identificadores são fictícios.

## 1. Fontes de dados

| Fonte | O que mostra | Observações |
|---|---|---|
| Registros de auditoria do servidor de API | Quem fez o quê: criação de pods, `exec`, acesso a Secrets, alterações de RBAC e de webhooks | Habilitar e enviar ao SIEM (arquivo 3) |
| Registros do plano de controle gerenciado | Autenticação, controladores e agendador | Por exemplo, os tipos de registros do EKS; registros de diagnóstico do AKS e do GKE |
| Registros do plano de controle da nuvem | Alterações no cluster e nas identidades e redes relacionadas | Pasta 13 |
| Eventos do Kubernetes | Falhas de agendamento, de admissão e reinícios | Úteis para a investigação |
| Detecção em tempo de execução nos nós | Processos, arquivos e rede dos contêineres | Falco, Tetragon e serviços dos provedores (pasta 18, arquivo 3) |
| Registros de aplicações e de ingresso | Requisições e erros | Detecção de abuso |
| Fluxos de rede | Comunicações entre pods e para fora | Observabilidade de rede e fluxos da VPC |
| Relatórios de admissão e de políticas | Violações e exceções | Kyverno, Gatekeeper e PSA |

## 2. Catálogo de detecções de Kubernetes

| ID | Detecção | Fonte | ATT&CK | Resposta sugerida |
|---|---|---|---|---|
| K8S-001 | Requisições anônimas ao servidor de API com sucesso | Auditoria | T1190 | Investigar; verificar a configuração de acesso anônimo |
| K8S-002 | `exec`, `attach` ou `port-forward` em pods de produção | Auditoria | T1609 | Verificar a autorização; investigar se inesperado |
| K8S-003 | Criação de pod privilegiado, com `hostPath` ou com namespaces do host | Auditoria e admissão | T1610, T1611 | Investigar; isolar o nó se confirmado |
| K8S-004 | Criação ou alteração de ClusterRoleBinding, em especial para `cluster-admin` | Auditoria | T1098 | Verificar o processo de mudança; reverter se indevido |
| K8S-005 | Leitura ou listagem de Secrets por identidades não esperadas | Auditoria | T1552.007 | Investigar e rotacionar segredos acessados |
| K8S-006 | Uso de tokens de contas de serviço fora do pod ou de origens incomuns | Auditoria e rede | T1528 | Revogar o token; isolar a carga |
| K8S-007 | Criação de CronJobs, de DaemonSets ou de Jobs fora do pipeline | Auditoria | T1053 | Verificar a origem; investigar persistência |
| K8S-008 | Alteração ou criação de webhooks de admissão e de CRDs | Auditoria | T1562 | Investigar tentativa de contornar políticas |
| K8S-009 | Acesso ao kubelet ou ao `nodes/proxy` | Auditoria e rede | T1613 | Investigar |
| K8S-010 | Shell interativo ou execução de ferramentas inesperadas em contêineres | Detecção em execução | T1059, T1609 | Isolar e investigar (pasta 18, arquivo 3) |
| K8S-011 | Pods consumindo CPU de forma anômala ou conectando a *pools* de mineração | Métricas e rede | T1496 | Isolar; revisar a origem |
| K8S-012 | Acesso ao serviço de metadados da nuvem a partir de pods | Execução e rede | T1552.005 | Isolar; revogar credenciais do nó e da carga |
| K8S-013 | Implantação de imagens de registros não aprovados ou sem assinatura | Admissão | T1525, T1195 | Investigar a origem; bloquear |
| K8S-014 | Desativação de registros de auditoria ou de detecção do cluster | Plano de controle da nuvem | T1562.008 | Tratar como incidente |
| K8S-015 | Serviço do tipo `LoadBalancer` público criado sem aprovação | Auditoria | T1190 | Verificar a exposição; reverter |

Cada detecção deve ter **dono, severidade, fonte de dados, resposta e teste** (pasta 13, arquivo 4; pasta 16, arquivo 5).

## 3. Serviços e ferramentas de detecção

| Categoria | Exemplos |
|---|---|
| Serviços dos provedores | Amazon GuardDuty (monitoramento de registros de auditoria do EKS e monitoramento de tempo de execução), Microsoft Defender for Containers e Security Command Center (detecção de ameaças em contêineres e postura do GKE) |
| Detecção em tempo de execução de código aberto | Falco (inclusive com o plugin de eventos de auditoria do Kubernetes), Tetragon e Tracee |
| Plataformas comerciais de proteção de cargas e CNAPP | Visibilidade, detecção e resposta integradas |
| Análise de registros | SIEM e consultas sobre os registros de auditoria |

## 4. Análise de eventos de auditoria com DuckDB

`auditoria_k8s.csv` (fictício, derivado de registros de auditoria):

```
momento,usuario,verbo,recurso,subrecurso,espaco,codigo,origem
2026-11-27T09:12:44Z,maria.suporte@exemplo.org,create,pods,exec,extratos,101,10.20.4.15
2026-11-27T09:40:10Z,system:serviceaccount:extratos:sa-api-extratos,list,secrets,,extratos,200,10.20.8.31
2026-11-27T10:05:02Z,system:anonymous,get,namespaces,,,403,203.0.113.9
2026-11-27T10:21:55Z,pipeline-producao,create,deployments,,extratos,201,198.51.100.20
2026-11-27T11:02:33Z,joao.dev@exemplo.org,create,clusterrolebindings,,,201,10.20.4.77
```

```sql
-- Eventos relevantes para triagem: exec em pods, listagem de Secrets por contas de serviço de aplicações,
-- requisições anônimas e criação de ClusterRoleBinding
SELECT momento, usuario, verbo, recurso, subrecurso, espaco, codigo, origem,
       CASE
         WHEN recurso = 'pods' AND subrecurso IN ('exec', 'attach', 'portforward') THEN 'K8S-002: acesso interativo a pod'
         WHEN recurso = 'secrets' AND verbo IN ('get', 'list') AND usuario NOT LIKE 'system:%'
              THEN 'K8S-005: leitura de Secrets por usuario humano'
         WHEN recurso = 'secrets' AND verbo IN ('get', 'list') AND usuario LIKE 'system:serviceaccount:%'
              THEN 'K8S-005: leitura de Secrets por conta de servico (verificar se esperado)'
         WHEN usuario = 'system:anonymous' THEN 'K8S-001: requisicao anonima'
         WHEN recurso = 'clusterrolebindings' AND verbo IN ('create', 'update', 'patch') THEN 'K8S-004: alteracao de ClusterRoleBinding'
       END AS deteccao
FROM read_csv_auto('auditoria_k8s.csv')
WHERE (recurso = 'pods' AND subrecurso IN ('exec', 'attach', 'portforward'))
   OR (recurso = 'secrets' AND verbo IN ('get', 'list'))
   OR usuario = 'system:anonymous'
   OR (recurso = 'clusterrolebindings' AND verbo IN ('create', 'update', 'patch'))
ORDER BY momento;
```

Os registros reais têm muitos campos adicionais e **volume elevado**: use o SIEM para a operação contínua e o DuckDB para análises pontuais e exercícios.

## 5. Resposta a pods e a nós comprometidos

```mermaid
flowchart TD
    A["Alerta: atividade suspeita em um pod ou nó"] --> B["Triagem: confirmar com o contexto (carga, imagem, identidade, rede e auditoria)"]
    B --> C{"Comprometimento provável?"}
    C -- "Não" --> D["Registrar o falso positivo e ajustar a detecção"]
    C -- "Sim" --> E["Isolar o pod: retirar do serviço e aplicar política de quarentena, sem excluí-lo"]
    E --> F["Preservar evidências: registros, eventos, definição do pod, imagem (resumo) e, se necessário, instantâneo do nó"]
    F --> G["Conter a identidade: revogar tokens e credenciais da conta de serviço e da identidade de nuvem; rotacionar segredos acessíveis"]
    G --> H["Investigar: vetor de entrada, movimentação lateral, acesso a Secrets e a outros recursos"]
    H --> I["Erradicar e recuperar: substituir por imagem confiável e corrigida; corrigir a causa; verificar"]
    I --> J["Lições: RBAC, admissão, rede, detecções e playbook"]
```

### 5.1 Isolamento de um pod mantendo-o para análise (ilustrativo)

Uma técnica clássica: **alterar os rótulos** do pod para que ele deixe de ser selecionado pelo Service e pelo controlador (o ReplicaSet cria um pod substituto), e **aplicar uma política de rede de quarentena** que isola o pod comprometido, preservando-o para análise.

```yaml
# Política de quarentena: pods com o rótulo quarentena=true ficam sem ingresso e sem saída
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: quarentena
  namespace: extratos
spec:
  podSelector:
    matchLabels:
      quarentena: "true"
  policyTypes:
    - Ingress
    - Egress
```

```bash
# Coleta de informações (somente leitura)
kubectl get pod pod-suspeito -n extratos -o yaml > pod-suspeito.yaml
kubectl describe pod pod-suspeito -n extratos > pod-suspeito-descricao.txt
kubectl logs pod-suspeito -n extratos --all-containers --timestamps > pod-suspeito-registros.txt
kubectl get events -n extratos --sort-by=.lastTimestamp > eventos.txt

# Contenção (ALTERA o cluster: apenas em incidente autorizado ou laboratório)
# Remove o rótulo "app" (o pod deixa o Service e o ReplicaSet) e adiciona o rótulo de quarentena
kubectl label pod pod-suspeito -n extratos app- quarentena=true
# Impede novos agendamentos no nó suspeito (cordon), sem encerrar as cargas existentes
kubectl cordon no-suspeito
```

A política de quarentena exige um CNI com suporte a NetworkPolicy. **Não exclua** o pod antes de coletar as evidências. Se o comprometimento envolver o **nó** (por exemplo, escape de contêiner), isole o nó, capture um instantâneo do disco e substitua-o (pasta 18, arquivo 7; pasta 23).

### 5.2 Contenção da identidade

| Ação | Descrição |
|---|---|
| Revogar tokens da conta de serviço | Remover permissões da conta de serviço e recriar a conta; tokens projetados expiram, mas **revogar o acesso** reduz o risco imediato |
| Identidade de nuvem do pod | Revogar sessões e credenciais da identidade (pasta 18, arquivo 7) |
| Rotacionar segredos | Todos os Secrets acessíveis ao pod e ao espaço de nomes |
| Revisar RBAC e auditoria | Verificar o que a conta de serviço fez (pesquisar nos registros de auditoria) |
| Verificar a imagem | Se a imagem for a origem, revisar todas as cargas que a usam (pasta 19, arquivo 7) |

## 6. Avaliação contínua

| Avaliação | Ferramentas e frequência |
|---|---|
| Benchmark CIS | kube-bench e os benchmarks específicos de EKS, AKS e GKE; trimestral e após mudanças |
| Verificação de postura | Kubescape (estruturas NSA, MITRE e CIS), Trivy e ferramentas de KSPM; contínua (pasta 17, arquivo 6) |
| Verificação de manifestos | kube-linter, Polaris e Conftest no pipeline; a cada alteração |
| Revisão de RBAC | kubectl-who-can e rbac-tool; trimestral |
| Teste de intrusão e equipe roxa | Cenários de pod comprometido, de roubo de token e de implantação de imagem não autorizada (pasta 16, arquivos 4 e 5); anual |
| Verificação de políticas | Testes automáticos de admissão e de rede (positivos e negativos); a cada mudança de política |
| Exercícios de resposta | Mesa e técnicos; semestral (pasta 22) |

## 7. Indicadores

| Família | Indicador | Definição | Meta típica |
|---|---|---|---|
| Exposição | Clusters com servidor de API privado ou restrito | Conformes ÷ total | 100% |
| Identidade | Subjects com `cluster-admin` permanente | Contagem | Zero |
| Identidade | Pods com token de conta de serviço montado sem necessidade | Contagem ÷ total | Abaixo de 5% |
| Cargas | Espaços de nomes de aplicações com `restricted` em `enforce` | Conformes ÷ total | Acima de 95% |
| Cargas | Pods privilegiados ou com `hostPath` fora de espaços de infraestrutura | Contagem | Zero |
| Rede | Espaços de nomes com negação por padrão | Conformes ÷ total | Acima de 95% |
| Dados | Clusters com Secrets criptografados com chaves do cliente | Conformes ÷ total | 100% |
| Cadeia | Pods com imagens assinadas de registros aprovados | Conformes ÷ total | 100% em produção |
| Visibilidade | Clusters com auditoria e detecção em execução enviadas ao SIEM | Conformes ÷ total | 100% |
| Versões | Clusters dentro do suporte | Conformes ÷ total | 100% |
| Conformidade | Aprovação no benchmark CIS (itens sob responsabilidade do cliente) | Aprovados ÷ verificados | Acima de 90% |
| Resposta | Tempo médio de contenção de pods comprometidos em exercício | Do alerta ao isolamento | Abaixo de 1 hora |
| Resultado | Incidentes por falhas de configuração de clusters | Contagem | Zero |

## 8. Modelos

### 8.1 Padrão de segurança de Kubernetes (resumo por criticidade)

| Controle | Crítico | Alto | Médio |
|---|---|---|---|
| Servidor de API privado | Obrigatório | Obrigatório | Restrito por origens |
| Autenticação OIDC com MFA; sem acesso anônimo | Obrigatório | Obrigatório | Obrigatório |
| RBAC mínimo e acesso administrativo temporário | Obrigatório | Obrigatório | Obrigatório |
| Auditoria enviada ao SIEM | Obrigatório | Obrigatório | Obrigatório |
| Secrets com KMS e cofre externo | Obrigatório | Obrigatório | Criptografia obrigatória |
| Pod Security `restricted` (enforce) | Obrigatório | Obrigatório | `baseline` no mínimo |
| Admissão: registros aprovados, assinatura e sem `latest` | Obrigatório | Obrigatório | Registros aprovados |
| Negação por padrão de rede e controle de saída | Obrigatório | Obrigatório | Negação de ingresso |
| mTLS entre serviços | Obrigatório | Recomendado | Opcional |
| Detecção em tempo de execução | Obrigatório | Obrigatório | Recomendado |
| Nós imutáveis, sem SSH e com metadados protegidos | Obrigatório | Obrigatório | Obrigatório |
| Versão dentro do suporte | Obrigatório | Obrigatório | Obrigatório |

### 8.2 Lista de integração de um novo cluster

| Item | Verificação |
|---|---|
| Criado por infraestrutura como código, em conta e rede padrão | |
| Servidor de API privado ou restrito; OIDC; sem acesso anônimo | |
| Registros do plano de controle habilitados e enviados ao SIEM | |
| Criptografia de Secrets com chaves do cliente | |
| Pod Security, políticas de admissão e verificação de imagens ativas | |
| CNI com políticas de rede; negação por padrão aplicada | |
| Nós imutáveis, sem SSH, com metadados protegidos e detecção em execução | |
| RBAC inicial mínimo; grupos do provedor de identidade | |
| Dono, criticidade e calendário de atualização registrados | |
| Benchmark executado e desvios tratados | |

### 8.3 Playbook: pod ou nó comprometido (resumo)

| Etapa | Ação | Responsável |
|---|---|---|
| 1. Triagem | Confirmar o alerta com o contexto | SOC |
| 2. Decisão | Aprovação do líder de incidente para cargas críticas | Líder de incidente |
| 3. Isolamento | Quarentena por rótulos e política de rede; `cordon` do nó, se necessário | SOC e plataforma |
| 4. Preservação | Registros, eventos, definição do pod, resumo da imagem e instantâneo do nó, se aplicável | Forense |
| 5. Contenção da identidade | Revogar a conta de serviço e a identidade de nuvem; rotacionar Secrets | Segurança e plataforma |
| 6. Investigação | Auditoria, vetor de entrada, movimentação lateral e dados afetados | SOC e forense |
| 7. Erradicação e recuperação | Substituir por imagem confiável; corrigir a causa; verificar | Plataforma e produto |
| 8. Comunicação | Partes internas, clientes e reguladores, conforme a avaliação | Líder de incidente e jurídico |
| 9. Lições | RBAC, admissão, rede, detecções e playbook atualizados | Todos |

### 8.4 Relatório mensal (1 página)

| Seção | Conteúdo |
|---|---|
| Panorama | Clusters, versões, cobertura de auditoria e de detecção |
| Risco | Desvios críticos, RBAC excessivo, pods fora do padrão e exposições |
| Conformidade | Benchmark e verificações de postura |
| Detecção e resposta | Alertas relevantes, tempo de contenção e exercícios |
| Exceções | Novas, ativas e vencidas |
| Decisões solicitadas | Recursos e aceitações |
| Próximos passos | Prioridades do mês |

## 9. Checklist de segurança de Kubernetes

**Escopo:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 9.1 Acesso e plano de controle

- [ ] Servidor de API privado ou restrito; OIDC com MFA; acesso anônimo desabilitado
- [ ] RBAC mínimo; sem `cluster-admin` permanente; contas de serviço dedicadas e sem token desnecessário
- [ ] Auditoria habilitada, sem conteúdo de Secrets, enviada ao SIEM; Secrets criptografados com KMS
- [ ] kubelet protegido; nós imutáveis e sem SSH; clusters dentro do suporte

### 9.2 Cargas, rede e cadeia

- [ ] Pod Security `restricted`, `securityContext` seguro e políticas de admissão em `enforce`
- [ ] Negação por padrão de rede, controle de saída e metadados bloqueados; mTLS onde aplicável
- [ ] Segredos em cofre; imagens assinadas de registros aprovados; charts e GitOps com controles

### 9.3 Detecção, resposta e governança

- [ ] Catálogo de detecções de Kubernetes ativo e validado
- [ ] Playbook de pod e de nó comprometidos testado; evidências preservadas
- [ ] Avaliação contínua (benchmarks e postura) e indicadores reportados mensalmente

## 10. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem exposição do servidor de API, privilégios excessivos permanentes ou ausência de auditoria, com plano e prazos |
| Não conforme | Servidor de API exposto sem restrição, acesso anônimo, `cluster-admin` amplo, ausência de auditoria, Secrets sem proteção, ausência de admissão em produção ou de playbook de contenção; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 11. Exemplo prático: resultado de um ano de programa

| Indicador | Início | Após 12 meses |
|---|---|---|
| Clusters com servidor de API privado ou restrito | 5 de 8 | 8 de 8 |
| Subjects com `cluster-admin` permanente | 37 | 0 |
| Espaços de nomes com `restricted` em `enforce` | 0% | 96% |
| Espaços de nomes com negação por padrão de rede | 25% | 94% |
| Auditoria e detecção em execução enviadas ao SIEM | 3 de 8 | 8 de 8 |
| Pods com imagens assinadas de registros aprovados | 0% | 100% em produção |
| Aprovação no benchmark CIS | 58% | 92% |
| Tempo médio de contenção em exercício | 5 horas | 35 minutos |
| Incidentes por falhas de configuração | 3 | 0 |

## 12. Casos de uso corporativos

- Painel de segurança de clusters com conformidade, exposição e tendência.
- Catálogo de detecções de Kubernetes integrado ao SOC e validado por equipe roxa.
- Relatórios mensais ao comitê de riscos e evidências para auditorias.

## 13. Normas e frameworks relevantes

- CIS Kubernetes Benchmark; NSA e CISA, Kubernetes Hardening Guidance; NIST SP 800-190; NIST SP 800-61 Rev. 2 e NIST SP 800-86 (resposta e forense)
- NIST SP 800-53 Rev. 5 (AU-2, AU-6, SI-4, IR-4 e CA-7); ISO/IEC 27035; ISO/IEC 27037; ISO/IEC 27002:2022 (8.15, 8.16 e 5.24 a 5.28)
- MITRE ATT&CK for Containers; Threat Matrix for Kubernetes

## 14. Referências

- Kubernetes. Auditing; Logging Architecture (kubernetes.io/docs).
- Falco (falco.org) e Tetragon (tetragon.io); Kubescape e kube-bench (documentação).
- Documentação de Amazon GuardDuty (EKS Protection), Microsoft Defender for Containers e Google Security Command Center (versões vigentes).
- Cichonski, P. et al. NIST SP 800-61 Rev. 2. 2012.
- Pastas 13, 16, 17, 18, 19, 22 e 23 deste repositório.
