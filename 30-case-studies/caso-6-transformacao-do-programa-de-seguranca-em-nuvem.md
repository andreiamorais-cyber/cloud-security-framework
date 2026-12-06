# Caso 6: Transformação do Programa de Segurança em Nuvem

> **Objetivo pedagógico:** analisar a **transformação de um programa de segurança em nuvem em 24 meses**, integrando diagnóstico, roadmap, governança, métricas e auditoria (pastas 27 a 29), com as dificuldades reais de capacidade, adoção e priorização.

> **Caso fictício.** Organizações, números e eventos foram inventados para treinamento.

## 1. Resumo

O **Grupo Cobalto**, conglomerado de serviços financeiros e de varejo com operações em Azure, AWS e Google Cloud, tinha 3 incidentes por credenciais e por configuração em 12 meses. Um diagnóstico de maturidade, um roadmap em 4 ondas, métricas como código e auditorias internas levaram a uma redução relevante do risco em 24 meses.

## 2. Contexto inicial

| Item | Descrição |
|---|---|
| Estrutura | 48 contas AWS, 14 assinaturas Azure e 120 projetos GCP, parte fora do processo padrão |
| Equipes | Plataforma de 9 pessoas, segurança em nuvem de 4 e SOC terceirizado |
| Incidentes | 3 em 12 meses (credenciais de longa duração e exposição de dados) |
| Pressões | Regulação setorial, auditorias de clientes e metas de crescimento |
| Dados de segurança | Planilhas manuais, definições diferentes por equipe, sem cobertura confiável |

## 3. Linha do tempo do programa

```mermaid
flowchart LR
    A["Mês 0 a 2: diagnóstico, inventário e patrocínio"] --> B["Mês 2 a 6: onda 1, ganhos rápidos e fundação"]
    B --> C["Mês 6 a 12: onda 2, prevenção, identidade e dados"]
    C --> D["Mês 12 a 18: onda 3, automação e resiliência"]
    D --> E["Mês 18 a 24: onda 4, otimização e auditoria contínua"]
```

| Onda | Entregas principais |
|---|---|
| Diagnóstico (mês 0 a 2) | Inventário reconciliado; perfil atual e alvo (NIST CSF 2.0); 31 lacunas; business case aprovado (R$ 3,2 milhões em 24 meses) |
| 1 (mês 2 a 6) | MFA resistente a phishing para administradores; registros imutáveis em todas as contas; bloqueio de acesso público; métricas básicas |
| 2 (mês 6 a 12) | Políticas preventivas por organização (em modo de teste e depois impostas); eliminação de chaves privilegiadas; detecção e postura em todas as contas; acesso privado a dados |
| 3 (mês 12 a 18) | IaC como caminho único e pipelines federados; backups imutáveis e testes de recuperação; playbooks; catálogo de detecções validado |
| 4 (mês 18 a 24) | Métricas como código; testes contínuos; quantificação de risco; auditoria contínua |

## 4. Governança e adoção

| Elemento | Prática |
|---|---|
| Patrocínio | Diretor de tecnologia, com apresentação trimestral ao comitê de riscos |
| Comitê diretor mensal | Decisões sobre prioridades, riscos aceitos (14 registrados) e orçamento |
| Modelo operacional | Híbrido: segurança define padrões, plataforma implementa, produto adota; 24 campeões em 12 equipes |
| Gestão de mudança | Políticas em modo de teste por 6 semanas, módulos prontos, comunicação e exceções por tags com prazo |
| Capacidade | Limite de trabalho em andamento; parceiro contratado para a migração de credenciais |

## 5. Dificuldades enfrentadas

| Dificuldade | Resposta |
|---|---|
| Resistência a controles preventivos | Modo de teste, módulos que facilitam o caminho seguro e comunicação |
| Capacidade limitada da plataforma | Priorização por risco, parceiro externo e adiamento formal da automação avançada |
| Contas fora do processo padrão | Reconciliação com o faturamento e política de criação de contas por processo |
| Atraso de 5 semanas na onda 2 | Replanejamento, com riscos aceitos registrados e aprovados |
| Métricas inconsistentes | Glossário, fichas e métricas como código; validação de definições no pipeline |
| Incidente na onda 2 (credenciais) | Replanejamento extraordinário: antecipação da eliminação de chaves privilegiadas |

## 6. Métricas antes e depois

