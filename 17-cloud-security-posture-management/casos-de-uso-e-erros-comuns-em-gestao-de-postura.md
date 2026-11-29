# Casos de Uso e Erros Comuns em Gestão de Postura

> **Objetivo pedagógico:** consolidar o aprendizado de gestão de postura de segurança em nuvem com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: de 12 mil alertas a 160 prioridades

| Item | Descrição |
|---|---|
| Situação | Uma empresa ativou uma plataforma de postura em 48 contas e recebeu cerca de 12 mil alertas; as equipes ignoravam as listas por serem longas e genéricas |
| Ação | Agrupamento por causa raiz, contexto de exposição, privilégios e dados, e análise de caminhos de ataque |
| Resultado | 11 causas explicavam 62% dos alertas; 160 desvios prioritários; 9 pontos de estrangulamento eliminaram 17 de 23 caminhos até dados restritos em 12 dias |
| Aprendizado | Cada equipe passou a receber uma fila curta, com prioridade e motivo |

**Lição:** o valor da postura está em **priorizar por contexto e tratar causas**, e não em listar tudo.

## 2. Caso 2: a remediação automática que derrubou uma integração

| Item | Descrição |
|---|---|
| Situação | Uma regra automática fechava qualquer regra de rede que abrisse portas para a internet |
| Problema | A automação fechou uma porta usada por um parceiro de pagamentos em produção, interrompendo as transações por 40 minutos |
| Causas | Ação automática sem verificar exceções nem uso real; ausência de notificação e de modo de relato; irreversibilidade não considerada |
| Resposta | Reversão manual, revisão das regras e classificação das ações em automáticas, com aprovação e manuais |
| Correções | Ações automáticas somente para casos seguros e reversíveis; exceções registradas; aprovação para alterações de rede em produção; notificação aos donos e botão de desativação de emergência |

**Lição:** automatizar a remediação **sem critérios de segurança** pode causar mais dano que o desvio; comece pelo relato e limite a automação ao que é seguro.

## 3. Caso 3: contas fora da organização

| Item | Descrição |
|---|---|
| Situação | Um painel mostrava 98% de conformidade nas contas monitoradas |
| Problema | Uma auditoria descobriu 7 contas criadas diretamente por equipes de produto, fora da organização, sem integração à ferramenta, sem registros centralizados e com armazenamento público de dados |
| Causas | Processo de criação de contas contornável; ausência de conciliação entre contas esperadas e monitoradas; falta de política organizacional que impedisse contas fora da estrutura |
| Resposta | Migração das contas para a organização, correção dos desvios e investigação de acessos |
| Correções | Criação de contas apenas pelo processo padrão, com integração automática; conciliação diária; alerta de contas novas e de contas sem dados |

**Lição:** o indicador de postura só é confiável se a **cobertura** for verificada; o que não é monitorado não aparece no painel.

## 4. Caso 4: a correção manual que a infraestrutura como código desfez

| Item | Descrição |
|---|---|
| Situação | Uma equipe corrigiu, pelo console, uma regra de rede aberta em produção |
| Problema | Na semana seguinte, a implantação automática da infraestrutura como código reaplicou o estado antigo, e a regra reabriu; o desvio voltou a aparecer três vezes |
| Causas | Correção feita no recurso e não na origem (módulo de IaC); ausência de detecção de deriva e de ligação entre o achado e o repositório |
| Resposta | Correção do módulo por *pull request*, verificação de políticas no pipeline e política que nega alterações manuais em produção |
| Resultado | Recorrência zero; detecção de deriva diária |

**Lição:** corrija **na origem**; correções apenas no recurso são desfeitas e geram recorrência.

## 5. Caso 5: a política preventiva imposta de uma vez

| Item | Descrição |
|---|---|
| Situação | A equipe de segurança implantou, em todas as contas e de uma só vez, uma política que negava a criação de recursos públicos |
| Problema | Pipelines legítimos falharam; equipes de produto ficaram sem entrega por dois dias e passaram a pedir exceções amplas |
| Causas | Ausência de modo de relato e de comunicação prévia; falta de fluxo de exceção; sem teste em ambiente de laboratório |
| Resposta | Reversão, reintrodução gradual (relato, alerta e prevenção), comunicação e processo de exceção com prazo |
| Resultado | Adoção sem interrupções e com redução de 100% de novos recursos públicos sem exceção |

**Lição:** barreiras preventivas exigem **implantação gradual, comunicação e um caminho para exceções**.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Tratar a postura como projeto único e não como processo contínuo | Deriva e retorno dos desvios | Avaliação contínua, detecção de deriva e indicadores |
| Priorizar apenas pela severidade da regra | Esforço mal direcionado e fadiga de alertas | Contexto, caminhos de ataque e combinações tóxicas (arquivo 4) |
| Corrigir recursos sem tratar a origem | Recorrência | Corrigir módulos de IaC e implantar barreiras preventivas |
| Não monitorar a cobertura de contas | Falsa sensação de conformidade | Conciliação de contas esperadas versus monitoradas |
| Automatizar remediação sem critérios de segurança | Interrupção de serviços | Ações seguras, reversíveis e determinísticas; aprovação para o restante |
| Impor políticas preventivas sem relato prévio e sem exceções | Bloqueios de entrega e pedidos de exceções amplas | Implantação gradual, comunicação e fluxo de exceção |
| Supressões sem justificativa, sem dono e sem prazo | Riscos permanentes e silenciosos | Expiração, alçada e revisão periódica |
| Ferramenta de postura com privilégios amplos e sem proteção | Alvo de alto valor para atacantes | Somente leitura, identificador externo, MFA, registros e avaliação do fornecedor |
| Recursos sem dono | Ninguém corrige | Etiquetas obrigatórias e fila de atribuição com prazo |
| Ignorar identidades, dados, Kubernetes e SaaS | Lacunas de cobertura | Extensões de postura conforme o risco (arquivo 6) |
| Mapeamento inexistente entre a linha de base e as regras da ferramenta | Conformidade medida contra critérios que não são os seus | Catálogo de regras rastreável (arquivo 3) |
| Medir sucesso pelo número de alertas fechados | Incentivos distorcidos | Indicadores de risco, tempo de exposição e prevenção |
| Não validar falsos positivos | Perda de confiança nas equipes | Calibração contínua das regras |
| Não integrar a postura à resposta a incidentes | Desvios que indicam comprometimento passam despercebidos | Integração com SIEM e com o processo de incidentes |
| Escolher plataforma sem prova de conceito | Surpresas de cobertura, custo e operação | Critérios e teste em contas reais (arquivo 7) |

