# Operação, Métricas, Maturidade, Modelos e Checklist

> **Objetivo pedagógico:** operar e evoluir o programa DevSecOps: manter o **ciclo de realimentação** entre produção e desenvolvimento, estruturar o **programa de campeões de segurança**, definir **métricas** de cobertura, de tempo, de risco e de experiência (junto às métricas DORA), avaliar a **maturidade** (OWASP DSOMM e SAMM), analisar dados do pipeline com DuckDB, e usar modelos (padrão mínimo por criticidade, política de critérios de bloqueio, exceções, carta de campeões e relatório) e um checklist completo.

## 1. Ciclo de realimentação

| Origem | Destino | Exemplo |
|---|---|---|
| Incidentes e quase-incidentes | Requisitos, testes, detecções e *playbooks* | Um vazamento de segredo gera uma regra de varredura, uma correção de processo e um teste |
| Testes de intrusão e equipes roxa e vermelha | Backlog, modelo de ameaças e padrões | Um achado de autorização gera um módulo padrão e um teste de abuso reutilizável |
| Vulnerabilidades em produção | Imagens-base, dependências e pipeline | Uma vulnerabilidade explorada gera atualização da imagem-base e reconstrução automática |
| Métricas do pipeline | Critérios de bloqueio e ferramentas | Alto ruído leva a ajuste de regras |
| Pesquisas com desenvolvedores | Experiência do pipeline | Tempo de espera e falsos positivos |
| Auditorias e conformidade | Evidências automáticas | Relatórios gerados pelo pipeline |
| Inteligência de ameaças | Modelagem e detecções | Nova técnica relevante gera atualização das detecções |

## 2. Programa de campeões de segurança

| Elemento | Descrição |
|---|---|
| Perfil | Pessoas das equipes de produto, com interesse em segurança, que dedicam parte do tempo à função |
| Cobertura | Um campeão por equipe (ou por conjunto de equipes), com suplente |
| Capacitação | Trilhas práticas (modelagem de ameaças leve, revisão de segurança, ferramentas do pipeline e resposta a achados), jogos e exercícios |
| Responsabilidades | Triagem inicial de achados, revisão de segurança de mudanças de risco médio, disseminação de práticas e ponte com a segurança |
| Apoio da segurança | Horários de atendimento, canal dedicado, materiais e acesso antecipado a ferramentas |
| Reconhecimento | Valorização formal (metas, avaliação e visibilidade) |
| Medição | Participação, achados tratados e melhoria dos indicadores da equipe |
| Governança | Carta do programa, comunidade de prática e revisão anual |

## 3. Métricas

### 3.1 Cobertura e adoção

| Indicador | Definição | Meta típica |
|---|---|---|
| Repositórios no modelo de pipeline padrão | Repositórios que herdam o modelo ÷ total | Acima de 90% (críticos: 100%) |
| Cobertura de verificações obrigatórias | Repositórios críticos e altos com todas as etapas obrigatórias ÷ total crítico e alto | 100% |
| Repositórios com proteção de ramo e revisão obrigatória | Conformes ÷ total | 100% |
| Artefatos de produção com SBOM, proveniência e assinatura | Conformes ÷ total | 100% |
| Equipes com campeão ativo | Equipes com campeão ÷ equipes | Acima de 90% |

### 3.2 Tempo e risco

| Indicador | Definição | Meta típica |
|---|---|---|
| Tempo médio de correção por severidade | Da detecção ao encerramento verificado | Dentro dos SLAs (pasta 15, arquivo 7) |
| Percentual de achados corrigidos no *pull request* | Corrigidos antes do *merge* ÷ total de achados novos | Crescente |
| Achados críticos que chegam à produção | Críticos detectados apenas em produção ou em testes de intrusão | Em redução |
| Segredos detectados e tempo de rotação | Contagem e tempo até a rotação | Rotação em até 24 horas |
| Idade das vulnerabilidades abertas | Mediana e percentil 90 | Em redução |
| Exceções ativas e vencidas | Contagem e idade | Vencidas: zero |
| Reincidência | Achados que reaparecem ÷ corrigidos | Abaixo de 5% |

### 3.3 Experiência e entrega

