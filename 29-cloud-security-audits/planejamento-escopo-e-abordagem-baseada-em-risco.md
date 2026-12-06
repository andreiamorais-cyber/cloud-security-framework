# Planejamento, Escopo e Abordagem Baseada em Risco

> **Objetivo pedagógico:** construir o **universo de auditoria** e o **plano baseado em risco**, definir o **escopo e os critérios** de cada trabalho, elaborar a **matriz de riscos e controles (RCM)**, decidir **quando confiar em relatórios de terceiros**, planejar **amostragem** e **acessos de leitura** com privilégio mínimo, e formalizar o trabalho em uma **carta de auditoria**.

## 1. Universo de auditoria e plano baseado em risco

| Elemento | Descrição |
|---|---|
| Universo de auditoria | Conjunto de processos, sistemas, provedores, domínios e unidades auditáveis (por exemplo, identidade, dados, rede, registros, resposta e terceiros) |
| Fatores de risco | Criticidade para o negócio, exposição, complexidade, mudanças recentes, incidentes, achados anteriores, requisitos regulatórios e maturidade (pasta 28) |
| Pontuação | Classificação de cada item por probabilidade e impacto, com ponderação por incerteza |
| Cobertura | Frequência por nível de risco: alto (anual), médio (a cada 2 anos) e baixo (a cada 3 anos), ou por gatilhos |
| Gatilhos extraordinários | Incidentes graves, mudanças regulatórias, fusões e solicitações do conselho |
| Capacidade | Horas e competências disponíveis; uso de especialistas externos quando necessário |

```
pontuacao_de_risco = impacto x probabilidade x fator_de_incerteza
```

O modelo ordena o plano, mas as decisões são tomadas com o comitê de auditoria e documentadas.

## 2. Escopo e critérios de cada trabalho

| Elemento | Conteúdo |
|---|---|
| Objetivo | Que questão de risco a auditoria responde (por exemplo, "os acessos privilegiados em nuvem são controlados e revisados?") |
| Escopo | Provedores, contas, assinaturas, projetos, regiões, aplicações, período auditado e exclusões justificadas |
| **Critérios** | Políticas internas, padrões, benchmarks (CIS, MCSB e FSBP), requisitos regulatórios e contratuais |
| Abordagem | Entrevistas, análise de configuração, consultas, testes e uso de ferramentas |
| Limitações | Dados indisponíveis, dependência de terceiros e restrições de acesso |
| Equipe e cronograma | Papéis, competências e datas |
| Partes interessadas | Auditada, patrocinadores, segunda linha e jurídico |

**Escopo na nuvem:** defina com precisão **o universo de contas e projetos** (reconciliado com a estrutura da organização, pastas 24 a 26), o **período** (ambientes mudam) e a **fronteira de responsabilidade** (arquivo 5).

## 3. Matriz de riscos e controles (RCM)

| Campo | Exemplo |
|---|---|
| Risco | Uso indevido de credenciais privilegiadas leva ao acesso não autorizado a dados |
| Objetivo de controle | Garantir que acessos privilegiados sejam temporários, aprovados e monitorados |
| Controle | Acesso privilegiado sob demanda com aprovação e registro; revisão trimestral |
| Tipo e frequência | Preventivo e detectivo; contínuo e trimestral |
| Dono do controle | Identidade e plataforma |
| Critério | Política de acesso privilegiado; CIS (IAM) e MCSB (acesso privilegiado) |
| Teste de desenho | Examinar a política, a configuração e o fluxo de aprovação |
| Teste de eficácia | Amostra de ativações e de revisões no período |
| Evidência esperada | Exportações de atribuições, registros de ativação e atas de revisão |

A RCM liga **risco, controle, critério e teste**, e orienta o programa de trabalho (arquivo 4).

## 4. Confiança em relatórios de terceiros

Para controles operados pelo **provedor** (datacenter, hipervisor e plataforma), a auditoria **apoia-se** em relatórios independentes, em vez de testá-los diretamente.

| Pergunta | Verificação |
|---|---|
| O relatório cobre os **serviços e as regiões** usados? | Comparar com o inventário de serviços |
| O **período** é adequado? | Relatório Tipo II cobrindo o período auditado; cartas de continuidade (*bridge letters*) para lacunas |
| A **opinião** é favorável e há exceções relevantes? | Ler a opinião e as exceções |
| Há **controles complementares do usuário (CUECs)** a cargo do cliente? | Mapear cada CUEC para um controle do cliente e testá-lo |
| Há **subservicers** excluídos (*carve-out*)? | Avaliar a cobertura e a dependência |
| O auditor é **competente e independente**? | Avaliar a reputação e a norma aplicada |

Os detalhes de leitura de relatórios estão no arquivo 5.

## 5. Amostragem

| Conceito | Descrição |
|---|---|
| **População** | Conjunto completo de itens sobre os quais se quer concluir (por exemplo, todas as ativações de acesso privilegiado no período); deve ser **completa e exata** |
| Amostragem estatística | Seleção aleatória, com possibilidade de inferir para a população e quantificar o risco de amostragem |
| Amostragem por julgamento | Seleção baseada em risco ou em características (por exemplo, itens de maior valor); não permite inferência estatística |
| Análise de população completa | Na nuvem, muitas vezes é possível **testar 100%** por consulta (por exemplo, todas as contas e todas as chaves) |
| Tamanho da amostra | Depende da frequência do controle, do risco e da metodologia da organização |
| Itens com exceção | Ampliar a amostra ou a investigação, e avaliar a causa |

