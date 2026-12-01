# Exercícios, Métricas, Lições Aprendidas, Modelos e Checklist

> **Objetivo pedagógico:** fechar o ciclo da resposta: planejar **exercícios de mesa e técnicos** (com cenários e injeções), conduzir a **revisão pós-incidente** sem culpabilização (análise de causa raiz e fatores contribuintes), transformar achados em **ações de melhoria** rastreáveis, definir **métricas** (detecção, reconhecimento, contenção e recuperação), analisar os incidentes com DuckDB e usar **modelos** (plano, relatório, cenário de exercício, revisão e matriz de severidade) e um **checklist** completo.

## 1. Exercícios

### 1.1 Tipos

| Tipo | Descrição | Participantes | Frequência |
|---|---|---|---|
| Exercício de mesa (*tabletop*) | Discussão guiada de um cenário, com decisões, comunicação e coordenação, sem tocar nos sistemas | Equipe de resposta, donos de sistemas, jurídico, privacidade, comunicação e direção | Semestral |
| Exercício técnico (*game day*) | Execução prática de contenção e coleta em laboratório ou homologação | Equipe técnica | Semestral |
| Simulação de incidente com detecção real | Emulação de técnicas para testar alertas e resposta (equipe roxa) | SOC e equipe de resposta | Semestral (pasta 16, arquivo 5) |
| Exercício de crise executivo | Decisões de alto nível, comunicação externa e relação com reguladores | Direção e comitê de crise | Anual |
| Teste de recuperação | Restauração de backups e reconstrução de ambientes | Plataforma e donos de sistemas | Conforme a criticidade (pasta 09) |
| Exercícios com fornecedores e provedores | Verificar canais, tempos de resposta e cooperação | Equipe de resposta e fornecedores | Anual |

### 1.2 Como projetar um exercício de mesa

| Etapa | Descrição |
|---|---|
| Objetivos | O que será testado (por exemplo, decisão de contenção, notificação e comunicação) |
| Cenário | Baseado em ameaças modeladas e em incidentes reais (pasta 14), com plausibilidade |
| Injeções | Informações novas apresentadas em momentos definidos (por exemplo, "o atacante criou uma chave de persistência", "a imprensa pergunta") |
| Facilitador e observadores | Conduzem sem dar respostas; registram decisões, lacunas e tempos |
| Regras | Sem culpa; realismo; decisões justificadas |
| Duração | 2 a 3 horas |
| Resultado | Lista de lacunas e de ações de melhoria, com responsáveis e prazos |

### Exemplo de cenário para exercício de mesa

| Hora (fictícia) | Injeção | Perguntas para a equipe |
|---|---|---|
| T+0 | Alerta: uso de uma chave de acesso de integração por um endereço desconhecido | Quem recebe? Como classificar? Quem é acionado? |
| T+20 min | Registros mostram criação de dezenas de instâncias em regiões não usadas | Qual a contenção imediata? Quem aprova? |
| T+1 h | Confirma-se leitura de arquivos com dados pessoais de clientes | Quais são as obrigações? Quem avisa o jurídico e o DPO? |
| T+3 h | Um cliente corporativo pergunta sobre uma notificação recebida de terceiros | Quem responde? O que dizer? |
| T+6 h | Descobre-se uma segunda chave criada pelo atacante em outra conta | Como ampliar o escopo e a contenção? |
| T+24 h | Um jornalista pergunta sobre o incidente | Declaração padrão e porta-voz |

## 2. Revisão pós-incidente (lições aprendidas)

| Prática | Descrição |
|---|---|
| Quando | Após o encerramento, em 1 a 2 semanas, para incidentes de severidade média ou maior e para qualquer quase-incidente relevante |
| Sem culpabilização | Foco em processos, sistemas e decisões, e não em pessoas |
| Participantes | Equipe de resposta, donos dos sistemas, jurídico e privacidade (quando cabível) e liderança |
| Base factual | Linha do tempo, registros, decisões e evidências |
| Análise de causa raiz | Técnica dos "cinco porquês", diagramas de causas e análise de fatores contribuintes (técnicos, de processo e humanos) |
| O que funcionou | Registrar boas práticas e decisões acertadas |
| Lacunas | Detecção, resposta, comunicação, acessos, registros e ferramentas |
| Ações de melhoria | Específicas, com responsável, prazo e critério de conclusão; rastreadas até o encerramento |
| Realimentação | Detecções novas (pasta 13), correção de controles (pasta 12), atualização do modelo de ameaças (pasta 14), playbooks e treinamentos |
| Relatório final | Resumo executivo e relatório técnico, com distribuição restrita |