| Indicador | Definição | Meta típica |
|---|---|---|
| Tempo do pipeline de *pull request* | Mediana | Abaixo de 10 a 15 minutos |
| Falsos positivos | Achados descartados ÷ total triado | Em redução (abaixo de 15%) |
| Frequência de implantação, tempo de entrega, taxa de falhas de mudanças e tempo de recuperação (métricas DORA) | Medidas de capacidade de entrega | Estáveis ou em melhoria com a segurança embutida |
| Satisfação de desenvolvedores | Pesquisa periódica | Crescente |

Evite métricas de **vaidade** (por exemplo, número bruto de achados ou de varreduras executadas): prefira medidas de **risco, tempo e adoção**. Acompanhe as métricas de segurança **junto** com as de entrega, para garantir que a segurança **não degrade** a produtividade.

## 4. Análise com DuckDB

`achados_pipeline.csv` (fictício):

```
id,repositorio,equipe,tipo,severidade,origem,abertura,fechamento,situacao
A-101,extratos-api,Pagamentos,sca,alta,pull_request,2026-11-02,2026-11-02,fechado
A-102,extratos-api,Pagamentos,sast,critica,producao,2026-11-05,2026-11-07,fechado
A-103,relatorios,Dados,iac,alta,pull_request,2026-10-20,,aberto
A-104,portal-web,Portal,segredos,critica,pull_request,2026-11-10,2026-11-10,fechado
A-105,relatorios,Dados,sca,critica,producao,2026-09-15,,aberto
A-106,legado-conciliacao,Operacoes,sast,media,teste_intrusao,2026-08-01,,aberto
```

```sql
-- 1) Tempo médio de correção (dias) e percentual de achados corrigidos no pull request, por severidade
SELECT severidade,
       count(*) AS total,
       count(*) FILTER (WHERE situacao = 'fechado') AS fechados,
       round(avg(date_diff('day', CAST(abertura AS DATE), CAST(fechamento AS DATE))) FILTER (WHERE situacao = 'fechado'), 1) AS media_dias,
       round(100.0 * count(*) FILTER (WHERE origem = 'pull_request' AND situacao = 'fechado')
             / nullif(count(*) FILTER (WHERE origem = 'pull_request'), 0), 1) AS pct_corrigido_no_pr
FROM read_csv_auto('achados_pipeline.csv')
GROUP BY severidade
ORDER BY CASE severidade WHEN 'critica' THEN 1 WHEN 'alta' THEN 2 WHEN 'media' THEN 3 ELSE 4 END;

-- 2) Achados críticos e altos que chegaram à produção ou a testes de intrusão (escaparam do pipeline), por equipe
SELECT equipe, tipo, severidade, count(*) AS escapes
FROM read_csv_auto('achados_pipeline.csv')
WHERE origem IN ('producao', 'teste_intrusao') AND severidade IN ('critica', 'alta')
GROUP BY equipe, tipo, severidade
ORDER BY escapes DESC;

-- 3) Achados abertos vencidos (data de referência: 2026-11-27; prazos: crítica 7 dias, alta 30, média 90)
SELECT id, repositorio, equipe, severidade, abertura,
       date_diff('day', CAST(abertura AS DATE), DATE '2026-11-27') AS dias_em_aberto
FROM read_csv_auto('achados_pipeline.csv')
WHERE situacao = 'aberto'
  AND date_diff('day', CAST(abertura AS DATE), DATE '2026-11-27') >
      CASE severidade WHEN 'critica' THEN 7 WHEN 'alta' THEN 30 WHEN 'media' THEN 90 ELSE 180 END
ORDER BY dias_em_aberto DESC;
```

## 5. Modelos de maturidade

| Modelo | Descrição | Uso |
|---|---|---|
| OWASP DSOMM (DevSecOps Maturity Model) | Atividades de DevSecOps organizadas por dimensão (por exemplo, construção e implantação, cultura e organização, implementação, informação e testes) e por nível de maturidade | Planejar a evolução prática do programa, com um roteiro de atividades |
| OWASP SAMM | Modelo de garantia de software por funções de negócio (governança, projeto, implementação, verificação e operações) e níveis de maturidade | Avaliação de maturidade do ciclo de vida de desenvolvimento seguro |
| BSIMM | Estudo comparativo de práticas de organizações | Referência de mercado |
| NIST SSDF | Práticas de desenvolvimento seguro | Mapeamento a requisitos regulatórios e contratuais |

