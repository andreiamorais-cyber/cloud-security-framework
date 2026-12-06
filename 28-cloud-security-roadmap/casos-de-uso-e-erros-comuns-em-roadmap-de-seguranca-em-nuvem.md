# Casos de Uso e Erros Comuns em Roadmap de Segurança em Nuvem

> **Objetivo pedagógico:** consolidar o aprendizado sobre roadmap de segurança em nuvem com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: o roadmap de ferramentas

| Item | Descrição |
|---|---|
| Situação | O roadmap listava a compra de uma plataforma de postura, de um SIEM novo e de uma ferramenta de gestão de segredos, sem diagnóstico prévio |
| Problema | Após 12 meses, as ferramentas estavam implantadas, mas 40% das contas não estavam conectadas, não havia donos para os achados e as exposições antigas permaneciam |
| Correções | Roadmap reorientado por **resultados e riscos**: inventário completo, donos por recurso, SLAs e processo de tratamento antes de novas ferramentas |

**Lição:** ferramentas não são um roadmap; defina resultados, donos e processos antes de comprar tecnologia.

## 2. Caso 3: ... ordem correta dos casos

Os casos a seguir seguem a ordem 2 a 5, com títulos numerados de forma sequencial.

## 2. Caso 2: a fundação adiada

| Item | Descrição |
|---|---|
| Situação | Para mostrar resultados rápidos, a equipe adiou a estrutura de contas, o inventário e os registros, e implantou automações de remediação |
| Problema | As remediações automáticas falharam por falta de inventário e de donos, causaram interrupções em duas aplicações e foram desligadas; a confiança das equipes caiu |
| Correções | Reordenação das ondas: **fundação antes da automação**, com critérios de saída e remediação automática apenas para casos de baixo risco, com salvaguardas |

**Lição:** dependências importam: inventário, identidade e registros sustentam as demais iniciativas.

## 3. Caso 3: a capacidade que não existia

| Item | Descrição |
|---|---|
| Situação | O roadmap previa 22 iniciativas simultâneas para uma equipe de plataforma de 6 pessoas |
| Problema | Atrasos em cascata, rotatividade e entregas incompletas; o comitê só percebeu após dois trimestres |
| Correções | Limite de trabalho em andamento por equipe, priorização por risco, parceiros para a migração de credenciais e planejamento de capacidade como parte do roadmap |

**Lição:** o roadmap precisa ser compatível com a **capacidade real** de execução.

## 4. Caso 4: o controle preventivo que parou a empresa

| Item | Descrição |
|---|---|
| Situação | Uma política que exigia chaves do cliente em todos os serviços foi imposta na organização sem modo de teste |
| Problema | Dezenas de pipelines falharam por horas; as equipes contornaram a política criando contas fora do processo |
| Correções | Reintrodução em modo de teste, módulos que criam as chaves automaticamente, comunicação, exceções por tags com prazo e critérios de saída para impor a política |

**Lição:** controles preventivos exigem **gestão de mudança** e caminho pavimentado.

## 5. Caso 5: o roadmap que sobreviveu a um incidente

| Item | Descrição |
|---|---|
| Situação | Um incidente por credenciais expostas ocorreu na onda 2 |
| Resposta do programa | Replanejamento extraordinário: antecipação da eliminação de chaves privilegiadas, suspensão de iniciativas de baixa prioridade, relatório ao comitê com lições e riscos aceitos |
| Resultado | Chaves privilegiadas eliminadas em 8 semanas; o incidente foi usado para reforçar o business case e obter apoio executivo; as métricas mostraram a redução do risco |

**Lição:** um roadmap vivo, com **gatilhos de replanejamento**, transforma incidentes em aprendizado e em prioridade.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Roadmap sem diagnóstico | Prioridades baseadas em opinião | Diagnóstico de maturidade com evidências |
| Roadmap de ferramentas, e não de resultados | Tecnologia subutilizada | Iniciativas com resultado verificável e dono |
| Ignorar dependências | Atrasos e retrabalho | Catálogo com dependências e verificação do cronograma |
| Ignorar a capacidade das equipes | Atrasos em cascata e rotatividade | Limite de trabalho em andamento e planejamento de pessoas |
| Controles preventivos sem modo de teste e sem comunicação | Interrupções e contornos | Introdução gradual, módulos e exceções com prazo |
| Priorizar só o que é visível ou fácil | Riscos críticos permanecem | Priorização por risco, obrigações e habilitadores |
| Business case com precisão ilusória | Perda de credibilidade | Faixas, premissas explícitas e benefícios não financeiros |
| Sem patrocínio executivo e sem governança | Falta de decisão e de recursos | Comitê diretor, RACI e cadência |
| Sem critérios de saída e de parada | Iniciativas sem fim e sem aprendizado | Critérios por onda e pontos de decisão |
| Não medir benefícios | Impossibilidade de provar valor | OKRs ligados à pasta 27 e revisões pós-implementação |
| Riscos aceitos sem registro | Exposição não gerida | Registro com dono, prazo e aprovação do comitê |
| Roadmap estático | Desalinhamento com o negócio e a regulação | Revisão trimestral e gatilhos de replanejamento |
| Dependência de poucas pessoas ou de um fornecedor | Risco operacional | Capacitação cruzada, documentação e estratégia de saída |
| Não incluir as equipes de produto | Baixa adoção | Campeões, caminho pavimentado e comunicação |

