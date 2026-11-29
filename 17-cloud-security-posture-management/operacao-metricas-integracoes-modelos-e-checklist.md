# Operação, Métricas, Integrações, Modelos e Checklist

> **Objetivo pedagógico:** operar o programa de gestão de postura no dia a dia: definir o modelo operacional (papéis, triagem e roteamento por dono), integrar a ferramenta a tíquetes, ao SIEM, ao registro de riscos, ao pipeline e às auditorias, definir indicadores de cobertura, de conformidade, de tempo e de eficácia, calcular tendências com DuckDB, escolher plataformas com critérios claros, e usar modelos (política, onboarding de contas, exceções e relatório mensal) e um checklist completo.

## 1. Modelo operacional

| Papel | Responsabilidade |
|---|---|
| Patrocinador (CISO ou diretoria) | Aprova o programa, as prioridades e as aceitações de risco de alto nível |
| Equipe de postura (segurança em nuvem) | Mantém a ferramenta, as políticas e os indicadores; faz a triagem e a priorização |
| Equipe de plataforma (engenharia de nuvem) | Mantém módulos de IaC, barreiras preventivas e remediações automáticas |
| Donos de ativos (equipes de produto) | Corrigem os desvios de seus recursos nos prazos |
| Gestão de riscos (2ª linha) | Integra os desvios críticos ao registro de riscos e acompanha as aceitações |
| SOC | Trata alterações suspeitas e deriva que indicam incidentes |
| Auditoria interna (3ª linha) | Verifica a eficácia do programa de forma independente |

### Fluxo diário

```mermaid
flowchart TD
    A["Novos desvios e alterações (varredura e eventos)"] --> B["Triagem automática: severidade, contexto, dono e duplicatas"]
    B --> C{"Prioridade P0 ou P1?"}
    C -- "Sim" --> D["Alerta imediato ao dono e ao canal de segurança; avaliação de incidente se indicar comprometimento"]
    C -- "Não" --> E["Tíquete na fila do dono, com prazo conforme o SLA"]
    D --> F["Correção, mitigação ou exceção"]
    E --> F
    F --> G["Verificação automática pela próxima avaliação"]
    G --> H{"Resolvido?"}
    H -- "Sim" --> I["Encerrar e atualizar os indicadores"]
    H -- "Não" --> J["Escalar conforme o SLA"]
    I --> K["Análise periódica de causas raiz: corrigir módulos, políticas e processos"]
    J --> K
```

| Prática | Descrição |
|---|---|
| Roteamento por dono | Etiquetas e inventário direcionam os desvios às equipes; ativos sem dono vão para uma fila de atribuição com prazo |
| Fila curta e acionável | Cada equipe recebe uma lista priorizada, não o inventário bruto |
| SLAs e escalonamento | Prazos por prioridade, com avisos a 50%, 80% e 100% (alinhados às pastas 15 e 16) |
| Reuniões periódicas | Revisão semanal da fila crítica e mensal dos indicadores e das causas raiz |
| Comunicação | Painéis por equipe, relatórios mensais à liderança e comunicados de novas políticas |
| Exceções | Registro único com alçada, prazo e revisão (arquivo 3) |
| Capacitação | Orientação às equipes sobre módulos seguros, correções comuns e uso da ferramenta |

## 2. Integrações

| Integração | Finalidade |
|---|---|
| Gestão de tíquetes | Abertura, atribuição, acompanhamento e encerramento automáticos de desvios |
| SIEM e SOAR (pasta 13) | Alertas de alterações críticas e correlação com atividade suspeita |
| Resposta a incidentes (pasta 22) | Desvios que indicam comprometimento (por exemplo, trilha desabilitada ou papel alterado) acionam o processo |
| Registro de riscos (pasta 04) | Desvios críticos e sistêmicos geram ou atualizam riscos |
| Pipeline de entrega (pasta 21) | Verificação de IaC e de políticas antes da implantação; bloqueio por critérios |
| Gestão de vulnerabilidades (pasta 15) | Contexto de vulnerabilidades para a priorização |
| Gestão de identidades (pasta 06) | Revisões de acesso a partir de achados de CIEM |
| Avaliações e auditorias (pastas 16 e 29) | Evidências contínuas e verificação independente |
| Inventário e CMDB (pasta 15, arquivo 2) | Donos, criticidade e relações |
| Painéis de métricas (pasta 27) | Indicadores consolidados |

## 3. Indicadores

