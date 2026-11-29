# Relatórios, Acompanhamento de Achados, Programa Anual, Modelos e Checklist

> **Objetivo pedagógico:** transformar os resultados das avaliações em correções verificadas: estruturar relatórios para públicos técnicos e executivos, escrever achados reproduzíveis com severidade justificada, agrupar por causa raiz, acompanhar a correção com prazos e reteste, integrar os resultados ao registro de riscos, calcular indicadores com DuckDB, planejar o programa anual de avaliações e usar modelos e um checklist completo.

## 1. Estrutura do relatório

| Seção | Conteúdo | Público |
|---|---|---|
| Resumo executivo | Objetivo, resultado geral, principais riscos, decisões necessárias e recomendações estratégicas, em uma página e sem jargão | Direção e comitês |
| Escopo, método e limitações | O que foi avaliado, como, quando e o que ficou fora; pressupostos e restrições | Todos |
| Visão geral dos resultados | Distribuição por severidade, por domínio e por causa; comparação com avaliações anteriores | Gestão |
| Caminhos de ataque e cenários (quando aplicável) | Narrativa e diagrama dos encadeamentos até o impacto | Técnico e gestão |
| Achados detalhados | Fichas (item 2) | Técnico |
| Observações positivas | Controles que funcionaram | Todos |
| Detecção e resposta (quando aplicável) | Matriz de correlação (arquivo 4) | Segurança e operações |
| Recomendações priorizadas e plano | Ações, responsáveis, prazos e dependências | Gestão e técnico |
| Apêndices | Diário de atividades, evidências mascaradas, ferramentas e referências | Técnico |

Boas práticas: **clareza, brevidade no resumo, rastreabilidade das evidências e tom factual, sem culpabilização**. Informação sensível (credenciais, dados pessoais e detalhes de exploração) deve ser **mascarada** e o relatório distribuído com **acesso restrito**.

## 2. Estrutura de um achado

| Campo | Orientação |
|---|---|
| ID e título | Identificador estável e título descritivo ("Papel de suporte pode assumir papel de leitura com acesso a dados pessoais") |
| Severidade e justificativa | Crítica, alta, média, baixa ou informativa, com os fatores considerados (item 3) |
| Ativos e escopo afetados | Contas, recursos e sistemas |
| Descrição | O que foi encontrado, de forma objetiva |
| Evidência | Comando, captura ou registro, mascarados, com data e hora; passos para **reproduzir** |
| Impacto | O que um atacante alcançaria; dados e processos afetados |
| Probabilidade e pré-condições | Facilidade, privilégios necessários e exposição |
| Recomendação | Ação específica, alternativas e esforço estimado |
| Controles e referências | Controle da linha de base, CIS, ATT&CK, CWE ou outras referências |
| Causa raiz | Falha de processo, de padrão, de desenho ou de implementação |
| Responsável sugerido e prazo | Conforme o SLA da severidade |

## 3. Severidade

| Fator | Pergunta |
|---|---|
| Impacto | Que dados e funções são alcançados? Qual a classificação? |
| Probabilidade e facilidade | Quantas condições o atacante precisa? Há exploração pública? |
| Exposição | O ativo é alcançável de fora? |
| Controles compensatórios | Há outra camada verificada que reduz o risco? |
| Sistemicidade | Afeta um ativo ou todo um padrão? |
| Detecção | O ataque seria percebido e contido? |

| Severidade | Descrição (exemplo) | Prazo de correção (exemplo) |
|---|---|---|
| Crítica | Comprometimento provável de dados restritos ou de funções críticas, com baixa complexidade | Mitigação imediata; correção em até 7 dias |
| Alta | Impacto relevante com condições moderadas | Até 30 dias |
| Média | Impacto limitado ou condições difíceis | Até 90 dias |
| Baixa | Impacto pequeno ou melhoria de boas práticas | Próximo ciclo (até 180 dias) |
| Informativa | Observação sem risco direto | Sem prazo |

Para vulnerabilidades de software, use a priorização da pasta 15 (CVSS, EPSS, KEV e contexto) em conjunto. Os **prazos devem ser coerentes** com os SLAs de vulnerabilidades e com o registro de riscos.

