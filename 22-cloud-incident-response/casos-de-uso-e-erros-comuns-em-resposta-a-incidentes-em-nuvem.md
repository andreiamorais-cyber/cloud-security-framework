# Casos de Uso e Erros Comuns em Resposta a Incidentes em Nuvem

> **Objetivo pedagógico:** consolidar o aprendizado de resposta a incidentes em nuvem com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: a chave desativada e a sessão que continuou

| Item | Descrição |
|---|---|
| Situação | Uma equipe identificou o uso indevido de um papel assumido por uma identidade comprometida e desativou a chave de acesso original da identidade |
| Problema | O atacante já havia obtido **credenciais temporárias** de um papel de alto privilégio, que continuaram válidas por várias horas; ele criou novos recursos e copiou dados mesmo após a "contenção" |
| Causas | Contenção focada apenas na chave, sem revogar as sessões ativas do papel; falta de conhecimento do comportamento de credenciais temporárias; ausência de playbook de sessões comprometidas |
| Resposta | Revogação das sessões ativas (política de negação por horário de emissão), restrição da política de confiança e revisão completa das ações da sessão |
| Correções | Playbook de papéis e sessões; treinamento; detecção de uso de credenciais temporárias fora do contexto; sessões de curta duração |

**Lição:** em nuvem, **desativar a chave não encerra as sessões já emitidas**; contenha a identidade **e** as sessões.

## 2. Caso 2: a contenção que apagou as evidências

| Item | Descrição |
|---|---|
| Situação | Uma instância de produção mostrou comunicação com um servidor de comando e controle; para "resolver rápido", a equipe de operações encerrou e excluiu a instância e seus volumes |
| Problema | Sem instantâneos, memória ou registros preservados, não foi possível determinar o vetor de entrada, e a mesma vulnerabilidade foi explorada em outra instância na semana seguinte |
| Causas | Ausência de playbook e de acessos de resposta; foco na restauração do serviço; sem preservação de evidências; sem análise de causa raiz |
| Resposta | Novo incidente com isolamento por quarentena e instantâneos; identificação e correção da vulnerabilidade; revisão de outras cargas |
| Correções | Playbook de carga comprometida (isolar, preservar, investigar e substituir); automação de instantâneos; treinamento da equipe de operações |

**Lição:** **isolar e preservar antes de substituir**; sem evidências, o incidente tende a se repetir.

## 3. Caso 3: a comunicação que não chegou ao jurídico a tempo

| Item | Descrição |
|---|---|
| Situação | A equipe de segurança contive um incidente com exposição de um armazenamento com dados pessoais de clientes e tratou-o como um problema técnico de configuração |
| Problema | O jurídico e o encarregado só foram informados 6 dias depois, quando um cliente perguntou sobre o assunto; a avaliação de notificação foi iniciada tardiamente, e a organização teve de justificar o atraso à autoridade |
| Causas | Matriz de severidade sem gatilho para dados pessoais; ausência de integração entre o plano de resposta e a gestão de privacidade; falta de registro do momento do conhecimento |
| Resposta | Avaliação imediata de risco e de relevância, comunicações às partes e à autoridade com a justificativa do atraso e as medidas adotadas |
| Correções | Gatilho obrigatório de acionamento do jurídico e do DPO sempre que houver dados pessoais; registro do momento do conhecimento; modelos de comunicação aprovados; exercícios de mesa com foco em notificações |

**Lição:** **dados pessoais acionam o jurídico e o DPO desde o início**; os prazos legais correm a partir do conhecimento.

## 4. Caso 4: a automação que isolou a produção

| Item | Descrição |
|---|---|
| Situação | Uma regra automática de contenção isolava qualquer instância com um achado de detecção de severidade média ou alta |
| Problema | Um achado falso positivo em um servidor de banco de dados de produção levou ao isolamento automático, interrompendo os pagamentos por 35 minutos |
| Causas | Contenção automática sem exceções para recursos críticos; critérios de confiança insuficientes; sem aprovação humana para cargas críticas; ausência de modo de teste e de botão de desativação |
| Resposta | Reversão do isolamento, desativação temporária da regra e revisão |
| Correções | Contenção automática apenas para casos de alta confiança e recursos não críticos; **aprovação humana** para cargas críticas; exceção por etiqueta; modo de teste, registros e botão de desativação; exercícios de automação |

