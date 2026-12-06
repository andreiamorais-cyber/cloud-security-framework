# Casos de Uso e Erros Comuns em Métricas de Segurança em Nuvem

> **Objetivo pedagógico:** consolidar o aprendizado sobre métricas de segurança em nuvem com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: 98% de conformidade sobre 60% do ambiente

| Item | Descrição |
|---|---|
| Situação | O painel mensal informava 98% de conformidade com o benchmark e era apresentado como sinal de maturidade |
| Problema | O CSPM avaliava apenas 60% das contas; as contas restantes, criadas fora do processo padrão, concentravam buckets públicos e chaves de longa duração |
| Descoberta | Em um incidente, a causa estava em uma conta que não aparecia nas métricas |
| Correções | Métrica de **cobertura** (POS-001 e GOV-001) reportada junto dos percentuais; reconciliação do inventário com a estrutura da organização; meta de 100% de cobertura antes de metas de conformidade |

**Lição:** sem **cobertura**, o percentual de conformidade engana; meça o universo antes do resultado.

## 2. Caso 2: a média que escondia a cauda

| Item | Descrição |
|---|---|
| Situação | O tempo médio de correção de achados críticos era de 6 dias, dentro da meta de 7 |
| Problema | Uma cauda de 15% dos achados tinha mais de 120 dias, concentrada em exceções sem prazo e em ativos sem dono |
| Correções | Reportar **mediana, P90 e envelhecimento**; exceções com prazo e dono; meta de zero achados críticos acima do SLA; alertas por item vencido |

**Lição:** médias escondem a cauda onde o risco se acumula; use percentis e envelhecimento.

## 3. Caso 3: a meta que virou manipulação

| Item | Descrição |
|---|---|
| Situação | O bônus de uma equipe dependia da redução do número de achados abertos |
| Problema | A equipe passou a marcar achados como exceção ou a suprimir regras de detecção, e o número caiu sem melhora do risco real |
| Descoberta | Uma auditoria por amostragem encontrou exceções sem justificativa e regras suprimidas sem aprovação |
| Correções | Conjunto de métricas equilibrado (exceções, supressões e eficácia), auditorias por amostragem, registro de exceções com aprovação independente e metas de resultado (incidentes e tempo de exposição), e não só de contagem |

**Lição (lei de Goodhart):** quando uma medida vira meta, ela tende a deixar de ser uma boa medida; proteja-a com métricas complementares e verificações independentes.

## 4. Caso 4: o MTTR que significava coisas diferentes

| Item | Descrição |
|---|---|
| Situação | Duas equipes reportavam MTTR, uma medindo até a contenção e a outra até o encerramento do chamado |
| Problema | O comitê comparou os números e concluiu que uma equipe era três vezes mais lenta; as decisões de investimento foram distorcidas |
| Correções | Glossário com definições explícitas de MTTD, MTTA, MTTC e MTTR; início e fim registrados em campos próprios nos incidentes; reapuração das séries |

**Lição:** defina os tempos antes de medir; números com definições diferentes não são comparáveis.

## 5. Caso 5: o relatório ao conselho que gerou decisão

| Item | Descrição |
|---|---|
| Situação | Os relatórios ao conselho tinham 40 páginas de números sem contexto, e as reuniões terminavam sem decisões |
| Mudança | Relatório de 3 páginas: 8 KRIs ligados ao apetite de risco, tendência e semáforo com critérios, 3 riscos principais com impacto no negócio e **três decisões solicitadas** |
| Resultado | O conselho aprovou a eliminação de credenciais de longa duração em 90 dias e o financiamento do teste de recuperação de desastres; as decisões foram acompanhadas no trimestre seguinte |

**Lição:** relatórios eficazes terminam em **decisões**; menos números, mais contexto.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Percentuais sem cobertura do inventário | Falsa sensação de segurança | Reportar cobertura junto e reconciliar o inventário |
| Métricas de vaidade (contagem de ataques bloqueados) | Decisões sem base | GQM: cada métrica com uma decisão associada |
| Médias sem percentis ou envelhecimento | Cauda de risco invisível | Mediana, P90 e idade dos itens |
| Metas simples ligadas a incentivos | Manipulação (lei de Goodhart) | Conjunto equilibrado e auditorias por amostragem |
| Definições ambíguas (MTTR e "crítico") | Comparações incorretas | Glossário e fichas de métricas versionadas |
| Lacunas de dados tratadas como conformes | Subestimação do risco | Marcar como "sem dados" e reportar a lacuna |
| Coleta manual e sem rastreabilidade | Erros e relatórios demorados | Automação, métricas como código e evidências por período |
| Muitos indicadores para todos os públicos | Ruído e fadiga | Poucos indicadores por público |
| Falta de dono e de ação para itens vermelhos | Reuniões sem efeito | Dono, ação e prazo por desvio |
| Mudanças de definição sem registro | Séries históricas quebradas | Versionamento e nota de impacto |
| Dados de métricas sensíveis sem controle de acesso | Vazamento de lista de exposições | Acesso restrito, minimização e retenção |
| Apenas métricas de conformidade | Não mostram eficácia | Incluir métricas de eficácia (incidentes, tempos e exposição) |
| Não ligar métricas ao apetite de risco | KRIs sem limiares significativos | Limiares aprovados pelo comitê de riscos |
| Não revisar o conjunto de indicadores | Métricas obsoletas | Revisão semestral e remoção das que não apoiam decisões |

