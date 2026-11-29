# Casos de Uso e Erros Comuns em Avaliações de Segurança em Nuvem

> **Objetivo pedagógico:** consolidar o aprendizado sobre avaliações de segurança em nuvem com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: o teste de intrusão que encontrou o caminho, não só a falha

| Item | Descrição |
|---|---|
| Situação | Uma fintech contratou um teste de intrusão de caixa-cinza, com uma credencial de baixo privilégio de suporte |
| Descoberta | Uma relação de confiança sem condições entre papéis permitia que o papel de suporte assumisse um papel de leitura com acesso a um armazenamento de dados pessoais; nenhuma ferramenta de varredura havia sinalizado o encadeamento |
| Evidência | Prova mínima: listagem de nomes de objetos e leitura de um arquivo marcador |
| Correções | Condições nas políticas de confiança, remoção de permissões amplas, detecção de acesso a dados restritos e módulo padrão de papéis |
| Resultado | Achado crítico corrigido em 6 dias; reteste confirmou a correção; a detecção foi validada em um exercício roxo posterior |

**Lição:** ferramentas encontram falhas isoladas; testes dirigidos encontram **caminhos de ataque**. O cenário de comprometimento presumido mostra o raio de impacto real.

## 2. Caso 2: a equipe roxa que construiu a detecção

| Item | Descrição |
|---|---|
| Situação | Um SOC recém-criado tinha centenas de regras, mas nenhuma validada |
| Ação | Três ciclos de equipe roxa com 20 técnicas cada, derivadas do modelo de ameaças |
| Resultado | No primeiro ciclo, 11 detectadas, 4 parciais e 5 não detectadas; os motivos: registros ausentes em duas contas, regras inexistentes e limiares inadequados |
| Melhorias | Registros habilitados, 7 regras criadas ou ajustadas, *playbooks* validados |
| Resultado final | Cobertura de 85% nas técnicas priorizadas; tempo mediano de detecção de 31 para 9 minutos |

**Lição:** é melhor validar poucas detecções importantes do que acreditar em centenas de regras nunca testadas.

## 3. Caso 3: o teste sem autorização do fornecedor

| Item | Descrição |
|---|---|
| Situação | Uma equipe interna decidiu testar, "por conta própria", a integração com um SaaS de terceiros usado para gestão de pessoas |
| Problema | Os testes geraram alertas no fornecedor, que suspendeu o acesso da organização e acionou o jurídico por violação dos termos; além disso, havia dados pessoais de colaboradores envolvidos |
| Causas | Autorização inexistente do titular do serviço; escopo incluía ativos de terceiros; sem análise jurídica nem de privacidade |
| Resposta | Suspensão dos testes, comunicação formal, revisão dos termos e reintegração do acesso após negociação |
| Correções | Processo obrigatório de autorização; escopo limitado aos ativos próprios; avaliação do SaaS por questionário, relatórios SOC 2 e revisão das configurações do cliente |

**Lição:** o cliente só pode autorizar testes nos ativos que controla. Para terceiros, use **avaliação documental e de configuração**, e peça autorização formal para qualquer teste técnico.

## 4. Caso 4: o relatório de 200 páginas que ninguém leu

| Item | Descrição |
|---|---|
| Situação | Uma consultoria entregou um relatório extenso, com 190 achados listados por ferramenta, sem priorização por contexto nem causa raiz |
| Problema | As equipes não souberam por onde começar; seis meses depois, apenas 20% dos achados haviam sido tratados, e três dos críticos permaneciam abertos |
| Causas | Relatório sem resumo executivo nem agrupamento; severidades herdadas das ferramentas; sem responsáveis nem prazos; sem reteste |
| Resposta | Reapresentação em 12 causas raiz, priorização por contexto, plano de ação com donos e reteste planejado |
| Resultado | 85% dos achados tratados por 7 correções sistêmicas (módulos, políticas e pipeline) em 60 dias |

**Lição:** o valor está na **correção verificada**; relatórios devem agrupar por causa raiz, priorizar por contexto e definir responsáveis e prazos.

## 5. Caso 6: avaliações sem reteste e reincidência