**Lição:** a automação de resposta precisa de **critérios, exceções e supervisão**; contenção automática ampla pode causar mais dano que o incidente.

## 5. Caso 5: o exercício que revelou o acesso de emergência quebrado

| Item | Descrição |
|---|---|
| Situação | Em um exercício técnico semestral, a equipe tentou assumir o papel de contenção em uma conta de produção para isolar um recurso |
| Resultado | O papel não funcionava: uma mudança recente na política de confiança havia removido a conta de segurança como principal permitido; a falha foi descoberta no exercício, e não em um incidente real |
| Ações | Correção da política; teste automatizado trimestral dos acessos de resposta; alerta quando os papéis de resposta forem alterados; atualização do checklist de preparação |
| Resultado final | Os papéis de resposta passaram a ser verificados continuamente; em um incidente real posterior, a contenção começou em 10 minutos |

**Lição:** **acessos de resposta não testados costumam falhar quando mais se precisa deles**; exercícios regulares encontram os problemas antes dos incidentes.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Não preparar acessos, registros e contatos antes do incidente | Resposta atrasada e às cegas | Preparação, papéis pré-provisionados e retenção de registros |
| Registros do plano de controle ausentes ou com retenção curta | Investigação impossível ou incompleta | Habilitar, centralizar e reter (pasta 13) |
| Desativar a chave e esquecer as sessões temporárias | Atacante continua com acesso | Revogar sessões e restringir a confiança |
| Excluir ou reconstruir antes de preservar evidências | Perda de informação e recorrência | Isolar, preservar e depois substituir |
| Conter só o recurso e não a identidade | O atacante reaparece por outro caminho | Conter a identidade e investigar o raio de impacto |
| Não caçar persistência | Retorno do atacante | Checklist de persistência em identidades, papéis, federação, automação e SaaS |
| Declarar o encerramento sem rotacionar credenciais | Acesso residual | Rotação de todos os segredos potencialmente expostos |
| Não acionar jurídico e DPO com dados pessoais | Descumprimento de prazos e riscos regulatórios | Gatilho obrigatório e registro do momento do conhecimento |
| Comunicação confusa ou especulativa | Perda de confiança e riscos legais | Fatos confirmados, um porta-voz e modelos aprovados |
| Usar apenas o canal corporativo possivelmente comprometido | Atacante acompanha a resposta | Canais alternativos |
| Automatizar a contenção sem critérios e exceções | Interrupções de serviços legítimos | Níveis de automação, aprovação e modo de teste |
| Líder de incidente fazendo a investigação técnica | Perda de visão geral e de decisões | Separar os papéis de liderança e técnico |
| Sem escriba nem linha do tempo | Perda de decisões e de aprendizado | Registro contínuo em UTC |
| Não fazer revisão pós-incidente | Repetição dos mesmos erros | Revisão sem culpabilização e ações rastreadas |
| Ações de melhoria sem responsável nem prazo | Recorrência da causa raiz | Acompanhamento até a conclusão, com métricas |
| Nunca exercitar o plano | Falhas descobertas apenas em crises | Exercícios de mesa e técnicos periódicos |
| Pagar resgate como estratégia de recuperação | Riscos legais e falta de garantia | Backups imutáveis, decisão da direção com assessoria jurídica |

## 7. Exercícios práticos

