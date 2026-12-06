# Casos de Uso e Erros Comuns em Auditoria de Segurança em Nuvem

> **Objetivo pedagógico:** consolidar o aprendizado sobre auditoria de segurança em nuvem com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: o SOC 2 que "cobria tudo"

| Item | Descrição |
|---|---|
| Situação | A organização aceitou o relatório SOC 2 Tipo II de um provedor de SaaS como evidência suficiente para um sistema com dados restritos |
| Problema | O relatório não cobria o módulo utilizado, excluía um subcontratado crítico e listava 8 controles complementares do usuário, dos quais 5 não tinham controle correspondente na organização; um incidente decorreu de compartilhamento externo sem restrição |
| Correções | Processo de leitura de relatórios (escopo, período, exceções, CUECs e subcontratados), mapeamento de CUECs a controles próprios, e testes desses controles |

**Lição:** o relatório do provedor não elimina a responsabilidade do cliente; **mapeie e teste os CUECs**.

## 2. Caso 2: a amostra que não representava a população

| Item | Descrição |
|---|---|
| Situação | A auditoria testou 25 ativações de acesso privilegiado, selecionadas pela própria equipe auditada a partir de uma planilha |
| Problema | A planilha omitia as ativações fora do processo oficial; a auditoria concluiu "eficaz", mas uma consulta ao registro de auditoria encontrou dezenas de atribuições manuais sem aprovação |
| Correções | População obtida **diretamente da fonte**, com verificação de completude; seleção aleatória reprodutível; análise de população completa por consulta; independência na obtenção dos dados |

**Lição:** a **completude e a origem da população** determinam a validade da amostra.

## 3. Caso 3: o achado sem causa raiz

| Item | Descrição |
|---|---|
| Situação | A auditoria reportou 14 buckets públicos e recomendou "corrigir os buckets" |
| Problema | A gestão corrigiu os 14, e 9 novos apareceram no trimestre seguinte; o achado foi considerado reincidente |
| Análise | A causa raiz era a ausência de política preventiva e de dono; as equipes criavam recursos livremente |
| Correções | Recomendação ajustada: política organizacional que impede acesso público, dono por recurso e monitoramento contínuo; reteste com população completa |

**Lição:** recomendações pontuais geram reincidência; **trate a causa raiz**.

## 4. Caso 4: a coleta que afetou a produção

| Item | Descrição |
|---|---|
| Situação | Um auditor executou, com privilégios de administrador, um script de coleta que também ativava recursos de varredura e alterava configurações |
| Problema | O script causou carga e interrupções em um serviço e alterou configurações; o acesso excessivo e a falta de revisão violaram o princípio de privilégio mínimo e a independência |
| Correções | Acessos de leitura aprovados e com prazo; scripts de coleta **somente leitura**, versionados e revisados pela segurança; execução fora de horários críticos; registro do uso das contas de auditoria |

**Lição:** a auditoria deve **observar sem alterar**; coleta com privilégio mínimo e scripts revisados.

## 5. Caso 5: a auditoria que virou melhoria contínua

| Item | Descrição |
|---|---|
| Situação | Após três auditorias anuais de identidade com achados parecidos, a auditoria propôs testes contínuos |
| Mudança | 12 testes automatizados (MFA, credenciais, exposição, registros e exceções), alertas à segunda linha, auditoria concentrada em desvios e em controles não automatizáveis |
| Resultado | Desvios detectados em semanas; tempo de auditoria reduzido em 60%; reincidência caiu; o comitê passou a receber relatórios trimestrais com tendência |

**Lição:** a **auditoria contínua** amplia a cobertura e libera tempo para análise de causa e recomendações, preservando a independência.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Aceitar relatórios de terceiros sem verificar escopo, período, exceções e CUECs | Falsa confiança e lacunas de controle | Lista de leitura, mapeamento e teste dos CUECs |
| População incompleta ou fornecida pela auditada | Conclusões inválidas | Obter a população da fonte e verificar a completude |
| Amostras sem método e sem registro | Resultados irreprodutíveis | Seleção documentada, com semente e consulta |
| Confiar em entrevistas sem corroboração | Erros e viés | Corroborar com inspeção e reexecução |
| Achados sem critério, causa e efeito | Baixa aceitação e ação ineficaz | Estrutura padronizada e validação com a auditada |
| Recomendações que não tratam a causa raiz | Reincidência | Análise de causa raiz e recomendações sistêmicas |
| Encerrar achados com base na declaração da gestão | Riscos persistem | Verificação por reexecução e evidência |
| Severidade inconsistente | Perda de credibilidade e priorização incorreta | Critérios documentados e revisão |
| Coleta com acesso excessivo ou que altera o ambiente | Interrupções e perda de independência | Acesso somente leitura, scripts revisados e registro |
| Coletar segredos e dados pessoais desnecessários | Risco de privacidade | Minimização, mascaramento e retenção definida |
| Escopo de contas e projetos incompleto | Lacunas de cobertura | Reconciliação com a estrutura da organização e com o faturamento |
| Auditar só a configuração, e não a eficácia | Conclusões superficiais | Testes de desenho e de eficácia, incluindo detecção e resposta |
| Ignorar a responsabilidade compartilhada | Auditoria do que não é do cliente, ou omissão do que é | Delimitar fronteiras e apoiar-se em relatórios com critério |
| Relatórios longos e técnicos, sem foco em risco | Falta de decisão | Resumo executivo claro e foco no impacto |
| Falta de independência e de revisão de qualidade | Viés e erros | Separação de funções, revisão independente e avaliações de qualidade |
| Plano de auditoria sem base em risco | Esforço mal alocado | Universo de auditoria e pontuação de risco |

