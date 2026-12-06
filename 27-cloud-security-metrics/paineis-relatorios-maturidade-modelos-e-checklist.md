# Painéis, Relatórios, Maturidade, Modelos e Checklist

> **Objetivo pedagógico:** construir **painéis e relatórios por público** (conselho, CISO e engenharia), comunicar o risco com **tendência, contexto e decisões**, avaliar a **maturidade** do programa de segurança em nuvem por domínio, e usar **modelos** (relatório mensal, relatório ao conselho e cartão de KRI) e um **checklist** completo do programa de métricas.

## 1. Painéis por público

```mermaid
flowchart TD
    A["Conselho e comitê de riscos: 5 a 10 KRIs, tendência trimestral e decisões necessárias"] --> B["CISO e gestores: KPIs por domínio, metas, desvios e planos"]
    B --> C["Engenharia e SOC: filas por dono, recursos e alertas, atualização diária"]
```

| Público | Conteúdo | Frequência | Formato |
|---|---|---|---|
| Conselho e comitê de riscos | KRIs ligados ao apetite de risco, incidentes relevantes, exposição financeira estimada e decisões necessárias | Trimestral | Relatório de 2 a 4 páginas com tendência e semáforo |
| Diretoria e CISO | KPIs por domínio, metas e desvios, exceções, resultados de auditorias e riscos aceitos | Mensal | Painel e relatório de 1 página |
| Gestores de produto e de plataforma | Métricas por equipe: achados, vulnerabilidades, SLAs e exceções | Semanal | Painel por dono |
| Engenharia e SOC | Filas por recurso, alertas, falhas de pipeline e cobertura | Diária | Painéis operacionais |
| Auditoria e conformidade | Evidências, séries históricas e definições | Sob demanda | Repositório de evidências |

## 2. Princípios de comunicação

| Princípio | Prática |
|---|---|
| Uma mensagem por painel | Título que afirma a conclusão ("A exposição de dados caiu 80% em 6 meses, mas 3 chaves privilegiadas permanecem") |
| Tendência e meta | Sempre mostrar a série, a meta e o limiar; nunca um número isolado |
| Semáforo com critérios | Verde, amarelo e vermelho definidos na ficha, e não por impressão |
| Cobertura junto do percentual | "94% conformes, sobre 91% do ambiente" |
| Do dado à decisão | Cada indicador em vermelho acompanha uma ação, um dono e um prazo |
| Contexto e causas | Explicar variações relevantes (por exemplo, nova conta integrada ou mudança de definição) |
| Linguagem do público | Para o conselho, risco e impacto no negócio; para a engenharia, itens acionáveis |
| Honestidade sobre limitações | Declarar lacunas de dados e incertezas |

## 3. Modelo de maturidade (cinco níveis)

| Nível | Característica | Métricas |
|---|---|---|
| 1. Inicial | Ações reativas e pontuais, sem inventário completo | Poucas métricas, manuais e não padronizadas |
| 2. Repetível | Processos básicos e responsáveis definidos | Métricas de cobertura e de conformidade, coletadas manualmente com periodicidade |
| 3. Definido | Processos padronizados, documentados e integrados | Fichas de métricas, donos e metas; coleta parcialmente automatizada |
| 4. Gerenciado | Decisões orientadas por dados, com metas e limiares ligados ao apetite de risco | Métricas de eficácia (tempos e incidentes), automação e verificação de qualidade dos dados |
| 5. Otimizado | Melhoria contínua, medição de eficácia e ajuste por experimentos e exercícios | Métricas como código, quantificação de risco, testes contínuos e uso preditivo |

### Domínios avaliados

| Domínio | Perguntas-chave | Pastas relacionadas |
|---|---|---|
| Governança e risco | A estrutura, as políticas e as exceções são medidas e revisadas? | 03, 04, 11 e 12 |
| Identidade e acesso | Privilégios, credenciais e ciclo de vida são medidos? | 06 e 07 |
| Proteção de dados | Exposição, criptografia, chaves e backups são medidos? | 09 e 10 |
| Postura e vulnerabilidades | Cobertura, SLAs e exposição são medidos? | 15 e 17 |
| Cargas, contêineres e DevSecOps | Linha de base, assinatura e pipeline são medidos? | 18 a 21 |
| Detecção e resposta | Cobertura, tempos e exercícios são medidos? | 13, 22 e 23 |
| Medição e comunicação | Definições, qualidade dos dados e relatórios por público existem? | 27 |

Pontuação por domínio de 1 a 5, com **evidências** (definições, painéis, relatórios e atas) e meta de maturidade por domínio, ligada ao roadmap (pasta 28).

## 4. Modelos

### 4.1 Cartão de KRI