1. Redija a matriz de severidade e de escalonamento da sua organização fictícia, com gatilhos para dados pessoais e critérios de reclassificação (arquivos 1 e 7).
2. Em uma conta de laboratório, crie um papel de leitura e um de contenção com MFA e condições, teste a assunção e o registro de uso, e escreva o alerta correspondente (arquivo 2).
3. Escreva uma consulta (em CloudWatch Logs Insights, Athena, KQL ou no Cloud Logging) que liste tudo que uma identidade fez em um período e identifique origens de rede incomuns (arquivo 3).
4. Com os dados sintéticos do arquivo 3, execute as consultas em DuckDB e escreva uma linha do tempo comentada do incidente.
5. Escreva o playbook de "chave de acesso comprometida", com triagem, contenção (incluindo a revogação de sessões), erradicação, recuperação e comunicação (arquivo 4).
6. Elabore o checklist de caça a persistência para um ambiente com seu provedor e seu provedor de identidade (arquivo 4).
7. Prepare a matriz de obrigações de notificação para uma organização fictícia (LGPD, setoriais e contratuais) e a avaliação de risco de um incidente com dados pessoais (arquivo 5).
8. Em um laboratório, implante a função de contenção automática do arquivo 6 em modo de teste, execute com um evento de exemplo e verifique o resultado; depois liste as exceções e as aprovações necessárias para produção.
9. Planeje e conduza um exercício de mesa de 2 horas com o cenário do arquivo 7 e registre as lacunas e as ações de melhoria.
10. Com os dados sintéticos do arquivo 7, calcule os tempos médios e as causas raiz recorrentes, e escreva um relatório de uma página com as recomendações.

Use somente ambientes de laboratório, ativos próprios ou autorizados e dados sintéticos nos exercícios técnicos.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Quais são as fases do ciclo de vida da resposta segundo o NIST SP 800-61 Rev. 2? | Preparação; detecção e análise; contenção, erradicação e recuperação; atividade pós-incidente |
| Por que, em nuvem, conter a identidade costuma ser a ação central? | Os atacantes agem por credenciais e por APIs; desativar a identidade e revogar as sessões interrompe o acesso |
| Por que desativar a chave não basta quando há um papel comprometido? | As credenciais temporárias já emitidas continuam válidas até expirar; é preciso revogar as sessões |
| Por que preservar evidências antes de substituir um recurso? | Para investigar a causa raiz e evitar a recorrência |
| O que são os acessos de resposta pré-provisionados? | Papéis de leitura e de contenção criados e testados antes do incidente, com MFA, condições e auditoria |
| O que o líder de incidente faz e o que não faz? | Coordena, decide e prioriza; não conduz a investigação técnica |
| Que informações são necessárias para avaliar uma notificação por dados pessoais? | Categorias de dados, número de titulares, acesso efetivo, proteção dos dados, risco de dano, momento do conhecimento e mitigação |
| Quais são os níveis de automação da resposta? | Enriquecimento, notificação, contenção com aprovação, contenção automática segura e autocorreção ampla (a evitar) |
| Para que serve a revisão pós-incidente? | Identificar causas raiz e fatores contribuintes e gerar ações de melhoria rastreadas, sem culpabilização |
| Que métricas indicam eficácia da resposta? | MTTD, MTTA, MTTC, MTTR, origem da detecção, revisões realizadas, ações de melhoria no prazo, notificações no prazo e recorrência |

## 9. Casos de uso corporativos

- Treinamento das equipes de segurança, de plataforma, jurídica e de comunicação com exercícios de mesa e técnicos.
- Diagnóstico da maturidade de resposta (preparação, detecção, contenção, comunicação e melhoria) e plano de evolução.
- Base para a pasta de forense em nuvem (23) e para as de métricas e auditorias (27 e 29).

## 10. Normas e frameworks relevantes

- NIST SP 800-61 Rev. 2 e Rev. 3; NIST SP 800-84; NIST SP 800-53 Rev. 5 (IR); ISO/IEC 27035-1, -2 e -3
- ISO/IEC 27002:2022 (5.24 a 5.28); CIS Controls v8.1 (controle 17); MITRE ATT&CK for Cloud
- LGPD (art. 48) e Resolução CD/ANPD nº 15/2024; Resolução CMN 4.893/2021

## 11. Referências

- Cichonski, P. et al. NIST SP 800-61 Rev. 2. 2012.
- ISO/IEC 27035-1:2023.
- Amazon Web Services. AWS Security Incident Response Guide.
- Arquivos 1 a 7 desta pasta.
