# Casos de Uso e Erros Comuns em Segurança de Kubernetes

> **Objetivo pedagógico:** consolidar o aprendizado de segurança de Kubernetes com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: o painel exposto e a mineração

| Item | Descrição |
|---|---|
| Situação | Uma equipe instalou um painel web de administração em um cluster de desenvolvimento e o expôs por um serviço de balanceador público, sem autenticação, para "facilitar o acesso" |
| Incidente | Um atacante encontrou o painel, implantou pods de mineração de criptomoedas e consumiu os recursos do cluster; a conta de nuvem acumulou custos inesperados |
| Causas | Exposição pública de interface administrativa; ausência de autenticação; sem política que impedisse serviços públicos sem aprovação; sem alertas de custo e de uso de CPU |
| Resposta | Isolamento do cluster, remoção dos pods e do painel, revisão de credenciais e de acessos, e análise de movimentação lateral |
| Correções | Interfaces administrativas apenas privadas; política de admissão contra balanceadores públicos; alertas de custo; detecção de mineração |

**Lição:** interfaces administrativas expostas são um dos incidentes mais antigos e comuns em Kubernetes; **nunca as exponha sem autenticação forte e acesso restrito**.

## 2. Caso 2: do pod comprometido ao administrador do cluster

| Item | Descrição |
|---|---|
| Situação | Uma aplicação web em um pod tinha uma vulnerabilidade de execução remota de código |
| Incidente | O atacante leu o token da conta de serviço montado no pod; a conta tinha permissões de criação de pods e de leitura de Secrets em todo o cluster (herdadas de uma ClusterRole ampla); criou um pod privilegiado com montagem do sistema de arquivos do host e obteve controle do nó e de outros Secrets |
| Causas | Token montado sem necessidade; conta de serviço compartilhada e com permissões amplas; ausência de Pod Security e de admissão; rede plana |
| Resposta | Contenção do nó, revogação de credenciais, rotação de Secrets e reconstrução do cluster afetado |
| Correções | Uma conta de serviço por carga, sem token quando desnecessário; RBAC mínimo; `restricted` em `enforce`; políticas de rede; detecção de criação de pods privilegiados |

**Lição:** a combinação de **token montado, RBAC amplo e ausência de admissão** transforma um comprometimento de aplicação em comprometimento do cluster; cada camada interrompe o caminho.

## 3. Caso 3: a política de admissão que bloqueou a produção

| Item | Descrição |
|---|---|
| Situação | A equipe de segurança implantou, em todos os clusters, uma política de admissão em modo de imposição, exigindo imagens assinadas |
| Problema | Complementos do sistema (controladores e agentes de monitoramento) usavam imagens de outros registros e não puderam ser reagendados após uma atualização de nós; falhas generalizadas por duas horas |
| Causas | Introdução direta em `enforce`; sem exceções para espaços de nomes do sistema; webhook sem alta disponibilidade; sem testes em homologação |
| Resposta | Reversão para modo de auditoria, mapeamento de exceções justificadas e reintrodução gradual |
| Correções | Introdução em etapas (aviso, auditoria e imposição); exceções documentadas para o sistema; webhooks com alta disponibilidade e política de falha definida; testes automáticos |

**Lição:** políticas de admissão exigem **introdução gradual, exceções para o sistema e alta disponibilidade**; um controle de segurança não pode se tornar a causa de uma interrupção.

## 4. Caso 4: segredos em texto claro no repositório de GitOps

| Item | Descrição |
|---|---|
| Situação | Uma equipe versionou manifestos com Secrets (em base64) em um repositório de GitOps de acesso amplo |
| Problema | Um colaborador com acesso ao repositório (e depois credenciais vazadas de um contratado) leu as credenciais de bancos de dados de produção |
| Causas | Confusão entre base64 e criptografia; ausência de varredura de segredos; repositório com permissões amplas; segredos sem rotação |
| Resposta | Rotação imediata de todas as credenciais, revisão dos acessos aos bancos e limpeza do histórico |
| Correções | Cofre externo com identidade da carga; segredos selados ou sincronizados por operador; varredura de segredos no pipeline; permissões mínimas no repositório; rotação automática |