### Perguntas-guia da revisão

| Pergunta | Foco |
|---|---|
| Como o incidente começou e por que não foi evitado? | Prevenção |
| Como foi detectado e em quanto tempo? Poderia ter sido detectado antes? | Detecção |
| O que dificultou ou atrasou a análise? | Registros, ferramentas e conhecimento |
| As decisões de contenção foram rápidas e adequadas? | Resposta |
| Os acessos e as ferramentas estavam prontos? | Preparação |
| A comunicação interna e externa funcionou? Os prazos legais foram atendidos? | Comunicação e legal |
| A recuperação foi segura e completa? | Recuperação |
| O mesmo incidente poderia ocorrer em outro sistema? | Abrangência |
| Quais ações evitariam a recorrência? | Melhoria |

## 3. Métricas

| Família | Indicador | Definição | Meta típica |
|---|---|---|---|
| Detecção | Tempo médio de detecção (MTTD) | Do início da atividade maliciosa ao alerta | Minutos a horas |
| Detecção | Origem da detecção | Percentual detectado internamente (versus por terceiros, clientes ou autoridades) | Acima de 80% internamente |
| Resposta | Tempo médio de reconhecimento (MTTA) | Do alerta ao início da triagem | Dentro do objetivo por severidade |
| Resposta | Tempo médio de contenção (MTTC) | Do alerta confirmado ao isolamento | Menos de 1 hora em SEV-1 e SEV-2 |
| Resposta | Tempo médio de recuperação (MTTR) | Da contenção à normalização com segurança | Conforme a criticidade |
| Qualidade | Falsos positivos | Alertas descartados ÷ alertas triados | Em redução |
| Qualidade | Incidentes reclassificados para cima | Contagem por severidade | Em redução |
| Governança | Incidentes com revisão pós-incidente | Revisões realizadas ÷ incidentes elegíveis | 100% |
| Governança | Ações de melhoria concluídas no prazo | Concluídas no prazo ÷ total | Acima de 90% |
| Governança | Notificações realizadas no prazo legal | Dentro do prazo ÷ exigidas | 100% |
| Preparação | Exercícios realizados | Mesa e técnicos por ano | Conforme o plano |
| Preparação | Tempo de início da investigação em exercícios | Do alerta ao primeiro acesso aos dados | Em redução |
| Resultado | Recorrência | Incidentes com a mesma causa raiz | Zero |
| Resultado | Impacto | Dados, clientes e custos afetados | Em redução |

## 4. Análise de incidentes com DuckDB

`incidentes.csv` (fictício):

```
id,categoria,severidade,detectado_em,reconhecido_em,contido_em,recuperado_em,fonte_deteccao,causa_raiz,revisao_pos_incidente
INC-101,credenciais,SEV-2,2026-02-10 02:14:00,2026-02-10 02:20:00,2026-02-10 02:36:00,2026-02-12 10:00:00,interna,segredo-exposto-em-repositorio,sim
INC-102,armazenamento-exposto,SEV-3,2026-04-03 11:00:00,2026-04-03 11:30:00,2026-04-03 12:10:00,2026-04-03 15:00:00,externa,modulo-sem-bloqueio-publico,sim
INC-103,carga-comprometida,SEV-2,2026-06-21 22:05:00,2026-06-21 22:10:00,2026-06-21 22:50:00,2026-06-23 09:00:00,interna,vulnerabilidade-nao-corrigida,sim
INC-104,credenciais,SEV-3,2026-09-14 08:40:00,2026-09-14 09:10:00,2026-09-14 10:00:00,2026-09-15 12:00:00,interna,segredo-exposto-em-repositorio,nao
INC-105,mineracao,SEV-3,2026-11-25 02:11:00,2026-11-25 02:20:00,2026-11-25 02:40:00,2026-11-25 08:00:00,interna,segredo-exposto-em-repositorio,sim
```

