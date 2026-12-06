# Métricas de Detecção, Resposta e Resiliência

> **Objetivo pedagógico:** medir a **detecção** (cobertura de registros e de detecções, tempos e qualidade dos alertas), a **resposta** (reconhecimento, contenção e recuperação) e a **resiliência** (RPO, RTO, exercícios e continuidade), com **definições explícitas** dos tempos, para que os números sejam comparáveis.

## 1. Definição dos tempos (padronize antes de medir)

| Métrica | Início | Fim |
|---|---|---|
| **MTTD** (tempo para detectar) | Início real da atividade maliciosa (estimado na análise) | Geração do alerta ou da detecção |
| **MTTA** (tempo para reconhecer) | Geração do alerta | Primeiro tratamento por um analista |
| **MTTC** (tempo para conter) | Geração do alerta (ou confirmação do incidente) | Contenção efetiva |
| **MTTR** (tempo para resolver ou recuperar) | Geração do alerta (ou declaração do incidente) | Recuperação completa e encerramento |

O sigla "MTTR" tem significados distintos (reparar, responder, recuperar, resolver): **defina e documente o escolhido**. Use **mediana e P90**, e separe por severidade.

## 2. Métricas de detecção

| ID | Métrica | Fórmula | Fonte | Meta típica |
|---|---|---|---|---|
| DET-001 | Cobertura de registros | Contas, assinaturas e projetos com registros de auditoria, de rede e de identidade centralizados ÷ total | Inventário e SIEM | 100% |
| DET-002 | Frescor da ingestão | Fontes críticas com atraso de ingestão abaixo de 15 minutos ÷ fontes críticas | SIEM | Acima de 99% |
| DET-003 | Cobertura do catálogo de detecções | Detecções críticas do catálogo (pastas 24 a 26, arquivo 7) implantadas e testadas ÷ catálogo | Repositório de detecções | 100% |
| DET-004 | Cobertura ATT&CK for Cloud | Técnicas priorizadas com detecção validada ÷ técnicas priorizadas | Matriz de cobertura | Crescente |
| DET-005 | MTTD (eventos de exercícios e incidentes) | Mediana em minutos ou horas | Exercícios e incidentes | Decrescente |
| DET-006 | Taxa de falsos positivos | Alertas encerrados como falsos positivos ÷ alertas triados, por detecção | SIEM e casos | Abaixo de 50% por detecção, com ajuste contínuo |
| DET-007 | Volume de alertas por analista | Alertas por analista por turno | SIEM e SOAR | Dentro da capacidade |
| DET-008 | Detecções testadas por equipe roxa | Detecções validadas por simulação no trimestre ÷ detecções críticas | Exercícios | 100% por ano |

## 3. Métricas de resposta

| ID | Métrica | Fórmula | Meta típica |
|---|---|---|---|
| RES-001 | MTTA por severidade | Mediana (alta: até 30 minutos; média: até 4 horas) | Dentro da meta |
| RES-002 | MTTC por severidade | Mediana de horas | Alta: até 4 horas |
| RES-003 | MTTR por severidade | Mediana e P90 em horas ou dias | Dentro do plano |
| RES-004 | Incidentes por causa raiz | Contagem por categoria (credencial, configuração, vulnerabilidade, terceiro e outras) | Decrescente para as causas evitáveis |
| RES-005 | Reincidência | Incidentes com a mesma causa raiz em 12 meses | Zero |
| RES-006 | Preservação de evidências | Incidentes em que as evidências foram preservadas antes da contenção destrutiva ÷ incidentes aplicáveis (pasta 23) | 100% |
| RES-007 | Automação segura | Respostas executadas por playbooks automatizados com salvaguardas ÷ elegíveis | Crescente |
| RES-008 | Prazo de comunicação regulatória | Incidentes com comunicação feita dentro do prazo ÷ incidentes com obrigação de comunicar | 100% |
| RES-009 | Ações pós-incidente concluídas | Ações de lições aprendidas concluídas no prazo ÷ ações definidas | Acima de 90% |

## 4. Métricas de resiliência

| ID | Métrica | Fórmula | Meta típica |
|---|---|---|---|
| RSL-001 | RPO atingido | Perda de dados real (tempo) nos testes ÷ RPO definido | Menor ou igual a 1 |
| RSL-002 | RTO atingido | Tempo real de recuperação nos testes ÷ RTO definido | Menor ou igual a 1 |
| RSL-003 | Sistemas críticos com plano testado | Sistemas críticos com teste de recuperação nos últimos 12 meses ÷ total de críticos | 100% |
| RSL-004 | Exercícios de resposta | Exercícios de mesa e técnicos realizados ÷ planejados | 100% |
| RSL-005 | Achados de exercícios tratados | Ações de exercícios concluídas ÷ definidas | Acima de 90% |
| RSL-006 | Recuperação sem a conta de origem | Sistemas críticos com recuperação possível a partir de conta isolada ÷ críticos | 100% |