## 4. Causa raiz e agrupamento

| Prática | Descrição |
|---|---|
| Agrupar achados por causa comum | Por exemplo, 40 buckets sem bloqueio público podem ter uma causa: módulo de infraestrutura sem o padrão |
| Distinguir falha pontual de sistêmica | Falhas sistêmicas exigem correção de **padrão, política ou processo**, e não ativo por ativo |
| Cinco porquês e análise de contribuintes | Aprofundar a causa (processo, ferramenta, capacitação ou governança) |
| Corrigir na origem | Alterar módulos, políticas preventivas e verificações no pipeline |
| Evitar correções cosméticas | Resolver o sintoma sem eliminar a causa gera recorrência |

## 5. Acompanhamento da correção

```mermaid
flowchart TD
    A["Relatório entregue e devolutiva realizada"] --> B["Achados registrados com responsável, prazo e prioridade"]
    B --> C["Planos de ação aprovados (corrigir, mitigar, aceitar com exceção ou contestar)"]
    C --> D["Correção implementada"]
    D --> E["Reteste ou verificação independente (críticos e altos obrigatórios)"]
    E --> F{"Verificado?"}
    F -- "Sim" --> G["Encerrar com evidência"]
    F -- "Não" --> H["Reabrir e escalar"]
    C --> I["Aceitação: exceção formal com alçada, controles compensatórios e prazo"]
    G --> J["Atualizar o registro de riscos e a linha de base; registrar lições aprendidas"]
    I --> J
```

| Prática | Descrição |
|---|---|
| Registro único de achados | Todas as avaliações (internas, externas, auditorias e testes) alimentam o mesmo registro |
| Responsáveis e prazos | Por severidade, alinhados aos SLAs |
| Escalonamento automático | Alertas a 50%, 80% e 100% do prazo |
| Contestação | Processo para discordar de um achado, com evidência e revisão pelo avaliador |
| Exceções | Alçada, controles compensatórios, prazo e revisão (pasta 04, arquivo 5; pasta 12, arquivo 7) |
| Reteste | Obrigatório para críticos e altos; por amostra para os demais |
| Integração ao registro de riscos | Achados críticos e altos geram ou atualizam riscos (pasta 04) |
| Realimentação | Lições atualizam a linha de base, o modelo de ameaças, as detecções e os padrões de infraestrutura |

### Análise do registro de achados com DuckDB

`achados.csv` (fictício):

```
id,titulo,severidade,controle,origem,abertura,prazo,situacao,recorrente
A-001,Confianca excessiva entre papeis,critica,BSL-10,teste-de-intrusao-2026,2026-10-05,2026-10-12,fechado,nao
A-002,Sem deteccao de acesso a dados restritos,alta,BSL-18,teste-de-intrusao-2026,2026-10-05,2026-11-04,aberto,nao
A-003,Bucket legado sem bloqueio publico,alta,BSL-17,revisao-de-configuracao-2026,2026-09-14,2026-10-14,aberto,sim
A-004,Chaves de CI de longa duracao,alta,BSL-09,revisao-de-configuracao-2026,2026-09-14,2026-10-14,fechado,sim
A-005,Rotacao de chaves ausente,media,BSL-21,revisao-de-configuracao-2026,2026-09-14,2026-12-13,aberto,nao
A-006,Regra de firewall aberta em teste,baixa,BSL-14,revisao-de-configuracao-2026,2026-09-14,2027-03-13,aberto,nao
```

```sql
-- 1) Achados abertos vencidos (data de referência: 2026-11-27)
SELECT id, titulo, severidade, controle, prazo,
       date_diff('day', CAST(prazo AS DATE), DATE '2026-11-27') AS dias_de_atraso
FROM read_csv_auto('achados.csv')
WHERE situacao = 'aberto' AND CAST(prazo AS DATE) < DATE '2026-11-27'
ORDER BY CASE severidade WHEN 'critica' THEN 1 WHEN 'alta' THEN 2 WHEN 'media' THEN 3 ELSE 4 END, dias_de_atraso DESC;

-- 2) Achados recorrentes por controle (indicam falha sistêmica) e taxa de fechamento por severidade
SELECT controle, count(*) AS total, count(*) FILTER (WHERE recorrente = 'sim') AS recorrentes
FROM read_csv_auto('achados.csv')
GROUP BY controle
HAVING count(*) FILTER (WHERE recorrente = 'sim') > 0
ORDER BY recorrentes DESC;

SELECT severidade,
       count(*) AS total,
       count(*) FILTER (WHERE situacao = 'fechado') AS fechados,
       round(100.0 * count(*) FILTER (WHERE situacao = 'fechado') / count(*), 1) AS pct_fechado
FROM read_csv_auto('achados.csv')
GROUP BY severidade
ORDER BY CASE severidade WHEN 'critica' THEN 1 WHEN 'alta' THEN 2 WHEN 'media' THEN 3 ELSE 4 END;
```