## 7. Exercícios práticos

1. Monte o universo de auditoria de segurança em nuvem de uma organização fictícia com 10 temas, pontue o risco de cada um e proponha o plano anual com justificativas (arquivo 2).
2. Escreva uma RCM com 5 riscos e controles de identidade, incluindo critério, testes de desenho e de eficácia e evidências esperadas (arquivo 2).
3. Com o arquivo `populacao_ativacoes.csv` fictício que você criar, execute a seleção reproduzível de amostra em DuckDB e documente a fonte, a data, a semente e a consulta (arquivo 2).
4. Adapte o script de coleta somente leitura (arquivo 3) a um provedor, revise-o quanto a privilégios e à minimização de dados, e gere o manifesto de hashes em um ambiente de laboratório.
5. Reexecute o teste de contas privilegiadas sem MFA com os dados do arquivo 3 e redija o papel de trabalho com conclusão.
6. Leia um relatório SOC 2 público ou fictício e preencha a lista de leitura (tipo, período, escopo, opinião, exceções, CUECs e subcontratados); mapeie três CUECs a controles próprios (arquivo 5).
7. Redija um achado completo (critério, condição, causa, efeito e recomendação) para "chaves privilegiadas de longa duração", classifique a severidade e escreva a resposta esperada da gestão (arquivo 6).
8. Com os dados do arquivo 6, execute as consultas de achados vencidos e de reincidência e escreva uma síntese de 5 linhas para o comitê.
9. Proponha 8 testes contínuos para a nuvem (arquivo 7), com fonte, frequência e fluxo de tratamento das exceções.
10. Revise criticamente o caso 4: liste os controles de acesso e de scripts que evitariam o incidente e escreva um procedimento de acessos de auditoria.

Use somente dados sintéticos ou autorizados, ambientes de laboratório e funções de leitura aprovadas.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Qual a diferença entre auditoria e teste de intrusão? | A auditoria avalia o desenho e a eficácia dos controles frente a critérios, com independência e relatório; o teste de intrusão verifica a exploração técnica, podendo fornecer evidências |
| Qual o papel da terceira linha no Modelo de Três Linhas? | Avaliar de forma independente e objetiva a governança, a gestão de riscos e os controles, reportando ao órgão de governança |
| Qual a diferença entre teste de desenho e de eficácia? | O de desenho verifica se o controle, se operado, mitiga o risco; o de eficácia verifica se operou de forma consistente no período |
| Por que a completude da população é essencial? | Porque conclusões amostrais só valem para a população da qual a amostra foi extraída |
| O que é um CUEC e por que importa? | Controle complementar do usuário: controle que o cliente deve operar para que os controles do provedor funcionem |
| Por que o relatório Tipo II é mais útil que o Tipo I? | Testa a eficácia operacional em um período, e não apenas o desenho em uma data |
| Como estruturar um achado? | Critério, condição, causa, efeito e recomendação, com evidências |
| Por que verificar a correção por reexecução? | Para confirmar que o risco foi tratado, e não apenas que a gestão declarou a conclusão |
| Quais as vantagens da auditoria contínua? | Cobertura da população completa, detecção precoce, menos trabalho manual e foco na análise |
| Que cuidado ter na coleta de evidências em nuvem? | Acesso somente leitura com privilégio mínimo, rastreabilidade, integridade (hash) e minimização de dados sensíveis |

## 9. Casos de uso corporativos

- Treinamento de auditores internos, de equipes de segurança e de gestores sobre auditoria em nuvem.
- Revisão crítica da metodologia de auditoria, com foco em população, evidências e causa raiz.
- Base para os estudos de caso finais (pasta 30).

## 10. Normas e frameworks relevantes

- ISO 19011:2018; ISO/IEC 27007:2020; ISO/IEC TS 27008:2019; ISO/IEC 27001:2022
- IIA (Três Linhas e Normas Globais); ISACA ITAF e COBIT 2019; AICPA SOC 2; CSA CCM v4 e STAR
- LGPD; Resolução CMN 4.893/2021; Resolução BCB 85/2021

## 11. Referências

- ISO. ISO 19011:2018; ISO/IEC TS 27008:2019.
- IIA. Normas Globais de Auditoria Interna.
- Arquivos 1 a 7 desta pasta.