Níveis ilustrativos de evolução do programa:

| Nível | Descrição |
|---|---|
| 1 Inicial | Verificações manuais e esporádicas; pipelines heterogêneos; segurança como etapa final |
| 2 Repetível | Verificações automatizadas em parte dos repositórios; critérios de bloqueio básicos; donos nas equipes |
| 3 Definido | Via pavimentada adotada; critérios proporcionais à criticidade; pipeline protegido; indicadores de risco e de tempo |
| 4 Gerenciado | Cobertura alta e medida; modelagem de ameaças integrada; testes contínuos e validação de detecções; evidências automáticas |
| 5 Otimizado | Melhoria contínua baseada em dados; políticas adaptativas; prevenção de classes de falhas por padrão |

## 6. Modelos

### 6.1 Padrão mínimo de pipeline por criticidade

| Controle | Crítica | Alta | Média | Baixa |
|---|---|---|---|---|
| Proteção de ramo, revisão obrigatória e commits assinados | Obrigatório (2 revisores) | Obrigatório | Obrigatório | Recomendado |
| Ganchos de pré-commit e proteção contra envio de segredos | Obrigatório | Obrigatório | Obrigatório | Recomendado |
| Segredos | Bloqueio | Bloqueio | Bloqueio | Bloqueio |
| SAST | Bloqueio (alta e crítica novas) | Bloqueio (crítica nova) | Aviso | Aviso |
| SCA | Bloqueio (crítica e alta corrigíveis) | Bloqueio (crítica corrigível) | Aviso | Aviso |
| IaC | Bloqueio (críticas) | Bloqueio (críticas) | Aviso | Aviso |
| Imagem, SBOM e assinatura | Obrigatório | Obrigatório | SBOM obrigatório | Recomendado |
| DAST e testes de API | Obrigatório | Obrigatório | Recomendado | Opcional |
| Testes de abuso de requisitos de segurança | Obrigatório | Obrigatório | Recomendado | Opcional |
| Pipeline protegido (OIDC, permissões, ações fixadas e ambientes) | Obrigatório | Obrigatório | Obrigatório | Obrigatório |
| Aprovação de produção e entrega progressiva | Obrigatório | Obrigatório | Recomendado | Opcional |

### 6.2 Política de critérios de bloqueio (estrutura)

| Seção | Conteúdo |
|---|---|
| Objetivo e escopo | Repositórios e pipelines cobertos |
| Verificações obrigatórias | Por criticidade (arquivo 6.1) |
| Critérios de bloqueio e de aviso | Por verificação e severidade; regra do "novo e corrigível" |
| Introdução de novas verificações | Aviso, depois bloqueio, com prazos de comunicação |
| Exceções | Critérios, alçadas, prazos e registro |
| Tratamento do passivo | Prazos por severidade para achados existentes |
| Indicadores e relatórios | Métricas e periodicidade |
| Revisão | Frequência e responsável |

### 6.3 Formulário de exceção de pipeline

| Campo | Preenchimento |
|---|---|
| Repositório, achado e verificação afetada | |
| Justificativa técnica e de negócio | |
| Risco e controles compensatórios | |
| Alçada e aprovações | |
| Prazo de expiração e gatilhos de revisão | |
| Plano de correção | |

### 6.4 Carta do programa de campeões (estrutura)

| Seção | Conteúdo |
|---|---|
| Propósito | Difundir práticas de segurança e apoiar as equipes |
| Papéis e dedicação | Tempo esperado, suplentes e responsabilidades |
| Capacitação e recursos | Trilhas, materiais e canais |
| Reconhecimento | Metas, avaliação e visibilidade |
| Medição | Indicadores de participação e de resultado |
| Governança | Reuniões, revisão anual e saída do programa |

### 6.5 Relatório mensal (1 página)

