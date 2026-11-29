# Casos de Uso e Erros Comuns em Proteção de Cargas de Trabalho

> **Objetivo pedagógico:** consolidar o aprendizado de proteção de cargas de trabalho em nuvem com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: credenciais roubadas pelo serviço de metadados

| Item | Descrição |
|---|---|
| Situação | Uma aplicação web em uma instância tinha uma falha que permitia fazer requisições internas a partir do servidor |
| Incidente | Um atacante usou a falha para consultar o serviço de metadados, obteve as credenciais temporárias do papel da instância e as usou de fora para listar e copiar dados de um armazenamento |
| Causas | Serviço de metadados sem sessão obrigatória; papel da instância com acesso amplo; ausência de detecção de uso das credenciais fora da instância; aplicação sem validação de destinos de requisições |
| Resposta | Isolamento da instância, revogação das sessões do papel, rotação de credenciais e análise dos acessos |
| Correções | Sessão obrigatória nos metadados (IMDSv2) em todas as instâncias; papéis mínimos por função; detecção de uso de credenciais de instância por origens externas; validação de destinos na aplicação |

**Lição:** a combinação de **falha de aplicação, metadados desprotegidos e identidade ampla** é um caminho clássico; cada camada reduz o impacto.

## 2. Caso 2: o agente que ninguém monitorava

| Item | Descrição |
|---|---|
| Situação | Uma empresa instalou agentes de detecção em servidores e considerou a cobertura "concluída" |
| Problema | Seis meses depois, uma investigação mostrou que 23% dos servidores críticos estavam sem agente ativo: imagens antigas sem agente, falhas de atualização e um servidor em que o atacante havia parado o agente |
| Causas | Instalação manual; ausência de conciliação entre o inventário e os agentes; sem alerta de parada de agente |
| Resposta | Implantação automática por política, conciliação diária e alerta de *heartbeat* vencido |
| Resultado | Cobertura de 100% das cargas críticas, e parada de agentes passou a gerar alerta imediato |

**Lição:** a proteção só existe onde está **ativa e monitorada**; meça a cobertura e a saúde dos agentes.

## 3. Caso 3: função sem servidor com permissões amplas

| Item | Descrição |
|---|---|
| Situação | Uma função de processamento de arquivos compartilhava um papel com outras dez funções e tinha acesso de leitura e escrita a todo o armazenamento |
| Incidente | Um arquivo malicioso explorou uma falha de validação em uma biblioteca de processamento; o atacante usou o papel para ler dados de outras aplicações |
| Causas | Papel compartilhado e amplo; dependência desatualizada; ausência de validação do conteúdo; sem varredura de arquivos enviados |
| Resposta | Desabilitação do gatilho, revogação das permissões, rotação de segredos e análise dos acessos |
| Correções | Um papel por função com acesso apenas a prefixos; dependências fixadas e atualizadas; varredura de malware e validação de tipo antes do processamento; detecção de acesso a dados fora do padrão |

**Lição:** em cargas sem servidor, a **identidade da função** e a **validação de entradas** são os controles principais.

## 4. Caso 4: contenção que destruiu as evidências

| Item | Descrição |
|---|---|
| Situação | Uma máquina virtual de produção apresentou sinais de mineração de criptomoedas |
| Problema | A equipe de operações reiniciou e depois excluiu a instância para "resolver rápido"; sem instantâneos nem registros preservados, não foi possível determinar como o atacante entrou, e a mesma vulnerabilidade foi explorada novamente duas semanas depois |
| Causas | Ausência de playbook de contenção; foco na restauração do serviço; sem preservação de evidências; causa raiz não investigada |
| Resposta | Novo incidente, com isolamento por quarentena, instantâneos e investigação; correção da vulnerabilidade de entrada |
| Correções | Playbooks por tipo de carga (isolar, preservar, investigar e substituir); exercícios; integração com a forense |