| Item | Descrição |
|---|---|
| Situação | Uma empresa realizava testes anuais, e os achados eram registrados como "corrigidos" por declaração das equipes |
| Problema | No teste seguinte, 40% dos achados críticos e altos do ano anterior reapareceram: correções incompletas, desfeitas por reimplantações de modelos antigos ou aplicadas só a parte dos ativos |
| Causas | Ausência de reteste e de verificação independente; correções manuais em lugar de correções na origem; sem registro único de achados |
| Resposta | Reteste obrigatório para críticos e altos, verificações automatizadas no pipeline para os controles recorrentes e indicador de reincidência |
| Resultado | Reincidência de 40% para 6% em dois ciclos |

**Lição:** "corrigido" só vale com **evidência de verificação**; a correção na origem previne a recorrência.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Testar sem autorização formal ou fora do escopo | Violação legal e contratual; interrupção do serviço | Carta de autorização, escopo e regras de engajamento (arquivo 2) |
| Ignorar as políticas dos provedores | Bloqueio de contas e violação de termos | Verificar a política vigente antes de cada teste |
| Testar ativos de terceiros por conta própria | Incidentes jurídicos e comerciais | Autorização do titular; avaliação documental |
| Confundir varredura com teste de intrusão | Falsa sensação de cobertura | Escolher o tipo de avaliação pela pergunta (arquivo 1) |
| Teste sem cenário realista (apenas caixa-preta) | Baixo valor e baixa eficiência | Comprometimento presumido com credenciais de baixo privilégio |
| Avaliador sem experiência em nuvem | Achados superficiais e caminhos de identidade ignorados | Critérios de qualificação específicos de nuvem |
| Impacto em produção por técnicas de risco | Indisponibilidade e perda de confiança | Limites seguros, janelas, prova mínima e critérios de parada |
| Não correlacionar com a detecção do SOC | Perda do maior valor: saber o que foi detectado | Diário de atividades, IPs de origem e matriz de correlação |
| Ajustar controles apenas para o teste | Resultado irreal | Avaliar o ambiente como ele está |
| Equipe vermelha antes de ter detecções básicas | Desperdício e frustração | Primeiro equipe roxa, depois vermelha |
| Ferramentas de emulação em produção sem governança | Incidentes autoinfligidos | Laboratório, homologação, autorização e reversão |
| Relatório sem resumo executivo, sem causa raiz e sem priorização por contexto | Baixa adoção e baixa correção | Estrutura padrão (arquivo 7) |
| Severidade copiada da ferramenta | Priorização incorreta | Ajustar por exposição, dados, controles e sistemicidade |
| Sem responsáveis, prazos e reteste | Achados que nunca fecham; reincidência | Registro único, SLA e reteste obrigatório |
| Credenciais, dados pessoais e detalhes sensíveis em relatórios | Novo vazamento | Mascaramento, acesso restrito e retenção definida |
| Avaliação de terceiros baseada só em questionário | Garantia fraca | Relatórios independentes, evidências e verificação de configurações do cliente |
| Ler um SOC 2 sem verificar escopo, período e CUECs | Dependência de controles que o cliente deveria ter | Checklist de leitura (arquivo 6) |
| Não limpar contas e recursos de teste | Riscos residuais e custos | Limpeza planejada e verificada |

## 7. Exercícios práticos

1. Para três perguntas de negócio fictícias (por exemplo, "nossos dados de clientes estão protegidos de um atacante externo?", "nosso SOC detecta abuso de credenciais?" e "o novo SaaS é seguro?"), escolha o tipo de avaliação adequado e justifique (arquivo 1).
2. Redija uma carta de autorização e as regras de engajamento para um teste de intrusão fictício de caixa-cinza em duas contas de nuvem (arquivo 2).
3. Verifique, na documentação oficial, a política de testes de segurança de um provedor de nuvem e liste o que é permitido, o que é proibido e o que exige aprovação.
4. Com os dados sintéticos do arquivo 3, execute a consulta em DuckDB e escreva um parágrafo executivo com o resultado e as causas prováveis.
5. Em um laboratório próprio, execute uma ferramenta de avaliação de configuração com permissões de leitura e classifique cinco achados considerando o contexto (arquivo 3, item 9).
6. Conduza uma revisão de arquitetura simulada de um sistema fictício, usando o DFD e o modelo de ameaças da pasta 14, e liste as lacunas e as perguntas.
7. Planeje um exercício de equipe roxa com 10 técnicas do ATT&CK para nuvem: detecção esperada, fonte de registros e critérios de sucesso (arquivo 5).
8. Avalie um fornecedor SaaS fictício: classifique a criticidade, revise um resumo de SOC 2 (escopo, período, exceções e CUECs) e proponha cláusulas contratuais (arquivo 6).
9. Escreva uma ficha de achado completa e um resumo executivo para um achado fictício de confiança excessiva entre papéis (arquivo 7).
10. Planeje o programa anual de avaliações de uma organização fictícia por trimestre, com tipos, escopos, responsáveis e indicadores.