## 6. Indicadores do programa de avaliações

| Indicador | Definição | Meta típica |
|---|---|---|
| Cobertura de avaliações | Sistemas críticos avaliados no período ÷ sistemas críticos | 100% por ciclo |
| Tempo de correção por severidade | Mediana entre a entrega e a verificação | Dentro do SLA |
| Achados vencidos | Abertos além do prazo | Zero para críticos e altos |
| Reincidência | Achados de controles já reportados antes ÷ total | Em redução |
| Reteste concluído | Críticos e altos retestados ÷ corrigidos | 100% |
| Cobertura de detecção (equipes roxa e vermelha) | Técnicas detectadas ÷ técnicas emuladas | Crescente |
| Achados por causa raiz sistêmica | Percentual de achados explicados por causas comuns | Em redução após correções |
| Terceiros críticos avaliados | Fornecedores críticos com avaliação válida ÷ fornecedores críticos | 100% |
| Achados descobertos externamente | Descobertos por pesquisadores, clientes ou incidentes e não pelo programa | Em redução |

## 7. Programa anual de avaliações

| Trimestre | Atividade (exemplo) |
|---|---|
| T1 | Revisão de configuração aprofundada das contas críticas; teste de intrusão da plataforma de pagamentos; reavaliação de terceiros críticos |
| T2 | Equipe roxa (ciclo 1: identidade e plano de controle); revisão de arquitetura de novos sistemas; reteste dos achados do T1 |
| T3 | Equipe roxa (ciclo 2: dados, rede e contêineres); teste de intrusão de sistemas secundários e de pipelines; auditoria interna de controles de nuvem (pasta 29) |
| T4 | Equipe vermelha ou avaliação baseada em ameaças (conforme o ciclo); avaliação de maturidade; consolidação, plano do próximo ano e relatório ao conselho |
| Contínuo | Gestão de postura e varredura de vulnerabilidades (pastas 15 e 17); avaliações de gatilho (mudanças relevantes, incidentes e aquisições); programa de divulgação de vulnerabilidades |

| Elemento do plano | Conteúdo |
|---|---|
| Critérios de priorização | Criticidade, riscos do registro, mudanças planejadas, achados anteriores e exigências regulatórias |
| Orçamento e capacidade | Avaliadores internos e externos; rodízio de fornecedores |
| Calendário coordenado | Evitar períodos críticos e conflitos com mudanças |
| Governança | Aprovação do plano pelo comitê; relatório de acompanhamento trimestral |

## 8. Modelos

### 8.1 Modelo de relatório (resumo executivo)

| Item | Conteúdo |
|---|---|
| Avaliação | Tipo, período, escopo e equipe |
| Objetivo e pergunta | O que se queria saber |
| Conclusão geral | Em 3 a 5 frases, com a classificação geral (por exemplo, satisfatório, com melhorias necessárias ou insuficiente) |
| Principais riscos | Até 5, em linguagem de negócio |
| Pontos fortes | Até 3 |
| Decisões e apoio necessários | Recursos, prazos e aceitação de riscos |
| Próximos passos | Plano, responsáveis e data do reteste |

### 8.2 Ficha de achado

| Campo | Preenchimento |
|---|---|
| ID, título e severidade | |
| Ativos afetados | |
| Descrição | |
| Evidência e passos de reprodução (mascarados) | |
| Impacto e probabilidade | |
| Recomendação | |
| Controles e referências | |
| Causa raiz | |
| Responsável sugerido e prazo | |

