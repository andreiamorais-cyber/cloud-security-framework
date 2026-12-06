# Achados, Classificação e Relatório de Auditoria

> **Objetivo pedagógico:** redigir **achados** claros e acionáveis (critério, condição, causa, efeito e recomendação), **classificar a severidade**, tratar a **resposta da gestão** e os **planos de ação**, e estruturar o **relatório de auditoria** com conclusão (opinião), tom adequado e controle de qualidade.

## 1. Estrutura de um achado

| Elemento | Pergunta | Exemplo |
|---|---|---|
| **Critério** | O que deveria ser? | A política exige federação de identidade e proíbe chaves de longa duração com privilégio em produção |
| **Condição** | O que foi encontrado? | 5 chaves privilegiadas de longa duração, a mais antiga com 2,5 anos, e pipelines com segredos estáticos |
| **Causa** | Por que ocorreu? | Ausência de política preventiva e de plano de migração; falta de dono para as credenciais de pipelines |
| **Efeito (consequência)** | Qual o risco ou o impacto? | Vazamento de credenciais pode permitir acesso amplo a dados e a recursos de produção |
| **Recomendação** | O que fazer? | Migrar para federação de identidade de carga; impedir a criação de chaves por política; definir donos; monitorar |
| **Evidências** | Que fatos sustentam o achado? | Exportações de credenciais (hash), consultas, papéis de trabalho |

Escreva com **fatos verificados**, sem adjetivos, com o achado **revalidado com a auditada** para evitar erros factuais.

## 2. Classificação de severidade

| Severidade | Critério (exemplos) | Prazo de resposta típico |
|---|---|---|
| **Crítica** | Risco imediato de comprometimento ou de violação grave de requisito legal, com exposição real (por exemplo, dados restritos expostos publicamente) | Ação imediata (dias) |
| **Alta** | Deficiência significativa de controle em área crítica, com alta probabilidade de impacto relevante | Até 30 a 60 dias |
| **Média** | Deficiência que aumenta o risco, mas com controles compensatórios parciais | Até 90 a 120 dias |
| **Baixa** | Oportunidade de melhoria ou desvio de baixo impacto | Até 180 dias ou próximo ciclo |
| **Observação** | Comentário sem exigência de ação | Sem prazo |

A severidade considera **impacto**, **probabilidade**, **extensão** (quantas contas e sistemas), **existência de controles compensatórios**, **recorrência** e **obrigações regulatórias**. Documente a **justificativa** da classificação e aplique-a de forma consistente em todas as auditorias.

## 3. Causa raiz

| Técnica | Uso |
|---|---|
| Cinco porquês | Aprofundar as causas até um fator de processo, de pessoas, de tecnologia ou de governança |
| Diagrama de causa e efeito | Organizar causas por categoria |
| Análise de padrões | Verificar se o problema ocorre em várias contas ou equipes (falha sistêmica) |

Recomendações que atacam a **causa raiz** (por exemplo, uma política preventiva) evitam a reincidência, ao contrário de correções pontuais.

## 4. Resposta da gestão e plano de ação

| Elemento | Requisito |
|---|---|
| Concordância | A gestão concorda, concorda em parte ou discorda, com justificativa |
| Ação | Ação específica, mensurável e que trate a causa raiz |
| Dono | Responsável nominal (cargo) |
| Prazo | Data realista, alinhada à severidade |
| Marcos intermediários | Para ações longas |
| Risco aceito | Se a gestão decidir não agir, **aceitação formal do risco** por quem tem autoridade, com prazo de revisão |
| Evidência de conclusão | O que será entregue para comprovar a correção |

A auditoria **avalia a adequação** da resposta, e não a redige; se a resposta não tratar o risco, o desacordo é registrado e escalado ao comitê de auditoria.

## 5. Opinião e conclusão geral

| Conclusão | Significado |
|---|---|
| **Satisfatório** (controles eficazes) | Os controles testados são adequados e operam de forma consistente; poucos desvios de baixo risco |
| **Parcialmente satisfatório** (necessita melhorias) | Há deficiências relevantes, mas o ambiente de controle é, em geral, adequado |
| **Insatisfatório** (controles ineficazes) | Deficiências significativas ou sistêmicas; risco inaceitável sem ações |

As escalas variam por organização: defina critérios claros e consistentes.

## 6. Estrutura do relatório

| Seção | Conteúdo |
|---|---|
| **Resumo executivo** | Objetivo, conclusão, principais riscos e decisões necessárias, em 1 página |
| Contexto, escopo e critérios | O que foi auditado, período, provedores, critérios e limitações |
| Metodologia | Abordagem, testes, amostras e uso de relatórios de terceiros |
| Resultados positivos | Pontos fortes e controles eficazes |
| Achados | Estrutura de critério, condição, causa, efeito e recomendação, por severidade |
| Respostas da gestão e planos de ação | Concordância, ação, dono e prazo |
| Conclusão e opinião | Conforme a escala |
| Anexos | Lista de evidências, glossário e referências |
| Distribuição e confidencialidade | Quem recebe e restrições de uso |