**Lição:** **conter sem destruir evidências**; substituir a carga sem entender a causa leva à recorrência.

## 5. Caso 5: a execução restritiva que reduziu o impacto

| Item | Descrição |
|---|---|
| Situação | Contêineres de uma plataforma de pagamentos executavam com usuário sem privilégios, sistema de arquivos somente leitura, sem capacidades e sem shell |
| Incidente | Uma vulnerabilidade de execução de código em uma biblioteca foi explorada em um dos contêineres |
| Resultado | O atacante conseguiu executar código, mas não conseguiu gravar ferramentas, instalar mineradores nem obter privilégios; a detecção em tempo de execução alertou sobre a execução inesperada em 25 segundos, e o pod foi isolado e substituído |
| Aprendizado | A defesa em camadas não impediu a exploração, mas limitou o impacto e permitiu a detecção rápida |

**Lição:** controles de execução restritiva e detecção em tempo de execução **reduzem o raio de impacto** mesmo quando a prevenção falha.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Proteger apenas a construção e ignorar a execução | Ameaças desconhecidas passam despercebidas | Detecção em tempo de execução (arquivo 3) |
| Instalar agentes manualmente e não medir a cobertura | Lacunas silenciosas | Implantação por política, conciliação e alerta de saúde |
| Imagens diferentes e sem padrão | Configurações inconsistentes e vulneráveis | Catálogo de imagens endurecidas e assinadas (arquivo 2) |
| SSH e RDP abertos à internet | Alvo de força bruta e de exploração | Sessões gerenciadas, MFA e aprovação |
| Serviço de metadados sem sessão obrigatória | Roubo de credenciais por falhas de aplicação | IMDSv2, limite de saltos e políticas de rede |
| Papéis compartilhados e amplos | Impacto ampliado de qualquer comprometimento | Uma identidade por carga, com privilégio mínimo |
| Chaves de longa duração e segredos em código ou em variáveis | Vazamento e uso indevido | Federação, credenciais temporárias e cofre de segredos |
| Rede interna plana | Movimentação lateral livre | Microssegmentação e controle de saída |
| Contêineres privilegiados ou com sistema de arquivos gravável | Escape e persistência | Execução restritiva e políticas de admissão |
| Funções sem validação de eventos nem limites | Injeção, abuso e custos inesperados | Validação de esquema, concorrência reservada e alertas de custo |
| Regras de detecção sem calibração | Ruído e abandono | Perfis por carga, exceções documentadas e medição |
| Resposta automática sem critérios | Interrupção de serviços legítimos | Ações seguras e reversíveis; aprovação para cargas críticas |
| Reiniciar ou excluir a carga comprometida sem preservar evidências | Perda de informação e recorrência | Playbook: isolar, preservar, investigar e substituir |
| Tratar cargas sem servidor e gerenciadas como "do provedor" | Falhas de identidade, de entrada e de configuração | Responsabilidade do cliente sobre código, identidade e rede (arquivo 4) |
| Validar detecções com amostras reais de malware | Risco de infecção | Arquivos de teste inofensivos e laboratório isolado |
| Não revisar listas de permissão e regras | Obsolescência e falhas | Revisão trimestral e automação com o ciclo de implantação |

## 7. Exercícios práticos

