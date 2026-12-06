# Execução, Monitoramento, Modelos e Checklist

> **Objetivo pedagógico:** executar e acompanhar o roadmap com **OKRs e indicadores** (pasta 27), conduzir **revisões periódicas** e o **replanejamento**, e usar **modelos** (resumo do roadmap, carta de iniciativa e registro de decisões) e um **checklist** completo do programa.

## 1. Ciclo de execução

```mermaid
flowchart LR
    A["Planejar: diagnóstico, priorização e ondas"] --> B["Executar: iniciativas, marcos e entregas"]
    B --> C["Medir: indicadores, benefícios e riscos do programa"]
    C --> D["Revisar: comitê, auditorias e incidentes"]
    D --> E["Replanejar: prioridades, ondas e orçamento"]
    E --> A
```

## 2. OKRs e indicadores do programa

| Objetivo | Resultado-chave | Indicador (pasta 27) |
|---|---|---|
| Eliminar credenciais de longa duração com privilégio | Zero chaves privilegiadas de longa duração em produção até o fim da onda 2 | IDN-005 |
| Garantir visibilidade total | 100% das contas com registros centralizados e imutáveis; 100% com detecção ativa | DET-001 e POS-001 |
| Impedir exposição de dados | Zero recursos de dados expostos sem aprovação, de forma contínua | DAT-001 e DAT-002 |
| Elevar a prevenção | 100% das contas com a linha de base preventiva e implantações por IaC acima de 80% | GOV-002 e GOV-006 |
| Reduzir o tempo de resposta | MTTA de alta severidade abaixo de 30 minutos e MTTC abaixo de 4 horas | RES-001 e RES-002 |
| Garantir recuperação | Sistemas críticos com recuperação testada em até 90 dias, dentro do RTO | RSL-002 e RSL-003 |

Complemente com **indicadores de execução do programa**:

| Indicador | Definição |
|---|---|
| Marcos no prazo | Marcos concluídos no prazo ÷ marcos previstos |
| Orçamento | Realizado ÷ planejado, por onda |
| Iniciativas com resultado verificado | Iniciativas concluídas com indicador atingido ÷ concluídas |
| Riscos do programa em vermelho | Contagem e idade |
| Adoção | Equipes que adotaram os padrões ÷ equipes alvo |
| Benefícios realizados | Benefícios medidos ÷ benefícios previstos |

## 3. Cadência e relatórios

| Atividade | Frequência | Produto |
|---|---|---|
| Acompanhamento de iniciativas | Semanal | Painel de progresso e bloqueios |
| Relatório do programa ao comitê diretor | Mensal | Marcos, orçamento, riscos, benefícios e decisões |
| Revisão do roadmap | Trimestral | Priorização, ondas e premissas atualizadas |
| Relatório ao conselho e ao comitê de riscos | Trimestral | KRIs, marcos e decisões (pasta 27, arquivo 7) |
| Reavaliação de maturidade | Anual | Novo diagnóstico e perfil-alvo do ciclo seguinte |
| Revisão pós-implementação | 3 a 6 meses após cada entrega | Benefícios realizados e lições |

## 4. Gatilhos de replanejamento

| Gatilho | Ação |
|---|---|
| Incidente relevante | Revisar riscos e prioridades; incluir ou antecipar iniciativas corretivas |
| Achado de auditoria ou de teste de intrusão | Avaliar e incluir no roadmap, com prazo |
| Mudança regulatória ou contratual | Reavaliar obrigações e prazos |
| Mudança de estratégia (novas cargas, provedores ou fusões) | Atualizar a arquitetura-alvo e as ondas |
| Desvio de cronograma ou de orçamento | Replanejar escopo, capacidade ou orçamento |
| Mudança tecnológica relevante (novos serviços dos provedores) | Avaliar o impacto nas iniciativas |

## 5. Modelos

### 5.1 Resumo do roadmap (1 página)

| Seção | Conteúdo |
|---|---|
| Visão e objetivos | Estado-alvo em 2 ou 3 frases |
| Riscos principais tratados | Os 5 riscos de maior redução esperada |
| Ondas e marcos | Linha do tempo com marcos e critérios de saída |
| Investimento | Orçamento por onda e retorno esperado |
| Indicadores | OKRs e metas |
| Riscos do programa | Principais riscos e respostas |
| Decisões solicitadas | O que se pede ao comitê |