Use somente ambientes de laboratório, ativos próprios ou autorizados e dados sintéticos nos exercícios técnicos.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Qual a diferença entre varredura de vulnerabilidades e teste de intrusão? | A varredura lista vulnerabilidades por detecção automática; o teste de intrusão explora e encadeia falhas, com análise humana, para demonstrar impacto |
| Qual a diferença entre equipe vermelha e equipe roxa? | A vermelha é independente e furtiva, testando detecção e resposta; a roxa é colaborativa, para construir e validar detecções |
| Por que o cenário de comprometimento presumido é valioso? | Parte do princípio de que o primeiro acesso ocorrerá e testa o raio de impacto, a segmentação e a detecção |
| O que deve existir antes de qualquer teste? | Escopo, regras de engajamento, autorização formal e verificação das políticas dos provedores |
| Quem pode autorizar testes em um SaaS de terceiros? | O titular do serviço; o cliente só autoriza o que controla |
| O que é a prova mínima de acesso? | Demonstrar o acesso com o menor dado possível, sem copiar volumes de dados sensíveis |
| O que fazer ao descobrir sinais de comprometimento real durante um teste? | Parar a atividade correlata e escalar à resposta a incidentes |
| Por que preferir um SOC 2 Tipo II ao Tipo I? | O Tipo II avalia a operação dos controles ao longo de um período; o Tipo I avalia só o desenho em uma data |
| O que são os CUECs? | Controles complementares que a entidade usuária deve implementar para que os controles do fornecedor sejam eficazes |
| O que torna um relatório útil? | Resumo executivo, achados reproduzíveis, causa raiz, priorização por contexto, responsáveis, prazos e reteste |
| Quando um achado pode ser considerado fechado? | Quando a correção é verificada por reteste ou evidência, e não apenas declarada |
| O que são TIBER-EU e TLPT? | Estruturas de testes de equipe vermelha baseados em inteligência de ameaças para entidades financeiras (TIBER-EU, do Banco Central Europeu; TLPT, previsto no DORA) |

## 9. Casos de uso corporativos

- Treinamento de equipes de segurança, de plataforma e de GRC sobre planejamento, execução e acompanhamento de avaliações.
- Diagnóstico do programa de avaliações (cobertura, qualidade e correção) e plano de evolução.
- Base para as pastas de postura, de cargas de trabalho, de métricas e de auditorias (17, 18, 27 e 29).

## 10. Normas e frameworks relevantes

- NIST SP 800-115; NIST SP 800-53A Rev. 5; NIST SP 800-53 Rev. 5 (CA-2, CA-5 e CA-8)
- ISO/IEC 27007:2020; ISO/IEC 27008:2019; ISO 19011:2018; ISO/IEC 27001:2022 (cláusulas 9 e 10)
- PTES; OWASP Web Security Testing Guide; MITRE ATT&CK for Cloud; TIBER-EU; CBEST; Regulamento (UE) 2022/2554 (DORA)
- PCI DSS v4.0.1 (11.3 e 11.4); Resolução CMN 4.893/2021; Resolução BCB 85/2021

## 11. Referências

- Scarfone, K. et al. NIST SP 800-115. 2008.
- Joint Task Force. NIST SP 800-53A Rev. 5. 2022.
- PTES (pentest-standard.org); OWASP Web Security Testing Guide.
- MITRE. ATT&CK for Cloud.
- Arquivos 1 a 7 desta pasta.
