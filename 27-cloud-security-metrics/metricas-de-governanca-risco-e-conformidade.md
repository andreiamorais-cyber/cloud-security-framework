# Métricas de Governança, Risco e Conformidade

> **Objetivo pedagógico:** medir a **governança** da nuvem (cobertura da estrutura de contas e das políticas, exceções e propriedade), o **risco** (registro de riscos, KRIs e quantificação) e a **conformidade** (aderência a benchmarks, achados de auditoria e obrigações regulatórias), com fórmulas, fontes, metas e interpretação.

## 1. Métricas de governança

| ID | Métrica | Fórmula | Fonte | Meta típica |
|---|---|---|---|---|
| GOV-001 | Cobertura da estrutura de governança | Contas, assinaturas e projetos dentro da hierarquia com políticas herdadas ÷ total | Organizations, grupos de gerenciamento e pastas | 100% |
| GOV-002 | Cobertura da linha de base de políticas preventivas | Contas com a linha de base de SCPs, Azure Policy ou restrições organizacionais ÷ total | Inventário e políticas | 100% |
| GOV-003 | Recursos com dono e classificação | Recursos com etiquetas de dono e de classificação ÷ total | Inventário de recursos | Acima de 98% |
| GOV-004 | Exceções de políticas ativas e vencidas | Contagem de isenções ativas; contagem de vencidas | Registro de exceções | Vencidas: zero |
| GOV-005 | Idade média das exceções | Média de dias desde a aprovação | Registro de exceções | Abaixo de 180 dias |
| GOV-006 | Implantações por IaC | Recursos criados por pipeline ÷ total criado no período | Registros de auditoria e pipelines | Acima de 80% |
| GOV-007 | Deriva de configuração | Recursos que divergem da IaC ÷ recursos gerenciados | Detecção de deriva | Abaixo de 2% |
| GOV-008 | Tempo para criar um ambiente conforme | Dias entre a solicitação e a entrega com a linha de base | Processo de criação de contas | Abaixo de 2 dias |

**Interpretação:** GOV-001 e GOV-002 são **cobertura**: se abaixo de 100%, os demais percentuais não representam o ambiente inteiro. Exceções sem prazo e sem dono indicam perda de controle.

## 2. Métricas de conformidade

| ID | Métrica | Fórmula | Fonte | Meta típica |
|---|---|---|---|---|
| CNF-001 | Conformidade com o benchmark (CIS, FSBP ou MCSB) | Controles aprovados ÷ controles avaliados, por conta e por provedor | CSPM e Security Hub, Defender for Cloud e SCC | Acima de 90% |
| CNF-002 | Controles críticos reprovados | Contagem de reprovações de severidade crítica e alta | CSPM | Zero além do prazo |
| CNF-003 | Idade dos achados de conformidade | Mediana e P90 de dias abertos, por severidade | CSPM e fila de tratamento | Dentro do SLA |
| CNF-004 | Cobertura de avaliações | Contas com avaliação contínua ativa ÷ total | Configuração dos serviços de postura | 100% |
| CNF-005 | Evidências coletadas automaticamente | Controles do SGSI com evidência automática ÷ controles aplicáveis | Audit Manager, scripts de coleta | Crescente |
| CNF-006 | Achados de auditoria abertos | Contagem por severidade e por origem (interna, externa e regulatória) | Registro de auditoria | Zero vencidos |
| CNF-007 | Prazo médio de tratamento de achados de auditoria | Média de dias entre a abertura e o encerramento verificado | Registro de auditoria | Dentro do plano |
| CNF-008 | Avaliações de terceiros (SaaS e provedores) concluídas | Fornecedores críticos com avaliação válida ÷ total de críticos | Gestão de terceiros | 100% |

Conformidade com um benchmark **não equivale** a segurança: mede aderência a controles. Combine com métricas de **eficácia** (detecção, resposta e incidentes).

## 3. Métricas de risco e KRIs

| ID | Indicador | Definição | Limiares ilustrativos |
|---|---|---|---|
| RSK-001 | Riscos de nuvem no registro acima do apetite | Contagem de riscos com severidade acima do limite aprovado | Verde: 0; amarelo: 1 a 3; vermelho: acima de 3 |
| RSK-002 | Caminhos de ataque a ativos críticos | Caminhos ou combinações tóxicas que levam a dados ou a identidades críticas (CSPM) | Verde: 0; vermelho: qualquer um sem plano |
| RSK-003 | Dados críticos expostos | Recursos de dados classificados como restritos com exposição pública ou externa | Verde: 0; vermelho: qualquer |
| RSK-004 | Dias desde o último teste de restauração | Dias desde a última restauração bem-sucedida, por sistema crítico | Verde: até 90; amarelo: 91 a 180; vermelho: mais de 180 |
| RSK-005 | Concentração em um único provedor ou região | Percentual de cargas críticas em um único provedor ou região, sem plano de recuperação | Conforme o apetite de risco |
| RSK-006 | Fornecedores críticos sem avaliação válida | Contagem | Zero |
| RSK-007 | Incidentes com impacto em dados pessoais | Contagem por trimestre, com causa raiz | Tendência decrescente |
| RSK-008 | Exposição financeira estimada (opcional) | Perda anual esperada por cenário (por exemplo, pela metodologia Open FAIR) | Conforme o apetite de risco em valor |

### Quantificação de risco (visão geral)