### Boas práticas de redação

| Prática | Descrição |
|---|---|
| Clareza e concisão | Linguagem direta, sem jargão desnecessário; um achado por problema |
| Foco no risco | Explicar o impacto no negócio, e não apenas o desvio técnico |
| Equilíbrio | Reconhecer o que funciona bem |
| Sem surpresas | Validar os fatos com a auditada antes da emissão |
| Recomendações acionáveis | Específicas, viáveis e ligadas à causa raiz |
| Proteção da informação | Não incluir segredos, identificadores sensíveis ou dados pessoais desnecessários; classificar o relatório |

## 7. Controle de qualidade da auditoria

| Verificação | Descrição |
|---|---|
| Revisão independente | Um revisor confere papéis de trabalho, evidências e redação |
| Rastreabilidade | Cada achado remete a papéis de trabalho e a evidências |
| Consistência | Severidade e linguagem aplicadas de forma uniforme |
| Aprovação | Aprovação pelo responsável pela auditoria antes da emissão |
| Revisão pós-auditoria | Lições aprendidas e melhoria da metodologia |

## 8. Registro de achados em DuckDB (exemplo)

`achados_auditoria.csv` (fictício):

```
id,auditoria,severidade,estado,abertura,prazo,fechamento_verificado,dono,reincidente
ACH-101,AUD-2026-014,alta,aberto,2026-09-01,2026-11-30,,Identidade,nao
ACH-102,AUD-2026-014,media,fechado,2026-09-01,2026-12-15,2026-11-20,Dados,nao
ACH-103,AUD-2026-009,alta,aberto,2026-06-10,2026-09-10,,Plataforma,sim
ACH-104,AUD-2026-009,baixa,aberto,2026-06-10,2026-12-10,,Dados,nao
```

```sql
-- Achados abertos vencidos em 2026-12-01, por severidade, com a idade do atraso
SELECT severidade, count(*) AS vencidos,
       max(date_diff('day', CAST(prazo AS DATE), DATE '2026-12-01')) AS maior_atraso_dias
FROM read_csv_auto('achados_auditoria.csv')
WHERE estado = 'aberto' AND CAST(prazo AS DATE) < DATE '2026-12-01'
GROUP BY severidade
ORDER BY CASE severidade WHEN 'critica' THEN 1 WHEN 'alta' THEN 2 WHEN 'media' THEN 3 ELSE 4 END;

-- Taxa de fechamento verificado e reincidência
SELECT count(*) AS total,
       count(*) FILTER (WHERE estado = 'fechado') AS fechados,
       count(*) FILTER (WHERE reincidente = 'sim') AS reincidentes
FROM read_csv_auto('achados_auditoria.csv');
```

## 9. Exemplo prático: do achado à ação

| Etapa | Descrição |
|---|---|
| Achado | ACH-101: credenciais privilegiadas de longa duração em produção (severidade alta) |
| Resposta da gestão | Concorda; ação: federação de identidade de carga e política preventiva; dono: líder de identidade; prazo: 120 dias; marcos mensais |
| Avaliação da auditoria | Ação adequada e tratando a causa raiz; prazo coerente com a severidade |
| Acompanhamento | Verificação trimestral; reexecução do teste ao final; fechamento apenas com evidência (zero chaves privilegiadas de longa duração) |

## 10. Casos de uso corporativos

- Modelo único de achados e de relatório, com escala de severidade consistente.
- Registro central de achados de auditorias internas, externas e regulatórias.
- Relatórios trimestrais ao comitê de auditoria com envelhecimento e reincidência.

## 11. Normas e frameworks relevantes

- ISO 19011:2018 (conclusões e relatório); IIA (Normas Globais, comunicação de resultados); ISACA ITAF (relatórios)
- ISO/IEC 27007:2020; ISO/IEC 27001:2022 (não conformidades e ações corretivas)
- Pastas 16, 27 e 28 deste repositório

## 12. Checklist operacional: achados e relatório

- [ ] Achados com critério, condição, causa, efeito, recomendação e evidências, validados com a auditada
- [ ] Severidade classificada com critérios documentados e consistência entre auditorias
- [ ] Causa raiz analisada; recomendações atacam a causa
- [ ] Respostas da gestão com ação, dono, prazo e evidência de conclusão; riscos aceitos formalizados
- [ ] Relatório com resumo executivo, escopo, metodologia, resultados, conclusão e confidencialidade
- [ ] Revisão independente e aprovação antes da emissão
- [ ] Registro central de achados e relatórios periódicos ao comitê

## 13. Referências

- ISO. ISO 19011:2018.
- IIA. Normas Globais de Auditoria Interna.
- Pastas 16, 27 e 28 deste repositório.