**Lição:** **base64 não é criptografia**; segredos nunca devem estar em texto claro em repositórios.

## 5. Caso 5: a rede segmentada que conteve um pod comprometido

| Item | Descrição |
|---|---|
| Situação | Em um cluster de pagamentos com negação por padrão de rede, um pod de relatórios foi comprometido por uma biblioteca vulnerável |
| Resultado | O atacante conseguiu executar código, mas **não conseguiu** alcançar o banco de pagamentos, outros serviços nem o serviço de metadados, pois as políticas só permitiam a comunicação com o serviço de relatórios do próprio espaço de nomes e com o DNS; a detecção em execução alertou em 30 segundos; o pod foi colocado em quarentena e substituído |
| Aprendizado | A segmentação, o RBAC mínimo e a ausência de token montado limitaram o impacto ao próprio pod |

**Lição:** a **defesa em camadas** não impede toda exploração, mas **limita o raio de impacto** e permite detecção e resposta rápidas.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Servidor de API exposto à internet sem restrição | Alvo de ataques e de varreduras | Endpoint privado ou restrito por origens |
| Acesso anônimo habilitado | Acesso não autenticado a recursos | Desabilitar |
| Certificados e kubeconfigs compartilhados para usuários | Sem rastreabilidade e sem revogação | OIDC com MFA e grupos |
| `cluster-admin` amplo e permanente | Controle total em caso de comprometimento | Acesso temporário e RBAC mínimo |
| Roles com `*` e permissões de Secrets amplas | Escalonamento e vazamento | Permissões específicas e cofres externos |
| Conta de serviço `default` e token montado em todos os pods | Roubo de credenciais em pods comprometidos | Uma conta por carga; `automountServiceAccountToken: false` |
| Sem Pod Security nem admissão | Pods privilegiados e `hostPath` | `restricted` e políticas de admissão |
| Rede plana (sem NetworkPolicy ou com CNI sem suporte) | Movimentação lateral livre | Negação por padrão e teste das políticas |
| Serviço de metadados acessível aos pods | Roubo de credenciais de nós e de cargas | Bloqueio por política de rede e proteção do serviço |
| Painéis e interfaces administrativas expostos | Controle do cluster | Acesso privado e autenticação forte |
| Secrets em base64 sem criptografia no etcd, ou em repositórios | Vazamento de credenciais | KMS, cofre externo e varredura de segredos |
| Registros de auditoria desabilitados | Atividade maliciosa invisível | Habilitar, enviar ao SIEM e detectar |
| Níveis de auditoria que registram o corpo de Secrets | Segredos nos registros | `Metadata` para Secrets e ConfigMaps |
| Clusters e complementos fora do suporte | Vulnerabilidades sem correção | Calendário de atualização |
| Admissão introduzida direto em imposição, sem exceções nem alta disponibilidade | Interrupção de serviços | Etapas, exceções do sistema e testes |
| Imagens e *charts* de terceiros sem verificação | Cadeia de suprimentos comprometida | Registros aprovados, assinatura e revisão |
| Excluir o pod comprometido antes de coletar evidências | Perda de informação e recorrência | Quarentena, preservação e depois substituição |

## 7. Exercícios práticos