### Tamanhos de amostra ilustrativos por frequência do controle

| Frequência do controle | Amostra típica (ilustrativa) |
|---|---|
| Anual | 1 |
| Trimestral | 2 |
| Mensal | 2 a 5 |
| Semanal | 5 a 15 |
| Diária | 20 a 40 |
| Várias vezes ao dia ou contínua | 25 a 60 (ou população completa por análise de dados) |

Siga a **metodologia de amostragem aprovada** (por exemplo, as orientações do ISACA e das normas de auditoria); os valores acima são apenas ilustrativos.

### Seleção reproduzível em DuckDB

```sql
-- Amostra aleatória reprodutível de 25 itens da população de ativações de acesso privilegiado
-- (a semente fixa permite repetir a seleção e documentá-la nos papéis de trabalho)
SELECT *
FROM read_csv_auto('populacao_ativacoes.csv')
USING SAMPLE reservoir(25 ROWS) REPEATABLE (42);

-- Verificação de completude da população: contagem e intervalo de datas
SELECT count(*) AS itens, min(data_ativacao) AS primeira, max(data_ativacao) AS ultima
FROM read_csv_auto('populacao_ativacoes.csv');
```

Documente a **fonte da população**, a **data da extração**, a **semente** e a **consulta** utilizadas.

## 6. Acessos e ferramentas de auditoria

| Tema | Prática |
|---|---|
| Privilégio mínimo e somente leitura | Funções de leitura e de auditoria, por federação e com prazo (por exemplo, funções gerenciadas de auditoria de segurança dos provedores; pastas 24 a 26) |
| Aprovação | Acesso formalmente solicitado e aprovado pela auditada e pela segurança |
| Registro | O uso das contas de auditoria é registrado e monitorado |
| Ferramentas | Consultas, CLI, exportações e ferramentas de postura em modo de leitura; sem executar ações que alterem o ambiente |
| Dados sensíveis | Evitar coletar segredos e dados pessoais; minimizar e proteger o que for coletado (LGPD) |
| Isolamento | Papéis de trabalho em local seguro, com controle de acesso e retenção definida |
| Impacto operacional | Evitar varreduras ou consultas que causem carga ou custo relevantes; coordenar com as equipes |

## 7. Carta de auditoria e comunicação

| Elemento | Conteúdo |
|---|---|
| Objetivo e escopo | Conforme o item 2 |
| Critérios e abordagem | Conforme os itens 2 e 3 |
| Equipe, datas e entregas | Papéis, cronograma e produtos |
| Acessos e informações necessárias | Lista de solicitações, com prazos |
| Confidencialidade e uso do relatório | Restrições de distribuição |
| Contatos e escalonamento | Pontos focais e fluxo de decisão sobre impasses |

A **reunião de abertura** alinha expectativas; a **reunião de encerramento** apresenta os resultados preliminares, sem surpresas.

## 8. Exemplo prático: planejamento de uma auditoria de dados em nuvem

| Item | Definição |
|---|---|
| Objetivo | Avaliar se os dados classificados como restritos em nuvem estão protegidos contra exposição e perda |
| Escopo | 3 provedores, 48 contas e 120 projetos; armazenamento, bancos, chaves e backups; período de 6 meses |
| Critérios | Política de classificação, CIS, MCSB, FSBP e LGPD (art. 46) |
| Riscos | Exposição pública, criptografia insuficiente, perda de backups e acessos excessivos |
| Abordagem | População completa por consulta (recursos de dados) e amostra de 25 restaurações e de 25 revisões de acesso |
| Confiança em terceiros | SOC 2 Tipo II dos provedores com mapeamento de CUECs |
| Acessos | Funções de leitura de auditoria por federação, aprovadas por 30 dias |
| Cronograma | 6 semanas, com abertura, execução, validação dos achados e encerramento |

## 9. Casos de uso corporativos

- Plano anual de auditoria de segurança em nuvem com pontuação de risco por tema.
- RCM padronizada por domínio, reutilizada em auditorias recorrentes.
- Procedimento de acessos de auditoria somente leitura, com aprovação e prazo.

## 10. Normas e frameworks relevantes

- ISO 19011:2018 (programa de auditoria); ISO/IEC 27007:2020; ISO/IEC TS 27008:2019
- IIA (Normas Globais, planejamento); ISACA ITAF (planejamento e amostragem); COBIT 2019
- CSA CCM v4; LGPD; pastas 03, 04, 16 e 28 deste repositório

## 11. Checklist operacional: planejamento

- [ ] Universo de auditoria e plano anual baseados em risco, aprovados pelo comitê
- [ ] Objetivo, escopo, critérios, abordagem e limitações definidos por trabalho
- [ ] Universo de contas e projetos reconciliado com a estrutura da organização
- [ ] RCM com risco, controle, critério, teste e evidência
- [ ] Decisão documentada sobre a confiança em relatórios de terceiros e mapeamento de CUECs
- [ ] Amostragem definida (população, método, tamanho, semente e fonte)
- [ ] Acessos somente leitura aprovados, registrados e com prazo; minimização de dados sensíveis
- [ ] Carta de auditoria enviada e reunião de abertura realizada

## 12. Referências

- ISO. ISO 19011:2018.
- ISACA. ITAF; orientações de amostragem de auditoria.
- Pastas 03, 04, 16 e 28 deste repositório.