```sql
-- 1) Tempos médios (em minutos) de reconhecimento, contenção e recuperação, por severidade
SELECT severidade,
       count(*) AS incidentes,
       round(avg(date_diff('minute', CAST(detectado_em AS TIMESTAMP), CAST(reconhecido_em AS TIMESTAMP))), 1) AS mtta_min,
       round(avg(date_diff('minute', CAST(detectado_em AS TIMESTAMP), CAST(contido_em AS TIMESTAMP))), 1) AS mttc_min,
       round(avg(date_diff('minute', CAST(contido_em AS TIMESTAMP), CAST(recuperado_em AS TIMESTAMP))), 1) AS tempo_recuperacao_min
FROM read_csv_auto('incidentes.csv')
GROUP BY severidade
ORDER BY severidade;

-- 2) Causas raiz recorrentes (indicam falhas sistêmicas ainda não corrigidas)
SELECT causa_raiz, count(*) AS ocorrencias, list(id) AS incidentes
FROM read_csv_auto('incidentes.csv')
GROUP BY causa_raiz
HAVING count(*) > 1
ORDER BY ocorrencias DESC;

-- 3) Percentual detectado internamente e incidentes sem revisão pós-incidente
SELECT round(100.0 * count(*) FILTER (WHERE fonte_deteccao = 'interna') / count(*), 1) AS pct_detectado_internamente,
       count(*) FILTER (WHERE revisao_pos_incidente = 'nao') AS sem_revisao
FROM read_csv_auto('incidentes.csv');
```

No exemplo, a causa raiz "segredo exposto em repositório" aparece **três vezes**: sinal de que a ação de melhoria (varredura de segredos, rotação automática e eliminação de chaves estáticas) **não foi efetivamente concluída ou verificada** após os primeiros incidentes.

## 5. Modelos

### 5.1 Estrutura do plano de resposta a incidentes

| Seção | Conteúdo |
|---|---|
| Objetivo, escopo e autoridade | Sistemas, ambientes, provedores e situações cobertos |
| Definições e classificação | Evento, alerta, incidente, crise e matriz de severidade |
| Papéis e responsabilidades | Equipe, suplentes, escalonamento e escala de plantão |
| Ciclo de vida e procedimentos | Preparação, detecção e análise, contenção, erradicação, recuperação e pós-incidente |
| Acessos e ferramentas de resposta | Papéis, canais, ferramentas e armazenamento de evidências |
| Comunicação e obrigações legais | Públicos, modelos, prazos e responsáveis |
| Playbooks e automação | Biblioteca e regras de automação |
| Relação com provedores e terceiros | Contatos, casos de suporte e cláusulas |
| Exercícios, métricas e melhoria | Calendário e indicadores |
| Revisão e aprovação | Frequência, responsável e histórico de versões |

### 5.2 Relatório de incidente (resumo)

| Seção | Conteúdo |
|---|---|
| Identificação | ID, data, severidade final, líder de incidente e status |
| Resumo executivo | O que aconteceu, impacto e resultado, em linguagem não técnica |
| Linha do tempo | Principais eventos, ações e decisões, em UTC |
| Escopo e impacto | Sistemas, identidades, dados e clientes afetados; impacto financeiro e operacional |
| Causa raiz e fatores contribuintes | Vetor inicial e falhas de controle |
| Resposta | Contenção, erradicação e recuperação, com eficácia |
| Comunicação e obrigações legais | Notificações realizadas, prazos e destinatários |
| O que funcionou e lacunas | Boas práticas e problemas |
| Ações de melhoria | Responsáveis, prazos e critérios |
| Anexos | Evidências (referências), consultas e artefatos |

### 5.3 Modelo de revisão pós-incidente (agenda de 90 minutos)

| Tempo | Atividade |
|---|---|
| 0 a 10 min | Objetivos, regras (sem culpa) e resumo |
| 10 a 30 min | Linha do tempo reconstruída com os participantes |
| 30 a 55 min | O que funcionou, o que não funcionou e por quê (causas raiz e fatores) |
| 55 a 80 min | Ações de melhoria: priorizar, atribuir responsáveis e prazos |
| 80 a 90 min | Resumo, próximos passos e data de verificação das ações |