| Família | Indicador | Definição | Meta típica |
|---|---|---|---|
| Cobertura | Contas integradas | Contas monitoradas ÷ contas esperadas (lista do processo de criação de contas) | 100% |
| Cobertura | Cobertura de padrões | Controles da linha de base com verificação automatizada ÷ controles da linha de base | Acima de 85% |
| Cobertura | Recursos sem dono | Recursos sem etiqueta de dono ÷ total | Abaixo de 2% |
| Postura | Conformidade com a linha de base | Verificações aprovadas ÷ verificações totais, por padrão, conta e equipe | Acima de 95% em produção |
| Postura | Desvios críticos e altos abertos | Contagem por prioridade | P0 zero; P1 próximo de zero |
| Postura | Combinações tóxicas abertas | Contagem de caminhos até ativos críticos | Zero |
| Tempo | Tempo médio de correção por prioridade | Da detecção ao encerramento verificado | Dentro do SLA |
| Tempo | Percentual dentro do SLA | Desvios corrigidos no prazo ÷ total | Acima de 95% |
| Prevenção | Percentual prevenido | Violações impedidas por política preventiva ou por pipeline ÷ total de violações | Crescente |
| Prevenção | Percentual corrigido por automação | Correções automáticas seguras ÷ total corrigido | Crescente (em ações seguras) |
| Deriva | Taxa de deriva | Recursos com alteração fora do pipeline ÷ recursos gerenciados por IaC | Em redução |
| Governança | Exceções ativas e vencidas | Contagem e idade | Vencidas: zero |
| Eficácia | Recorrência | Desvios que reaparecem após encerrados ÷ encerrados | Abaixo de 5% |
| Eficácia | Incidentes por má configuração | Contagem | Zero |
| Qualidade | Falsos positivos | Alertas descartados por falso positivo ÷ alertas triados | Em redução |

Evite métricas de **vaidade** (por exemplo, o número bruto de alertas fechados): prefira indicadores de **risco, tempo de exposição e prevenção**.

## 4. Análise de tendência com DuckDB

`postura_historico.csv` (fictício):

```
data,conta,equipe,verificacoes,aprovadas,criticos_abertos
2026-08-31,conta-prod-01,Pagamentos,420,300,9
2026-09-30,conta-prod-01,Pagamentos,420,338,6
2026-10-31,conta-prod-01,Pagamentos,430,396,2
2026-11-27,conta-prod-01,Pagamentos,430,412,0
2026-08-31,conta-prod-02,Dados,380,266,12
2026-09-30,conta-prod-02,Dados,380,304,8
2026-10-31,conta-prod-02,Dados,390,350,3
2026-11-27,conta-prod-02,Dados,390,366,1
```

```sql
-- Conformidade por mês e por conta, com a variação em relação ao mês anterior
WITH base AS (
  SELECT CAST(data AS DATE) AS data, conta, equipe, verificacoes, aprovadas, criticos_abertos,
         round(100.0 * aprovadas / verificacoes, 1) AS pct_conforme
  FROM read_csv_auto('postura_historico.csv')
)
SELECT data, conta, equipe, pct_conforme, criticos_abertos,
       round(pct_conforme - lag(pct_conforme) OVER (PARTITION BY conta ORDER BY data), 1) AS variacao_pontos
FROM base
ORDER BY conta, data;

-- Contas abaixo da meta de 95% de conformidade na última medição
SELECT conta, equipe, max(CAST(data AS DATE)) AS ultima_medicao
FROM read_csv_auto('postura_historico.csv')
GROUP BY conta, equipe
HAVING min(round(100.0 * aprovadas / verificacoes, 1)) FILTER (WHERE CAST(data AS DATE) = DATE '2026-11-27') < 95;
```

A meta de 95% e a data de referência são exemplos: use as da sua política.

## 5. Critérios para escolher uma plataforma de postura

| Critério | Perguntas |
|---|---|
| Cobertura | Provedores, serviços, SaaS, Kubernetes e dados que o seu ambiente usa |
| Qualidade da avaliação | Padrões e regras atualizados; taxa de falsos positivos; regras personalizáveis |
| Contexto e priorização | Grafo, caminhos de ataque, exposição, identidades, dados e vulnerabilidades |
| Prevenção e remediação | Integração com IaC, políticas preventivas e automação segura |
| Integrações | Tíquetes, SIEM, pipelines, CMDB e registro de riscos |
| Operação e escala | Tempo de integração de contas, limites de APIs, latência de detecção de deriva |
| Segurança do fornecedor | Privilégios exigidos, tratamento de dados, certificações, residência de dados e plano de saída (pasta 16, arquivo 6) |
| Custo total | Licenciamento por escopo, custos de coleta nas contas e esforço operacional |
| Relatórios de conformidade | Padrões suportados e evidências para auditoria |
| Prova de conceito | Teste em contas reais com critérios de sucesso definidos |

## 6. Modelos

### 6.1 Política de gestão de postura (estrutura)

| Seção | Conteúdo |
|---|---|
| Objetivo e escopo | Contas, provedores, SaaS, Kubernetes e dados cobertos |
| Papéis e responsabilidades | Segurança, plataforma, equipes de produto, riscos e auditoria |
| Padrões e linha de base | Padrões adotados e mapeamento aos controles da organização |
| Coleta e acesso | Papéis de somente leitura, integração por organização e proteção da ferramenta |
| Priorização | Modelo de contexto, prioridades e prazos |
| Prevenção e remediação | Hierarquia, critérios de automação e aprovações |
| Deriva | Detecção, tratamento e responsabilidades |
| Exceções | Critérios, alçadas, prazos e registro |
| Indicadores e relatórios | Métricas, periodicidade e destinatários |
| Revisão | Frequência e responsável |