| Indicador (pasta 27) | Início | Mês 12 | Mês 24 |
|---|---|---|---|
| GOV-001 Cobertura da estrutura de governança | 62% | 94% | 100% |
| IDN-002 Administradores com MFA resistente a phishing | 20% | 100% | 100% |
| IDN-003 Atribuições privilegiadas permanentes em produção | 26 | 4 | 0 |
| IDN-005 Credenciais de longa duração com privilégio | 67 | 9 | 0 |
| DAT-001 Recursos de dados expostos | 31 | 0 | 0 |
| DET-001 Cobertura de registros e detecção | 40% | 96% | 100% |
| CNF-001 Conformidade com benchmarks | 52% | 82% | 92% |
| RES-001 MTTA de incidentes de alta severidade | 4 horas | 40 minutos | 12 minutos |
| RSL-003 Sistemas críticos com recuperação testada | 10% | 55% | 100% |
| Incidentes por credenciais ou configuração (por ano) | 3 | 1 | 0 |

### Análise de tendência em DuckDB (dados sintéticos)

`indicadores_mensais.csv` (fictício):

```
mes,indicador,valor
2026-01,IDN-005,67
2026-07,IDN-005,31
2026-12,IDN-005,9
2027-06,IDN-005,3
2027-12,IDN-005,0
2026-01,DET-001,40
2026-07,DET-001,78
2026-12,DET-001,96
2027-12,DET-001,100
```

```sql
-- Variação de cada indicador entre a primeira e a última medição
WITH ordenado AS (
  SELECT indicador, mes, valor,
         first_value(valor) OVER (PARTITION BY indicador ORDER BY mes) AS inicial,
         last_value(valor)  OVER (PARTITION BY indicador ORDER BY mes
                                  ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS final
  FROM read_csv_auto('indicadores_mensais.csv')
)
SELECT DISTINCT indicador, inicial, final, (final - inicial) AS variacao
FROM ordenado
ORDER BY indicador;
```

## 7. Auditorias e auditoria contínua

| Atividade | Resultado |
|---|---|
| Auditoria interna de identidade (mês 9) | 11 achados; 3 de severidade alta; fechamento verificado por reexecução em 120 dias |
| Auditoria externa de certificação (mês 16) | Sem não conformidades maiores; 4 observações |
| Testes contínuos (a partir do mês 18) | 12 testes automatizados (MFA, credenciais, exposição, registros, exceções e restaurações); tempo de auditoria de identidade reduzido em 60% |
| Reincidência de achados | Zero em 12 meses |

## 8. Resultados (fictícios)

| Dimensão | Resultado |
|---|---|
| Incidentes por credenciais ou por configuração | De 3 por ano para 0 nos últimos 12 meses |
| Investimento | R$ 3,1 milhões em 24 meses (dentro do orçamento aprovado) |
| Tempo para criar um ambiente conforme | De semanas para 2 dias |
| Relatório mensal de segurança | De 11 dias úteis para 1 dia |
| Confiança do conselho e de auditores | Relatórios trimestrais com KRIs e decisões registradas |

## 9. Causas do sucesso

| Fator | Descrição |
|---|---|
| Diagnóstico com evidências | Priorização por risco, e não por opinião |
| Fundação antes da automação | Inventário, identidade e registros primeiro |
| Governança e patrocínio | Decisões e riscos aceitos registrados |
| Caminho pavimentado | Módulos e modo de teste reduziram a resistência |
| Métricas como código | Números confiáveis e comparáveis |
| Auditoria independente e contínua | Verificação do que a gestão reportava |
| Replanejamento | Resposta a incidentes e a atrasos sem perder o rumo |

## 10. Lições

- Um programa eficaz combina **diagnóstico, roadmap, governança, métricas e auditoria** em um ciclo contínuo.
- **Capacidade e adoção** limitam o ritmo: planeje com realismo e invista no caminho seguro.
- **Medir cobertura** antes de conformidade evita falsa confiança.
- **Riscos aceitos** registrados e revisados são parte de uma gestão madura, e não uma falha.

## 11. Perguntas para discussão

1. Que decisões do comitê foram mais críticas para o sucesso? Que alternativas existiam?
2. Como o Grupo Cobalto deveria ter priorizado se o orçamento fosse 30% menor?
3. Que indicadores você apresentaria ao conselho no mês 12, e quais decisões pediria?
4. Como manter o ritmo após o fim do programa, evitando regressão?
5. Que riscos novos surgiriam com a adoção de cargas de IA e de novos provedores?

## 12. Normas e frameworks relevantes

- NIST CSF 2.0; ISO/IEC 27001:2022; ISO/IEC 27004:2016; ISO 31000:2018; COBIT 2019; CIS Controls v8
- IIA (Normas Globais); regulação setorial brasileira (confirmar); pastas 03, 04, 12, 24 a 29 deste repositório