1. Para uma plataforma fictícia com VMs, contêineres, funções e um banco gerenciado, monte a matriz de proteção por tipo de carga e por criticidade (arquivos 1 e 7).
2. Em um laboratório, construa uma imagem endurecida com um benchmark (por exemplo, CIS nível 1), execute Lynis ou OpenSCAP e compare os resultados antes e depois (arquivo 2).
3. Escreva uma regra do Falco para detectar a gravação de um arquivo executável em `/tmp` em um contêiner; teste em laboratório e ajuste as exceções (arquivo 3).
4. Execute, em laboratório, um contêiner em modo restritivo (`--read-only`, `--cap-drop=ALL` e `--user`) e tente operações proibidas (gravação em disco e instalação de pacotes); registre o que foi bloqueado (arquivo 5).
5. Escreva uma política de privilégio mínimo para uma função que lê de um prefixo e grava em outro, e uma política de invocação que restrinja os chamadores (arquivo 4).
6. Implemente, em um cluster de laboratório, a política de rede que nega o acesso ao serviço de metadados e valide com um pod de teste (arquivo 6).
7. Valide, em laboratório, a detecção de malware com o arquivo de teste EICAR e meça o tempo até o alerta (arquivo 5).
8. Com os dados sintéticos do arquivo 7, execute a consulta de cobertura e escreva as ações para as cargas fora do padrão.
9. Elabore o playbook de contenção de um contêiner comprometido, incluindo a decisão, o isolamento, a preservação e a substituição (arquivo 7).
10. Planeje um exercício de mesa de "carga com credenciais roubadas pelo serviço de metadados": linha do tempo, decisões, comunicação e lições (pasta 22).

Use somente ambientes de laboratório, ativos próprios ou autorizados e dados sintéticos nos exercícios técnicos.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Quais são as três fases de proteção de uma carga? | Construção, implantação e execução (seguidas de resposta e aprendizado) |
| Por que a detecção em tempo de execução é necessária? | A prevenção não cobre vulnerabilidades desconhecidas, credenciais legítimas roubadas nem abusos de funcionalidades |
| O que é eBPF e por que é usado? | Tecnologia que permite observar chamadas de sistema, processos e rede no kernel com baixo custo, sem alterar as imagens |
| Por que exigir sessão no serviço de metadados? | Para dificultar o roubo de credenciais da instância por falhas de aplicação (SSRF) |
| Qual a diferença entre uma VM e uma função sem servidor quanto à responsabilidade? | Na VM, o cliente gere o sistema operacional; na função, o provedor gere o ambiente, mas o cliente gere código, dependências, identidade, configuração e rede |
| O que é execução restritiva de contêineres? | Executar com usuário sem privilégios, sistema de arquivos somente leitura, capacidades removidas e sem elevação |
| O que é controle de aplicações (lista de permissão)? | Apenas aplicações explicitamente autorizadas podem executar |
| Por que preservar evidências antes de substituir uma carga comprometida? | Para investigar a causa raiz e evitar recorrência |
| Para que serve a revogação de sessões de um papel? | Invalidar credenciais temporárias já emitidas e potencialmente usadas pelo atacante |
| Que indicadores mostram uma proteção eficaz? | Cobertura de detecção, saúde dos agentes, imagens aprovadas, metadados protegidos, ausência de credenciais estáticas, MTTD, tempo de contenção e reincidência |

## 9. Casos de uso corporativos

- Treinamento de equipes de plataforma, de segurança e de produto sobre proteção de cargas por tipo.
- Diagnóstico do programa de proteção (cobertura, prevenção, detecção e resposta) e plano de evolução.
- Base para as pastas de contêineres, de Kubernetes, de DevSecOps, de resposta a incidentes e de forense (19 a 23).

## 10. Normas e frameworks relevantes

- NIST SP 800-190; NIST SP 800-123; NIST SP 800-61 Rev. 2; NIST SP 800-53 Rev. 5 (SI-3, SI-4, SI-7, CM-7 e IR-4)
- ISO/IEC 27002:2022 (8.7, 8.9, 8.15, 8.16 e 8.19); CIS Controls v8.1 (controles 4, 10 e 13); CIS Benchmarks
- MITRE ATT&CK for Cloud e para contêineres; CSA CCM v4 (IVS, TVM e SEF)

## 11. Referências

- Souppaya, M. et al. NIST SP 800-190. 2017.
- Scarfone, K. et al. NIST SP 800-123. 2008.
- Falco, Tetragon, OpenSCAP e Lynis (documentação).
- Arquivos 1 a 7 desta pasta.