## 7. Exercícios práticos

1. Escolha um objetivo de segurança em nuvem, derive 3 questões e 5 métricas pelo método GQM e preencha a ficha de uma delas (arquivo 1).
2. Escreva as definições de MTTD, MTTA, MTTC e MTTR para a sua organização e aplique-as aos dados sintéticos de incidentes do arquivo 5.
3. Com os dados sintéticos do arquivo 2, execute as consultas em DuckDB e calcule a conformidade por provedor e a idade dos achados; escreva uma interpretação de 5 linhas incluindo a cobertura.
4. Crie as definições em YAML de 3 métricas do arquivo 3, rode o validador do arquivo 6 e corrija os erros encontrados.
5. Calcule a mediana e o P90 do tempo de correção de vulnerabilidades com os dados do arquivo 4 e compare com a média; explique a diferença.
6. Escreva um cartão de KRI (arquivo 7) para "dados restritos expostos" com limiares e ações, ligando ao apetite de risco.
7. Monte o relatório mensal de 1 página (arquivo 7) com dados fictícios, incluindo mensagem principal, desvios, decisões e notas de qualidade dos dados.
8. Avalie a maturidade de uma organização fictícia nos 7 domínios do arquivo 7, com evidências, e proponha metas de 12 meses.
9. Identifique no caso 3 três métricas complementares que dificultariam a manipulação e descreva como verificá-las.
10. Redija o relatório trimestral ao conselho (arquivo 7) em até 3 páginas, com 8 KRIs e 3 decisões solicitadas.

Use somente dados sintéticos ou autorizados, e proteja os dados de métricas.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Qual a diferença entre KPI e KRI? | O KPI mede o desempenho em relação a um objetivo; o KRI sinaliza mudança na exposição ao risco, com limiares ligados ao apetite de risco |
| O que é o método GQM? | Partir de um objetivo, formular questões e derivar as métricas que as respondem |
| Por que reportar a cobertura junto do percentual de conformidade? | Porque o percentual só representa a parte do ambiente efetivamente medida |
| Por que usar mediana e P90 em vez de média? | A média esconde a cauda de itens antigos, onde o risco se acumula |
| O que diz a lei de Goodhart? | Quando uma medida se torna meta, tende a deixar de ser uma boa medida |
| Por que padronizar as definições de MTTD, MTTA, MTTC e MTTR? | Para que os números sejam comparáveis entre equipes e períodos |
| O que significa tratar lacunas como "sem dados"? | Não presumir conformidade quando não há medição, reportando a lacuna |
| Quais são as vantagens de métricas como código? | Versionamento, revisão, testes, reprodutibilidade e evidências para auditoria |
| O que um relatório ao conselho deve conter? | KRIs ligados ao apetite de risco, tendência, incidentes relevantes e decisões solicitadas |
| Para que serve o modelo de maturidade? | Avaliar a evolução por domínio, com evidências, e orientar o roadmap |

## 9. Casos de uso corporativos

- Treinamento de líderes de segurança, de plataforma e de risco sobre medição e comunicação.
- Revisão do conjunto de indicadores existente, removendo métricas sem decisão associada.
- Base para o roadmap (pasta 28) e para as auditorias (pasta 29).

## 10. Normas e frameworks relevantes

- ISO/IEC 27001:2022 e 27004:2016; NIST SP 800-55; NIST CSF 2.0; CIS Controls v8
- ISO 31000:2018; COBIT 2019; Open FAIR
- LGPD (tratamento dos dados de métricas); pastas 03, 04, 12 e 24 a 26 deste repositório

## 11. Referências

- ISO/IEC. ISO/IEC 27004:2016.
- NIST. SP 800-55; Cybersecurity Framework 2.0.
- Arquivos 1 a 7 desta pasta.