### 6.2 Lista de integração (onboarding) de uma nova conta

| Item | Verificação |
|---|---|
| Conta criada pelo processo padrão, dentro da organização | |
| Estrutura de etiquetas obrigatórias (dono, ambiente, criticidade e classificação) | |
| Papel de coleta de somente leitura e integração com a ferramenta de postura | |
| Políticas organizacionais e barreiras preventivas aplicáveis | |
| Trilhas de auditoria e registros enviados à conta central | |
| Serviços nativos de segurança habilitados | |
| Linha de base de rede, de identidade e de criptografia aplicada por módulo de IaC | |
| Dono atribuído e canal de comunicação definido | |
| Primeira avaliação executada e desvios tratados | |

### 6.3 Formulário de exceção de postura

| Campo | Preenchimento |
|---|---|
| ID, recurso e controle afetado | |
| Justificativa de negócio e risco | |
| Controles compensatórios (verificados) | |
| Dono, alçada e aprovações | |
| Prazo de expiração e gatilhos de revisão | |
| Plano de adequação | |

### 6.4 Relatório mensal (1 página)

| Seção | Conteúdo |
|---|---|
| Panorama | Cobertura de contas; conformidade por padrão; tendência |
| Risco | Desvios P0 e P1; combinações tóxicas; contas e equipes abaixo da meta |
| Tempo | Tempo médio de correção e percentual dentro do SLA |
| Prevenção | Violações impedidas; percentual corrigido por automação; deriva |
| Exceções | Novas, ativas e vencidas |
| Eventos | Incidentes ou quase-incidentes por má configuração |
| Decisões solicitadas | Recursos, prioridades e aceitações |
| Próximos passos | Prioridades do mês |

## 7. Checklist de gestão de postura de segurança em nuvem

**Escopo:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 7.1 Estrutura

- [ ] Política aprovada, com escopo, papéis, padrões e indicadores
- [ ] Integração por organização e conciliação diária de contas esperadas versus monitoradas
- [ ] Papéis de coleta de somente leitura; ferramenta de postura protegida e avaliada como fornecedor

### 7.2 Operação

- [ ] Políticas como código versionadas, testadas e implantadas por etapas
- [ ] Priorização por contexto, caminhos de ataque e combinações tóxicas, com prioridade e motivo registrados
- [ ] Barreiras preventivas, correção na origem e remediação automática segura, com aprovação para ações de impacto
- [ ] Detecção e tratamento de deriva; recursos sem origem em IaC monitorados
- [ ] Extensões (CIEM, DSPM, KSPM e SSPM) cobrindo os riscos relevantes

### 7.3 Governança

- [ ] SLAs, escalonamento e roteamento por dono
- [ ] Exceções com alçada, controles compensatórios, prazo e registro único
- [ ] Integrações com tíquetes, SIEM, resposta a incidentes, registro de riscos e pipeline
- [ ] Indicadores reportados mensalmente e programa revisado anualmente

## 8. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem desvios P0 ou P1 vencidos, com plano de ação e prazos |
| Não conforme | Contas de produção sem cobertura, desvios P0 ou P1 vencidos sem exceção, ferramenta de postura sem proteção adequada, ou ausência de barreiras preventivas em controles críticos; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 9. Exemplo prático: resultado de um ano de programa

| Indicador | Início | Após 12 meses |
|---|---|---|
| Contas integradas | 81% | 100% |
| Conformidade com a linha de base em produção | 61% | 96% |
| Desvios críticos e altos abertos | 410 | 12 |
| Combinações tóxicas abertas | 23 | 0 |
| Tempo médio de correção de P0 e P1 | 17 dias | 3 dias |
| Percentual dentro do SLA | 38% | 96% |
| Violações impedidas por prevenção | 0% | 71% |
| Recursos sem dono | 22% | 1% |
| Taxa de deriva | 14% | 3% |
| Incidentes por má configuração | 4 | 0 |

## 10. Casos de uso corporativos

- Painel de postura por conta, por equipe e por padrão, com tendência e metas.
- Relatório mensal ao comitê de riscos e evidências contínuas para auditorias.
- Seleção e avaliação periódica da plataforma de postura.

## 11. Normas e frameworks relevantes

- NIST SP 800-137 (monitoramento contínuo); NIST SP 800-55 Rev. 1 (medição); ISO/IEC 27004:2016; NIST SP 800-53 Rev. 5 (CA-7 e CM-2)
- ISO/IEC 27002:2022 (8.9); CIS Controls v8.1 (controle 4); CSA CCM v4 (IVS e AAC)
- Normas setoriais aplicáveis (por exemplo, Resolução CMN 4.893/2021)

## 12. Referências

- Dempsey, K. et al. NIST SP 800-137. 2011.
- Chew, E. et al. NIST SP 800-55 Rev. 1. 2008.
- Documentação do DuckDB.
- Pastas 04, 13, 15, 16, 21, 22 e 27 deste repositório.