| Campo | Conteúdo |
|---|---|
| Identificador e nome | RSK-004, dias desde o último teste de restauração |
| Risco associado | Indisponibilidade prolongada por falha de recuperação |
| Apetite de risco | Teste de restauração dos sistemas críticos a cada 90 dias |
| Limiares | Verde: até 90; amarelo: 91 a 180; vermelho: mais de 180 |
| Fonte e frequência | Registro de testes; mensal |
| Dono | Continuidade e plataforma |
| Ação ao cruzar o limiar | Amarelo: agendar o teste em 30 dias; vermelho: escalar ao comitê e priorizar |
| Último valor e tendência | 140 dias (amarelo), em alta |

### 4.2 Relatório mensal de segurança em nuvem (1 página)

| Seção | Conteúdo |
|---|---|
| Mensagem principal | Duas ou três frases com a conclusão do mês |
| Indicadores-chave | 8 a 10 métricas com valor, meta, tendência e semáforo, **com a cobertura** |
| Incidentes e eventos relevantes | Resumo, causa raiz e lições |
| Desvios e riscos | Itens vermelhos, com dono, ação e prazo |
| Exceções e riscos aceitos | Novos, vencidos e a vencer |
| Decisões necessárias | O que se pede à diretoria |
| Próximos passos | Entregas do próximo mês |
| Notas de qualidade dos dados | Lacunas e mudanças de definição |

### 4.3 Relatório trimestral ao conselho (resumo)

| Seção | Conteúdo |
|---|---|
| Postura geral | Nível de maturidade por domínio e variação no trimestre |
| KRIs e apetite de risco | Situação de cada KRI em relação aos limiares aprovados |
| Incidentes relevantes | Impacto, causa, tempo de resposta e ações |
| Conformidade e auditoria | Situação de certificações, auditorias e obrigações regulatórias |
| Exposição financeira | Cenários principais e perdas estimadas (se houver quantificação) |
| Decisões e investimentos | Pedidos de decisão, riscos aceitos e justificativa dos investimentos |

## 5. Exemplo prático: de um painel ruim a um painel útil

| Aspecto | Painel ruim | Painel útil |
|---|---|---|
| Conteúdo | 60 números sem meta | 9 KRIs e KPIs com meta, limiar e tendência |
| Cobertura | Não informada | Cobertura junto de cada percentual |
| Mensagem | Nenhuma | Título com a conclusão e as ações |
| Responsáveis | Não definidos | Dono, ação e prazo por item vermelho |
| Resultado | Reuniões sem decisão | Decisões registradas e acompanhadas na reunião seguinte |

## 6. Casos de uso corporativos

- Ciclo de relatórios (diário, semanal, mensal e trimestral) por público, gerado por pipeline.
- Avaliação anual de maturidade, ligada ao roadmap de segurança em nuvem.
- Uso das métricas como evidência em auditorias e em avaliações regulatórias.

## 7. Normas e frameworks relevantes

- NIST CSF 2.0 (perfis e níveis); ISO/IEC 27001:2022 (9.1 a 9.3); ISO/IEC 27004:2016
- COBIT 2019 (níveis de capacidade); CMMI e modelos de maturidade equivalentes; OWASP SAMM (para o desenvolvimento seguro)
- CIS Controls v8 (grupos de implementação); pastas 03, 28 e 29 deste repositório

## 8. Checklist do programa de métricas

**Escopo:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 8.1 Definição

- [ ] Objetivos e apetite de risco definidos; métricas derivadas por GQM
- [ ] Fichas completas (dono, fonte, fórmula, meta, limiares e revisão) e versionadas
- [ ] Conjunto equilibrado de cobertura, conformidade e eficácia; poucos indicadores por público
- [ ] Definições dos tempos (MTTD, MTTA, MTTC e MTTR) padronizadas

### 8.2 Coleta e qualidade

- [ ] Coleta automatizada, com zona bruta imutável e esquema comum
- [ ] Verificações de qualidade (atualidade, cobertura e lacunas) automáticas
- [ ] Lacunas tratadas como "sem dados"; cobertura reportada junto dos percentuais
- [ ] Controle de acesso, minimização e retenção dos dados de métricas

### 8.3 Comunicação e melhoria

- [ ] Painéis e relatórios por público, com tendência, meta, causa, ação e prazo
- [ ] Relatório ao conselho com KRIs e decisões necessárias
- [ ] Avaliação de maturidade anual, com evidências e metas por domínio
- [ ] Revisão semestral do conjunto de indicadores; métricas sem decisão associada removidas
- [ ] Evidências arquivadas para auditorias

## 9. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem impacto na confiabilidade dos indicadores críticos, com plano e prazos |
| Não conforme | Métricas sem definição, sem donos ou sem fonte confiável; percentuais sem cobertura; relatórios ao conselho sem KRIs ou sem tendência; coleta manual sem verificação; ou dados sensíveis de métricas sem controle de acesso; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 10. Referências

- NIST. Cybersecurity Framework 2.0.
- ISO/IEC. ISO/IEC 27001:2022 e 27004:2016.
- Pastas 03, 12, 28 e 29 deste repositório.