| Elemento (Open FAIR) | Descrição |
|---|---|
| Frequência de perdas | Quantas vezes por ano um cenário deve ocorrer (frequência de ameaça e vulnerabilidade) |
| Magnitude de perdas | Perdas primárias e secundárias (resposta, multas, interrupção e reputação) |
| Resultado | Distribuição de perdas anuais esperadas, comparada à tolerância financeira |
| Cuidados | Premissas explícitas, faixas e não números únicos; revisão por especialistas; usar para **priorizar**, e não como previsão exata |

## 4. Obrigações regulatórias (exemplos do contexto brasileiro)

| Obrigação | Indicador sugerido |
|---|---|
| LGPD: comunicação de incidentes (art. 48) e regulamentação da ANPD | Percentual de incidentes com dados pessoais comunicados dentro do prazo regulatório (confirmar o prazo vigente, por exemplo, na Res. CD/ANPD 15/2024) |
| Resolução CMN 4.893/2021 e Resolução BCB 85/2021 (instituições reguladas) | Relatórios, planos de resposta e contratos de nuvem dentro dos requisitos; incidentes relevantes comunicados no prazo |
| Contratos e certificações | Percentual de controles com evidência válida para as certificações vigentes (por exemplo, ISO/IEC 27001 e PCI DSS) |

Confirme os textos e os prazos vigentes com o jurídico e o encarregado de dados.

## 5. Análise em DuckDB (exemplo)

`achados_conformidade.csv` (fictício):

```
provedor,conta,controle,severidade,estado,aberto_em,fechado_em,dono
aws,prod-pagamentos,S3.1,alta,FAILED,2026-10-01,,Pagamentos
aws,prod-dados,RDS.3,alta,PASSED,2026-09-10,2026-09-20,Dados
azure,sub-prod,StorageNet,alta,FAILED,2026-09-05,,Plataforma
gcp,prod-api,SA_KEY,media,FAILED,2026-06-01,,Plataforma
gcp,prod-api,PUBLIC_BUCKET,alta,PASSED,2026-10-10,2026-10-15,Dados
```

```sql
-- Conformidade por provedor (aprovados ÷ avaliados) e achados reprovados
SELECT provedor,
       count(*) AS avaliados,
       count(*) FILTER (WHERE estado = 'PASSED') AS aprovados,
       round(100.0 * count(*) FILTER (WHERE estado = 'PASSED') / count(*), 1) AS conformidade_pct
FROM read_csv_auto('achados_conformidade.csv')
GROUP BY provedor
ORDER BY conformidade_pct;

-- Idade dos achados em aberto, por severidade (mediana e P90)
SELECT severidade,
       count(*) AS em_aberto,
       round(quantile_cont(date_diff('day', CAST(aberto_em AS DATE), DATE '2026-11-30'), 0.5), 1) AS mediana_dias,
       round(quantile_cont(date_diff('day', CAST(aberto_em AS DATE), DATE '2026-11-30'), 0.9), 1) AS p90_dias
FROM read_csv_auto('achados_conformidade.csv')
WHERE estado = 'FAILED'
GROUP BY severidade;
```

## 6. Exemplo prático: leitura de um painel de conformidade

| Indicador | Valor | Leitura |
|---|---|---|
| GOV-001 (cobertura da hierarquia) | 91% | Há 9% de contas fora da estrutura: os demais números não cobrem o ambiente inteiro |
| CNF-001 (conformidade) | 94% | Bom, mas medido sobre 91% do ambiente; a cobertura precisa subir primeiro |
| CNF-003 (P90 de achados críticos) | 38 dias | A mediana é boa (6 dias), mas a cauda mostra itens antigos: tratar as exceções |
| GOV-004 (exceções vencidas) | 14 | Processo de revisão falhando; ação do comitê |
| Decisão | Priorizar a integração das contas restantes, tratar as exceções vencidas e revisar o SLA de criticidade | |

## 7. Casos de uso corporativos

- Relatório mensal de governança e conformidade por provedor, com cobertura e tendência.
- Registro de exceções com prazo e dono, revisado pelo comitê.
- Integração de KRIs ao registro de riscos corporativo.

## 8. Normas e frameworks relevantes

- ISO/IEC 27001:2022 (9.1 e 9.3); ISO/IEC 27005:2022; ISO 31000:2018; NIST CSF 2.0 (Govern); NIST SP 800-55
- COBIT 2019; Open FAIR; CIS Controls v8
- LGPD; Resolução CMN 4.893/2021; Resolução BCB 85/2021

## 9. Checklist operacional: governança, risco e conformidade

- [ ] Cobertura da estrutura de governança e de políticas medida e reportada
- [ ] Conformidade por benchmark, com cobertura de avaliações e envelhecimento dos achados
- [ ] Exceções com dono, prazo e revisão; vencidas tratadas
- [ ] KRIs definidos e ligados ao apetite de risco; limiares aprovados
- [ ] Obrigações regulatórias com indicadores de prazo e de evidência
- [ ] Avaliações de terceiros críticos atualizadas
- [ ] Revisão trimestral dos limiares e das metas

## 10. Referências

- ISO/IEC. ISO/IEC 27001:2022; ISO/IEC 27004:2016; ISO 31000:2018.
- The Open Group. Open FAIR.
- Pastas 03, 04, 11 e 29 deste repositório.