## 7. Exercícios práticos

1. Para uma organização fictícia com 20 contas e dois provedores, desenhe a arquitetura de coleta (arquivo 2): integração por organização, papéis de somente leitura, eventos e varredura, e conciliação de contas.
2. Escreva uma política de confiança com identificador externo para um papel de coleta e explique o risco que ela evita (problema do agente confuso).
3. Mapeie cinco controles da sua linha de base (por exemplo, BSL de armazenamento, rede, registros, MFA e criptografia) aos controles equivalentes em dois provedores (arquivo 3).
4. Escreva e teste, com planos de exemplo, uma política em Rego que negue a abertura da porta 3389 (RDP) para a internet (arquivo 3).
5. Com os dados sintéticos do arquivo 4, execute a consulta de pontuação, altere os pesos e discuta o efeito na ordem de prioridade.
6. Desenhe, em Mermaid, um caminho de ataque a partir de uma instância exposta até dados restritos, indicando os pontos de estrangulamento (arquivo 4).
7. Classifique dez ações de remediação em automáticas, com aprovação e manuais, justificando (arquivo 5).
8. Escreva um roteiro de detecção de deriva com `terraform plan -detailed-exitcode` e defina o fluxo de tratamento (arquivo 5).
9. Com os dados sintéticos do arquivo 7, calcule a tendência de conformidade e escreva o relatório mensal de uma página.
10. Monte os critérios de uma prova de conceito para escolher uma plataforma de postura, com métricas de sucesso e riscos de segurança do fornecedor.

Use somente ambientes de laboratório, ativos próprios ou autorizados e dados sintéticos nos exercícios técnicos.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| O que é CSPM? | Gestão de postura de segurança em nuvem: avaliação contínua de configurações contra padrões, detecção de desvios e tratamento |
| Qual a diferença entre postura e gestão de vulnerabilidades? | Postura trata da configuração de recursos; vulnerabilidades tratam de falhas de software (CVEs) |
| O que são CIEM, DSPM, KSPM e SSPM? | Postura de identidades e permissões, de dados, de Kubernetes e de aplicações SaaS, respectivamente |
| O que é uma combinação tóxica? | Conjunto de fraquezas que, juntas, formam um caminho de ataque viável, mesmo que cada uma isolada seja moderada |
| Por que priorizar por contexto? | A severidade da regra ignora exposição, privilégios, dados e controles compensatórios, que determinam o risco real |
| Qual a hierarquia de tratamento? | Prevenir, corrigir na origem, remediar automaticamente, remediar com aprovação, corrigir manualmente e aceitar |
| Quando a remediação automática é adequada? | Quando a ação é segura, reversível, determinística e de escopo limitado |
| O que é deriva de configuração e como detectá-la? | Divergência entre o estado declarado e o real; detecta-se por comparação com a IaC e por eventos de alteração fora do pipeline |
| Por que o papel de coleta deve ter identificador externo? | Para evitar o problema do agente confuso quando um terceiro assume o papel na sua conta |
| Por que verificar a cobertura de contas? | Contas fora da ferramenta não aparecem no painel, gerando falsa sensação de conformidade |
| Que indicadores mostram um programa eficaz? | Cobertura, conformidade, desvios críticos abertos, tempo de correção, percentual prevenido, deriva e recorrência |

## 9. Casos de uso corporativos

- Treinamento de equipes de segurança, de plataforma e de produto sobre postura, prevenção e remediação.
- Diagnóstico do programa de postura (cobertura, priorização, prevenção e deriva) e plano de evolução.
- Base para as pastas de proteção de cargas, de contêineres, de Kubernetes e de métricas (18, 19, 20 e 27).

## 10. Normas e frameworks relevantes

- NIST SP 800-137; NIST SP 800-128; NIST SP 800-53 Rev. 5 (CM-2, CM-3, CM-6 e CA-7)
- ISO/IEC 27002:2022 (8.9 e 8.32); CIS Controls v8.1 (controle 4); CIS Foundations Benchmarks; CSA CCM v4 (IVS e CCC)
- CISA SCuBA; CIS Kubernetes Benchmark; OCSF

## 11. Referências

- Dempsey, K. et al. NIST SP 800-137. 2011.
- Souppaya, M.; Scarfone, K. NIST SP 800-128. 2011.
- CIS. CIS Foundations Benchmarks.
- Cloud Security Alliance. Cloud Controls Matrix v4.
- Arquivos 1 a 7 desta pasta.