### 5.2 Carta de iniciativa

| Campo | Conteúdo |
|---|---|
| Identificador e nome | INI-06, eliminação de credenciais de longa duração |
| Problema e resultado esperado | Chaves de longa duração, 12 privilegiadas; zero em produção |
| Escopo e fora de escopo | Cargas em produção nos 3 provedores; fora: ambientes de laboratório |
| Entregas | Federação de identidade de carga, política preventiva, migração por equipe e métricas |
| Dependências e premissas | INI-01 e INI-02; equipes com capacidade de migrar em 4 meses |
| Cronograma e marcos | Quatro marcos mensais |
| Orçamento e recursos | R$ 180 mil e 2 engenheiros em parte do tempo |
| Indicadores de sucesso | IDN-005 e IDN-006 |
| Riscos e contingências | Interrupção de pipelines (modo de teste e módulos); atraso das equipes (parceiro) |
| Patrocinador, dono e equipe | Nomes e papéis |

### 5.3 Registro de decisões

| Campo | Conteúdo |
|---|---|
| Data e fórum | 2027-03-15, comitê diretor |
| Decisão | Adiar a automação avançada de remediação para a onda 4 |
| Contexto e alternativas | Capacidade limitada; alternativas: contratar parceiro ou reduzir escopo |
| Riscos aceitos | Correções manuais de baixa severidade por 9 meses |
| Responsável e prazo de revisão | Líder de segurança; revisão em 2027-09 |
| Aprovadores | Patrocinador e comitê de riscos |

## 6. Checklist do programa de roadmap

**Escopo:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 6.1 Planejamento

- [ ] Diagnóstico de maturidade com evidências; perfil atual e alvo aprovados
- [ ] Lacunas transformadas em iniciativas priorizadas, com business case e orçamento
- [ ] Arquitetura-alvo e ondas com marcos e critérios de saída; dependências e capacidade consideradas

### 6.2 Governança e execução

- [ ] Patrocinador, comitê diretor, PMO e RACI definidos; cadência estabelecida
- [ ] Modelo operacional, campeões e plano de capacitação
- [ ] Gestão de mudança: caminho pavimentado, comunicação, modo de teste e exceções
- [ ] Riscos do programa, dependências, critérios de parada e contingências registrados

### 6.3 Monitoramento e melhoria

- [ ] OKRs ligados às métricas da pasta 27; relatórios mensais e trimestrais
- [ ] Revisões pós-implementação e benefícios medidos
- [ ] Gatilhos de replanejamento definidos e aplicados
- [ ] Reavaliação anual de maturidade e atualização do roadmap

## 7. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem impacto nos marcos críticos, com plano e prazos |
| Não conforme | Roadmap sem diagnóstico, sem patrocínio ou sem donos; iniciativas sem resultado verificável; ausência de acompanhamento por indicadores; riscos aceitos sem registro; ou execução sem capacidade ou dependências tratadas; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 8. Exemplo prático: um ano de execução

| Item | Planejado | Realizado |
|---|---|---|
| Marcos no prazo | 100% | 88% (atraso de 5 semanas na onda 2) |
| Orçamento | R$ 1,6 milhão no ano | R$ 1,55 milhão |
| Iniciativas concluídas com resultado verificado | 11 | 10 |
| Chaves privilegiadas de longa duração | 12 | 0 |
| Cobertura de registros e de detecção | 100% | 100% |
| Exposições públicas | 31 | 0 (contínuo) |
| MTTA de alta severidade | Abaixo de 30 minutos | 12 minutos |
| Decisões do comitê | | 14 registradas, 2 riscos aceitos revisados |

## 9. Casos de uso corporativos

- Painel do programa com OKRs, marcos, orçamento, riscos e benefícios.
- Revisão trimestral do roadmap com registro de decisões.
- Revisões pós-implementação para confirmar benefícios.

## 10. Normas e frameworks relevantes

- ISO/IEC 27001:2022 (planejamento, avaliação de desempenho e melhoria); NIST CSF 2.0; COBIT 2019
- ISO 31000:2018; práticas de gestão de programas e de portfólio
- Pastas 27 e 29 deste repositório

## 11. Referências

- NIST. Cybersecurity Framework 2.0.
- ISO. ISO/IEC 27001:2022.
- Pastas 27 e 29 deste repositório.