### 8.3 Plano de ação

| Achado | Ação | Responsável | Prazo | Dependências | Situação | Verificação (reteste) |
|---|---|---|---|---|---|---|
| | | | | | | |

### 8.4 Termo de contestação

| Campo | Preenchimento |
|---|---|
| Achado contestado | |
| Argumento e evidência da área | |
| Análise do avaliador | |
| Decisão (mantido, ajustado ou retirado) e justificativa | |
| Aprovação | |

## 9. Checklist de avaliações de segurança em nuvem

**Programa:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 9.1 Planejamento

- [ ] Tipos de avaliação, frequências e gatilhos definidos, com plano anual aprovado
- [ ] Escopo, regras de engajamento, autorização e conformidade com políticas dos provedores para cada avaliação
- [ ] Avaliadores qualificados e independentes; confidencialidade e proteção de evidências

### 9.2 Execução

- [ ] Revisões de configuração e de arquitetura com acesso de leitura e amostragem validada
- [ ] Testes de intrusão com limites seguros, prova mínima e correlação com a detecção
- [ ] Equipes roxa e vermelha com governança, célula branca e métricas de detecção
- [ ] Avaliações de terceiros proporcionais à criticidade, com evidências verificadas

### 9.3 Resultados e correção

- [ ] Relatórios com resumo executivo, achados reproduzíveis, causa raiz e observações positivas
- [ ] Registro único de achados com responsáveis, prazos e escalonamento
- [ ] Reteste obrigatório para críticos e altos; exceções formais com alçada e prazo
- [ ] Integração ao registro de riscos, à linha de base, ao modelo de ameaças e às detecções
- [ ] Indicadores reportados trimestralmente e programa revisado anualmente

## 10. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem achados críticos ou altos vencidos, com plano e prazos |
| Não conforme | Sistemas críticos sem avaliação no ciclo, avaliações sem autorização formal, achados críticos ou altos vencidos sem exceção, ou ausência de reteste; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 11. Exemplo prático: do relatório ao fechamento

| Etapa | Resultado |
|---|---|
| Teste de intrusão com comprometimento presumido | 1 achado crítico, 2 altos, 5 médios e 3 observações positivas |
| Devolutiva | Reunião de 90 minutos com segurança, plataforma e produto; plano aprovado em 3 dias |
| Correção | Crítico corrigido em 6 dias (condições nas confianças entre papéis); altos em 24 dias (permissões de leitura e detecção de acesso a dados) |
| Reteste | Realizado em 30 dias: crítico e altos verificados; um alto reaberto por correção incompleta e concluído em 5 dias |
| Causa raiz | Ausência de revisão de relações de confiança entre papéis e de padrão de módulo de IAM |
| Melhorias sistêmicas | Módulo padrão com condições nas confianças, política preventiva e verificação no pipeline; detecção validada em exercício roxo |
| Integração | Riscos atualizados no registro; ameaça 005 do modelo reavaliada; indicador de reincidência acompanhado |

## 12. Casos de uso corporativos

- Registro único de achados de todas as fontes (testes, auditorias, avaliações e incidentes), com painel para o comitê.
- Relatórios trimestrais ao conselho com resumo executivo e indicadores do programa.
- Evidências de avaliações para clientes, certificações e reguladores.

## 13. Normas e frameworks relevantes

- NIST SP 800-115 (relatórios e acompanhamento); NIST SP 800-53A Rev. 5; NIST SP 800-53 Rev. 5 (CA-5, plano de ação e marcos; CA-7, monitoramento contínuo)
- ISO/IEC 27001:2022 (9.2, auditoria interna; 10.1 e 10.2, melhoria e não conformidade); ISO/IEC 27007:2020; ISO 19011:2018
- PTES (relatórios); OWASP Web Security Testing Guide (relatórios); CSA CCM v4 (AAC)

## 14. Referências

- Scarfone, K. et al. NIST SP 800-115, cap. 7. 2008.
- PTES. Reporting (pentest-standard.org).
- ISO/IEC 27001:2022, cláusulas 9 e 10.
- Documentação do DuckDB.
- Pastas 04, 12, 15 e 29 deste repositório.