| Seção | Conteúdo |
|---|---|
| Adoção | Repositórios no modelo padrão e cobertura de verificações obrigatórias |
| Risco | Achados críticos e altos abertos; escapes para a produção; segredos e rotação |
| Tempo | Tempo médio de correção por severidade; percentual corrigido no *pull request* |
| Pipeline | Tempo mediano, falsos positivos e exceções |
| Entrega | Métricas DORA |
| Pipeline como alvo | Alertas e achados de segurança do próprio pipeline |
| Decisões solicitadas | Recursos e aceitações |
| Próximos passos | Prioridades do mês |

## 7. Checklist de DevSecOps

**Escopo:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 7.1 Fundamentos e código

- [ ] Programa DevSecOps patrocinado, com via pavimentada, papéis e métricas
- [ ] Requisitos de segurança (ASVS), modelagem de ameaças e padrões de código seguro adotados
- [ ] Ramos protegidos, revisão obrigatória, CODEOWNERS, commits assinados e ganchos de pré-commit

### 7.2 Pipeline e entrega

- [ ] Verificações de segredos, SAST, SCA, IaC, imagem e SBOM com critérios de bloqueio proporcionais; exceções com expiração
- [ ] Pipeline protegido: OIDC, permissões mínimas, ambientes com revisores, ações fixadas, executores efêmeros e sem injeção
- [ ] IaC seguro, estado protegido, promoção de artefato único, aprovação e entrega progressiva
- [ ] Testes de abuso, DAST, testes de API e validação de controles e detecções

### 7.3 Operação e melhoria

- [ ] Ciclo de realimentação de incidentes, testes e métricas ao backlog e às políticas
- [ ] Programa de campeões ativo; capacitação contínua
- [ ] Métricas de cobertura, de tempo, de risco, de experiência e de entrega reportadas mensalmente
- [ ] Avaliação de maturidade (DSOMM ou SAMM) anual e roteiro de evolução

## 8. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem sistemas críticos sem verificações obrigatórias, com plano e prazos |
| Não conforme | Credenciais estáticas de implantação em produção, ausência de proteção de ramos em repositórios críticos, produção implantável sem aprovação, segredos expostos sem rotação, ou pipeline de sistemas críticos sem verificações obrigatórias; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 9. Exemplo prático: resultado de um ano de programa

| Indicador | Início | Após 12 meses |
|---|---|---|
| Repositórios no modelo padrão | 12% | 93% |
| Cobertura de verificações obrigatórias (críticos e altos) | 35% | 98% |
| Credenciais estáticas de implantação | 14 | 0 |
| Segredos expostos por trimestre | 6 | 0 |
| Achados corrigidos no *pull request* | 22% | 71% |
| Tempo médio de correção de críticos | 19 dias | 3 dias |
| Críticos descobertos só em produção ou em testes de intrusão | 18 | 5 |
| Tempo mediano do pipeline | 21 minutos | 9 minutos |
| Falsos positivos | 38% | 11% |
| Frequência de implantação | Semanal | Diária |
| Taxa de falhas de mudanças | 17% | 9% |
| Maturidade (escala de 1 a 5) | 1,8 | 3,7 |

## 10. Casos de uso corporativos

- Painel de DevSecOps com adoção, risco, tempo e entrega por equipe.
- Avaliação anual de maturidade com DSOMM ou SAMM e roteiro de evolução.
- Programa de campeões com reconhecimento formal e métricas.

## 11. Normas e frameworks relevantes

- NIST SP 800-218 (SSDF); NIST SP 800-55 Rev. 1 (medição); OWASP DSOMM e SAMM; BSIMM; NIST SP 800-204C
- ISO/IEC 27002:2022 (8.25 a 8.32); ISO/IEC 27004:2016; CIS Controls v8.1 (controles 16 e 7)
- Métricas DORA; SLSA; OpenSSF Scorecard

## 12. Referências

- OWASP. DevSecOps Maturity Model (dsomm.owasp.org) e SAMM (owaspsamm.org).
- DORA. Research Program (dora.dev).
- Chew, E. et al. NIST SP 800-55 Rev. 1. 2008.
- Documentação do DuckDB.
- Pastas 04, 15, 16, 17 e 27 deste repositório.