### 5.4 Matriz de escalonamento (exemplo)

| Severidade | Reconhecimento | Líder de incidente | Direção | Jurídico e DPO | Atualizações |
|---|---|---|---|---|---|
| SEV-1 | Imediato (24x7) | Imediato | Em até 1 hora | Imediato | A cada 2 horas |
| SEV-2 | Até 30 minutos | Em até 30 minutos | Em até 4 horas | Em até 1 hora | A cada 4 horas |
| SEV-3 | Até 4 horas úteis | Conforme necessidade | Resumo diário | Se houver dados pessoais | Diárias |
| SEV-4 | Fluxo normal | Não | Relatório periódico | Não | No encerramento |

## 6. Checklist de resposta a incidentes em nuvem

**Escopo:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 6.1 Preparação

- [ ] Política, plano, playbooks, matriz de severidade e escalonamento aprovados
- [ ] Equipe, plantão e apoio externo; papéis de resposta pré-provisionados e auditados
- [ ] Registros centralizados, imutáveis e com retenção; contatos e canais alternativos validados

### 6.2 Resposta

- [ ] Triagem, linha do tempo e delimitação do escopo por identidade
- [ ] Contenção proporcional, com preservação de evidências; caça a persistência; recuperação por reconstrução
- [ ] Comunicação interna e externa; jurídico e DPO acionados; prazos de notificação cumpridos; registro de decisões

### 6.3 Melhoria

- [ ] Revisão pós-incidente sem culpabilização, com causa raiz e ações rastreadas
- [ ] Detecções, controles, playbooks e treinamentos atualizados
- [ ] Exercícios periódicos; métricas reportadas; revisão anual do programa

## 7. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem lacunas em acessos de resposta, registros críticos ou obrigações de notificação, com plano e prazos |
| Não conforme | Ausência de plano ou de papéis de resposta, registros do plano de controle indisponíveis, obrigações de notificação descumpridas, incidentes sem revisão ou sem ações de melhoria concluídas, ou causas raiz recorrentes sem tratamento; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 8. Exemplo prático: resultado de dois anos de programa

| Indicador | Início | Após 24 meses |
|---|---|---|
| Papéis de resposta pré-provisionados e testados | Não | Sim, com auditoria |
| Contas com registros centralizados e imutáveis | 70% | 100% |
| Tempo médio de detecção | 9 horas | 14 minutos |
| Tempo médio de contenção (SEV-1 e SEV-2) | 6 horas | 28 minutos |
| Incidentes detectados internamente | 55% | 92% |
| Incidentes com revisão pós-incidente | 40% | 100% |
| Ações de melhoria concluídas no prazo | 48% | 93% |
| Recorrência pela mesma causa raiz | 5 casos | 0 |
| Notificações no prazo | 1 de 2 | 4 de 4 |
| Exercícios por ano | 0 | 4 (2 de mesa e 2 técnicos) |

## 9. Casos de uso corporativos

- Calendário anual de exercícios, com cenários derivados do modelo de ameaças.
- Painel de métricas de resposta e relatório trimestral ao comitê de riscos.
- Repositório de revisões pós-incidente, com rastreamento das ações de melhoria.

## 10. Normas e frameworks relevantes

- NIST SP 800-61 (atividade pós-incidente); NIST SP 800-84 (testes, treinamento e exercícios); NIST SP 800-55 Rev. 1 (medição); NIST SP 800-53 Rev. 5 (IR-2, IR-3 e IR-4)
- ISO/IEC 27035-1 e 27035-2 (lições aprendidas); ISO/IEC 27002:2022 (5.27); CIS Controls v8.1 (controle 17)
- MITRE ATT&CK for Cloud; documentação do DuckDB

## 11. Referências

- Grance, T. et al. NIST SP 800-84. 2006.
- Chew, E. et al. NIST SP 800-55 Rev. 1. 2008.
- ISO/IEC 27035-1:2023.
- Pastas 04, 13, 14, 16 e 27 deste repositório.