1. Em um cluster de laboratório (por exemplo, com kind ou minikube), crie um espaço de nomes com `pod-security.kubernetes.io/enforce: restricted` e tente implantar um pod privilegiado; registre a mensagem de rejeição (arquivo 4).
2. Escreva um Deployment que atenda ao perfil `restricted` (usuário sem privilégios, sem elevação, capacidades removidas, seccomp, raiz somente leitura e limites) e valide-o no espaço de nomes do exercício anterior.
3. Crie uma Role e um RoleBinding de privilégio mínimo para uma conta de serviço; use `kubectl auth can-i --list` para confirmar o que ela pode e o que não pode fazer (arquivo 2).
4. Execute os comandos de auditoria de RBAC do arquivo 2 no cluster de laboratório e liste os subjects com `cluster-admin` e os pods com a conta `default`.
5. Aplique a política de negação por padrão do arquivo 5 em um espaço de nomes de laboratório com um CNI que suporte políticas (por exemplo, Calico ou Cilium), adicione as permissões de DNS e de ingresso e teste com pods temporários.
6. Escreva uma ValidatingAdmissionPolicy que exija um registro aprovado e proíba `latest`; use `Warn` e `Audit` e depois `Deny`, e compare os comportamentos (arquivo 4).
7. Configure, no laboratório, um segredo sincronizado por um cofre (por exemplo, com o External Secrets Operator e um provedor de teste) e verifique que nenhum valor aparece nos manifestos do repositório (arquivo 6).
8. Com os dados sintéticos do arquivo 7, execute a consulta em DuckDB e escreva as ações para cada detecção disparada.
9. Elabore o *playbook* de pod comprometido para o seu ambiente, com a política de quarentena e os comandos de coleta e de contenção (arquivo 7).
10. Planeje um exercício de mesa para o cenário "pod comprometido com token montado e RBAC amplo": linha do tempo, decisões, comunicação e lições (pasta 22).

Use somente ambientes de laboratório, ativos próprios ou autorizados e dados sintéticos nos exercícios técnicos.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Qual é o componente mais crítico do plano de controle e por quê? | O servidor de API: toda a administração passa por ele, e quem o controla controla o cluster |
| O que é o modelo 4C? | Camadas de segurança: nuvem, cluster, contêiner e código |
| Em um cluster gerenciado, o que o provedor protege e o que continua com o cliente? | O provedor protege o plano de controle e o etcd; o cliente protege identidade, RBAC, cargas, rede, dados, versões e configuração |
| Por que evitar a conta de serviço `default` e a montagem do token? | Tokens montados podem ser roubados em pods comprometidos e dar acesso à API; deve-se usar uma conta por carga e montar o token só se necessário |
| Quais são os perfis do Pod Security Standards? | `privileged`, `baseline` e `restricted` |
| Qual a diferença entre os modos `enforce`, `audit` e `warn`? | `enforce` rejeita; `audit` registra; `warn` avisa o usuário |
| Por que as políticas de rede podem não ter efeito? | Porque o plugin de rede (CNI) precisa suportá-las |
| Por que base64 não protege Secrets? | É apenas codificação; a proteção exige criptografia em repouso, RBAC e cofres externos |
| Por que não registrar o corpo de Secrets na auditoria? | Os valores dos segredos apareceriam nos registros |
| Como isolar um pod comprometido sem excluí-lo? | Alterar rótulos (retirando-o do Service e do controlador) e aplicar uma política de rede de quarentena, preservando-o para análise |
| Que indicadores mostram eficácia? | Servidor de API restrito, `cluster-admin` permanente, `restricted` em `enforce`, negação por padrão, Secrets protegidos, imagens assinadas, auditoria e detecção, versões e tempo de contenção |

## 9. Casos de uso corporativos

- Treinamento de equipes de plataforma, de desenvolvimento e de segurança sobre Kubernetes seguro.
- Diagnóstico de segurança de clusters com benchmarks e plano de evolução.
- Base para as pastas de DevSecOps, de resposta a incidentes e de forense (21 a 23).

## 10. Normas e frameworks relevantes

- CIS Kubernetes Benchmark; NSA e CISA, Kubernetes Hardening Guidance; NIST SP 800-190; NIST SP 800-204 (série)
- MITRE ATT&CK for Containers; Threat Matrix for Kubernetes; OWASP Kubernetes Security Cheat Sheet
- ISO/IEC 27002:2022 (8.2, 8.9, 8.15, 8.20 a 8.22, 8.27); NIST SP 800-53 Rev. 5 (AC, CM, SC e AU)

## 11. Referências

- Kubernetes. Security Checklist; Pod Security Standards (kubernetes.io/docs).
- NSA e CISA. Kubernetes Hardening Guidance.
- OWASP. Kubernetes Security Cheat Sheet.
- Arquivos 1 a 7 desta pasta.