## 5. Análise em DuckDB (exemplo)

`incidentes.csv` (fictício):

```
id,severidade,causa_raiz,inicio_estimado,alerta_em,reconhecido_em,contido_em,resolvido_em
INC-101,alta,credencial,2026-10-02 01:10,2026-10-02 03:00,2026-10-02 03:12,2026-10-02 05:30,2026-10-03 10:00
INC-102,media,configuracao,2026-10-15 09:00,2026-10-15 09:05,2026-10-15 11:00,2026-10-15 13:00,2026-10-16 09:00
INC-103,alta,vulnerabilidade,2026-11-05 22:00,2026-11-06 02:40,2026-11-06 02:55,2026-11-06 06:10,2026-11-07 12:00
```

```sql
-- MTTD, MTTA, MTTC e MTTR (medianas, em minutos) por severidade
SELECT severidade, count(*) AS incidentes,
  round(quantile_cont(date_diff('minute', CAST(inicio_estimado AS TIMESTAMP), CAST(alerta_em AS TIMESTAMP)), 0.5), 0) AS mttd_min,
  round(quantile_cont(date_diff('minute', CAST(alerta_em AS TIMESTAMP), CAST(reconhecido_em AS TIMESTAMP)), 0.5), 0) AS mtta_min,
  round(quantile_cont(date_diff('minute', CAST(alerta_em AS TIMESTAMP), CAST(contido_em AS TIMESTAMP)), 0.5), 0) AS mttc_min,
  round(quantile_cont(date_diff('minute', CAST(alerta_em AS TIMESTAMP), CAST(resolvido_em AS TIMESTAMP)), 0.5), 0) AS mttr_min
FROM read_csv_auto('incidentes.csv')
GROUP BY severidade;

-- Incidentes por causa raiz (para priorizar a prevenção)
SELECT causa_raiz, count(*) AS incidentes
FROM read_csv_auto('incidentes.csv')
GROUP BY causa_raiz
ORDER BY incidentes DESC;
```

## 6. Exemplo prático: leitura dos indicadores

| Indicador | Valor | Leitura |
|---|---|---|
| DET-001 | 96% | 4% das contas sem registros centralizados: lacuna de visibilidade |
| DET-003 | 82% | Faltam detecções críticas: priorizar as de evasão de defesas e de credenciais |
| DET-005 (alta) | Mediana de 100 minutos | Dependente de detecções; melhorar com detecções de comportamento |
| RES-001 (alta) | 13 minutos | Dentro da meta |
| RES-004 | 60% por credenciais e configuração | A prevenção (federação e políticas) tem o maior retorno |
| RSL-002 | 1,4 | RTO real 40% acima do definido: revisar a arquitetura de recuperação |
| Decisão | Fechar as lacunas de registros, implantar as detecções faltantes e corrigir o RTO dos sistemas críticos | |

## 7. Casos de uso corporativos

- Relatório trimestral de detecção e resposta, com tempos por severidade e causas raiz.
- Matriz de cobertura ATT&CK for Cloud, atualizada a cada exercício.
- Testes de recuperação com RPO e RTO medidos e reportados ao comitê.

## 8. Normas e frameworks relevantes

- NIST SP 800-61 Rev. 3 e NIST CSF 2.0 (DE e RS e RC); ISO/IEC 27035; ISO/IEC 27002:2022 (5.24 a 5.28, 8.15 e 8.16)
- MITRE ATT&CK for Cloud; CIS Controls v8 (controles 8, 13 e 17); ISO 22301
- LGPD (art. 48); pastas 13, 22 e 23 deste repositório

## 9. Checklist operacional: detecção, resposta e resiliência

- [ ] Definições de MTTD, MTTA, MTTC e MTTR documentadas e aplicadas igualmente
- [ ] Cobertura de registros, frescor da ingestão e cobertura do catálogo de detecções medidos
- [ ] Tempos por severidade com mediana e P90; causas raiz e reincidência acompanhadas
- [ ] Evidências preservadas e prazos regulatórios cumpridos
- [ ] RPO e RTO testados e comparados às metas; recuperação a partir de conta isolada
- [ ] Exercícios realizados e ações concluídas
- [ ] Revisão trimestral das metas e das detecções

## 10. Referências

- NIST. SP 800-61 Rev. 3; Cybersecurity Framework 2.0.
- MITRE. ATT&CK for Cloud.
- Pastas 13, 22 e 23 deste repositório.