## 7. Exercícios práticos

1. Com os dados sintéticos do arquivo 2, execute as consultas em DuckDB e identifique os três domínios de maior lacuna; justifique o perfil-alvo de cada um.
2. Transforme três lacunas em iniciativas, preenchendo a carta de iniciativa do arquivo 7 (resultado, escopo, dependências, indicadores e riscos).
3. Aplique o modelo de pontuação do arquivo 3 a sete iniciativas fictícias, execute a consulta de custo acumulado com um orçamento de referência e discuta o que fazer com os itens fora do orçamento.
4. Elabore um business case de uma página para uma iniciativa, com três opções, custos, benefícios em faixas, premissas e uma estimativa de ROSI, explicando suas limitações.
5. Monte o diagrama de ondas (arquivo 4) para uma organização fictícia com duas nuvens, definindo critérios de saída mensuráveis para cada onda.
6. Com os arquivos de dependências do arquivo 6, execute a consulta de conflitos e proponha uma correção de cronograma.
7. Escreva três riscos do programa com gatilhos, respostas e contingências (arquivo 6), incluindo um risco de fornecedor.
8. Desenhe o modelo operacional e o RACI (arquivo 5) de uma organização fictícia, e explique por que escolheu o modelo centralizado, federado ou híbrido.
9. Redija cinco OKRs do programa ligados a indicadores da pasta 27 e defina como cada benefício será medido e revisado.
10. Simule um replanejamento após um incidente fictício: que iniciativas seriam antecipadas, adiadas ou interrompidas, e que riscos aceitos seriam registrados?

Use somente dados sintéticos ou autorizados nos exercícios.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Qual a diferença entre estratégia, roadmap e plano? | A estratégia define o destino; o roadmap define iniciativas, ordem e dependências; o plano detalha tarefas, prazos e recursos |
| Por que começar com um diagnóstico de maturidade? | Para basear as prioridades em evidências, e não em opiniões, e definir o perfil atual e o alvo |
| O que são ganhos rápidos e qual o cuidado? | Ações de alto retorno de risco e baixo esforço; não substituem a fundação |
| Por que declarar dependências entre iniciativas? | Para evitar atrasos e retrabalho, como automações sem inventário ou políticas sem registros |
| O que é o modo de teste e por que usá-lo? | Registrar violações sem impor o controle, para medir o impacto e preparar as equipes |
| Como justificar um investimento em segurança? | Business case com opções, custos e benefícios em faixas, premissas e, quando aplicável, obrigações legais |
| Qual o papel do comitê diretor? | Aprovar prioridades, orçamento e riscos aceitos, e remover obstáculos |
| O que são critérios de saída de uma onda? | Condições mensuráveis que devem ser atingidas para avançar para a próxima onda |
| Por que planejar a realização de benefícios? | Para comprovar valor, ajustar o rumo e alimentar o próximo ciclo |
| Quando replanejar o roadmap? | Após incidentes relevantes, mudanças regulatórias ou de estratégia, desvios importantes e novas tecnologias |

## 9. Casos de uso corporativos

- Treinamento de líderes de segurança, de plataforma e de risco sobre planejamento de programas de segurança em nuvem.
- Revisão crítica de um roadmap existente, identificando dependências, capacidade e benefícios.
- Base para as auditorias (pasta 29) e para os estudos de caso finais (pasta 30).

## 10. Normas e frameworks relevantes

- NIST CSF 2.0; CIS Controls v8; CSA CCM v4; ISO/IEC 27001:2022; ISO 31000:2018
- COBIT 2019; frameworks de adoção de nuvem dos provedores
- LGPD; Resolução CMN 4.893/2021; Resolução BCB 85/2021

## 11. Referências

- NIST. Cybersecurity Framework 2.0.
- ISO. ISO/IEC 27001:2022; ISO 31000:2018.
- Arquivos 1 a 7 desta pasta.
