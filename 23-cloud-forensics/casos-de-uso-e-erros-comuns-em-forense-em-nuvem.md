# Casos de Uso e Erros Comuns em Forense em Nuvem

> **Objetivo pedagógico:** consolidar o aprendizado de forense digital em nuvem com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: os registros que expiraram antes da investigação

| Item | Descrição |
|---|---|
| Situação | Uma empresa descobriu, por um aviso de terceiros, que uma conta de administrador de SaaS havia sido usada indevidamente cerca de 50 dias antes |
| Problema | Os registros de entrada e de auditoria do provedor de identidade tinham retenção padrão de 30 dias; os registros de auditoria do SaaS cobriam apenas 90 dias, mas sem exportação; os registros da aplicação já tinham sido sobrescritos; foi impossível determinar o vetor e o alcance do acesso |
| Causas | Ausência de prontidão forense; retenção padrão curta; sem exportação para armazenamento próprio; sem catálogo de fontes e de retenções |
| Resposta | Reconstrução parcial a partir de fontes residuais e de pedidos ao provedor; avaliação de notificação em modo conservador |
| Correções | Retenção estendida e exportação periódica dos registros críticos para armazenamento imutável; catálogo de fontes; teste de consultas retroativas |

**Lição:** sem registros, **não há investigação**; retenção e exportação são decididas **antes** do incidente.

## 2. Caso 2: a análise feita sobre o original

| Item | Descrição |
|---|---|
| Situação | Um analista montou o volume original de uma instância comprometida, com permissão de escrita, na própria instância de análise, para "ganhar tempo" |
| Problema | A montagem reaplicou o *journal* do sistema de arquivos e alterou metadados e horários; ferramentas gravaram arquivos temporários no volume; a defesa de um processo contestou a integridade da evidência, e o relatório perdeu valor probatório |
| Causas | Ausência de procedimento de montagem somente leitura; trabalho sobre o original sem cópia; sem resumo na coleta, impossibilitando provar a integridade |
| Resposta | Reanálise a partir do instantâneo original (ainda preservado) e documentação da falha |
| Correções | Montagem somente leitura obrigatória; resumos na coleta e antes de cada análise; ambiente de análise padronizado e treinado |

**Lição:** **nunca trabalhe sobre o original**, e prove a integridade com resumos desde a coleta.

## 3. Caso 3: a memória que se perdeu em um reinício

| Item | Descrição |
|---|---|
| Situação | Uma instância com suspeita de comprometimento foi reiniciada pela equipe de operações para "limpar" o problema |
| Problema | A memória foi perdida, incluindo os processos do atacante, as conexões e as chaves; restaram apenas o disco e os registros, e não foi possível identificar um componente que existia somente em memória |
| Causas | Ausência de playbook de coleta ao vivo; operações sem orientação de preservação; isolamento por reinício, e não por rede |
| Resposta | Análise com os dados restantes e documentação da limitação |
| Correções | Playbook: isolar por rede sem desligar, capturar memória e depois instantâneos; treinamento das equipes de operações; automação de preservação |

**Lição:** a ordem de volatilidade importa: **isolar sem desligar, capturar a memória e só depois decidir**.

## 4. Caso 4: o instantâneo que ninguém conseguia abrir

| Item | Descrição |
|---|---|
| Situação | O instantâneo de um volume criptografado foi preservado, mas a análise não pôde começar |
| Problema | O volume estava criptografado com uma chave gerenciada pelo cliente da conta de produção, e a conta forense não tinha permissão de uso da chave; a política da chave exigia aprovação de pessoas que estavam indisponíveis; perderam-se 14 horas |
| Causas | Compartilhamento de chaves não planejado; política de chave restritiva sem procedimento de emergência para forense; sem recriptografia na cópia |
| Resposta | Acionamento do procedimento de acesso emergencial à chave e recriptografia com a chave forense |
| Correções | Política de chaves prevendo o acesso de forense com aprovação ágil e registro; procedimento de recriptografia na cópia; testes em exercícios |

**Lição:** a **criptografia protege também contra a forense**; planeje as chaves e as permissões antes.

## 5. Caso 5: a cadeia de custódia que sustentou o relatório

| Item | Descrição |
|---|---|
| Situação | Uma investigação interna de uso indevido de dados por um prestador gerou ações disciplinares e contratuais |
| Boas práticas | Autorização do jurídico e do DPO; preservação com resumos; armazenamento imutável com acesso registrado; análise sobre cópias, com montagem somente leitura; linha do tempo integrada; relatório com fatos, métodos e limitações; revisão por pares |
| Resultado | O relatório foi aceito pelas partes e por um perito contratado pelo prestador, que não contestou a integridade; o caso foi resolvido por acordo |
| Aprendizado | A prontidão forense e a cadeia de custódia reduziram o risco jurídico e o custo da disputa |

**Lição:** o rigor técnico e documental **dá credibilidade** à investigação.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Não habilitar nem reter registros do plano de controle e da identidade | Investigação impossível ou parcial | Prontidão: registros centralizados, imutáveis e com retenção estendida |
| Confiar nas retenções padrão curtas | Evidências expiradas | Exportação periódica para armazenamento próprio |
| Analisar o original | Alteração e perda de credibilidade | Cópias verificadas e montagem somente leitura |
| Não calcular resumos na coleta | Impossível provar a integridade | Resumo imediato e verificação antes de cada uso |
| Reiniciar ou excluir antes de preservar | Perda de memória e de estado | Isolar sem desligar; capturar antes de qualquer reinício |
| Coletar apenas o que parece relevante agora | Falta de dados para novas hipóteses | Exportar registros brutos do período, e não apenas consultas filtradas |
| Armazenar evidências na estação do analista ou em locais sem controle | Perda, vazamento e quebra de custódia | Conta forense isolada com armazenamento imutável |
| Sem registro de custódia | Evidência questionável | Registro desde a primeira ação |
| Usar ferramentas do sistema suspeito | Resultados manipuláveis | Ferramentas confiáveis, verificadas e de fonte externa |
| Ignorar a criptografia e as chaves | Evidências inacessíveis | Planejar chaves e permissões de forense |
| Ignorar horários e fusos | Linha do tempo incorreta | UTC, verificação de desvios e normalização |
| Confiar em horários de arquivos sem correlação | Vulnerável a manipulação de horários | Correlacionar com registros de nuvem e memória |
| Tratar dados de terceiros como se fossem coletados pelo investigador | Credibilidade e limitação não declaradas | Documentar a origem e declarar limitações |
| Segredos expostos em evidências e relatórios | Novo vazamento | Acesso restrito, mascaramento e minimização |
| Ignorar privacidade e base legal | Riscos regulatórios e trabalhistas | Envolver jurídico e DPO desde o início |
| Descartar evidências sem autorização ou reter indefinidamente | Riscos legais e de privacidade | Política de retenção e procedimento de descarte |
| Relatório sem distinguir fatos, inferências e hipóteses | Conclusões frágeis | Estrutura de relatório e revisão por pares |
| Nunca praticar a coleta | Erros e demoras na crise | Exercícios técnicos periódicos |

## 7. Exercícios práticos

1. Em uma conta de laboratório, crie um bucket de evidências com bloqueio de objetos em modo de governança, grave um arquivo de teste e tente excluí-lo e alterá-lo para observar o comportamento (arquivo 2).
2. Crie uma instância de laboratório, gere atividade simulada, crie instantâneos dos volumes, copie-os a uma conta forense de laboratório (recriptografando) e monte o volume somente leitura em uma instância de análise (arquivos 3 e 5).
3. Capture a memória de uma instância de laboratório com uma ferramenta apropriada, calcule o resumo e liste os processos e as conexões com o Volatility 3 (arquivos 3 e 5).
4. Preserve, com resumos, os registros de plano de controle de uma identidade de teste do último período, valide a integridade da trilha e redija uma nota sobre as retenções padrão de cada fonte do seu provedor (arquivo 4).
5. Gere um bodyfile e uma linha do tempo com o Sleuth Kit de uma imagem de laboratório, e execute a consulta em DuckDB do arquivo 5 com dados sintéticos para filtrar a janela do incidente.
6. Em um cluster de laboratório, simule um pod suspeito, colete as evidências do arquivo 6 (definição, registros atuais e anteriores, eventos e RBAC) e calcule os resumos.
7. Baixe e compare o pacote de uma função de laboratório com o artefato do pipeline (resumo do código) e documente o resultado (arquivo 6).
8. Preencha um registro de custódia completo para três evidências de laboratório e execute a consulta de verificação do arquivo 7 com os dados sintéticos para identificar falhas.
9. Redija um relatório forense de 3 páginas para um incidente fictício, com resumo executivo, linha do tempo, achados, limitações e recomendações (arquivo 7).
10. Planeje um exercício técnico semestral de coleta forense em nuvem: cenário, equipe, ferramentas, critérios de sucesso e métricas (arquivos 2 e 7).

Use somente ambientes de laboratório, ativos próprios ou autorizados e dados sintéticos nos exercícios técnicos.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Qual a diferença entre resposta a incidentes e forense? | A resposta busca conter e restaurar rapidamente; a forense busca entender e comprovar com rigor, preservando evidências |
| Por que a prontidão forense é essencial em nuvem? | Muitas evidências são efêmeras ou têm retenção curta; sem registros, exportação e preservação prévias, elas deixam de existir |
| Qual a ordem de volatilidade em IaaS? | Metadados e estado do plano de controle, memória, tráfego de rede, discos e registros, e depois imagens e configurações |
| Por que montar os volumes somente leitura? | Evitar qualquer alteração (inclusive reaplicação do journal) e preservar a integridade |
| Para que servem os resumos criptográficos? | Provar que a evidência não foi alterada desde a coleta |
| O que é cadeia de custódia? | A documentação cronológica de quem teve a evidência, quando, onde e por quê, do reconhecimento ao descarte |
| Por que usar armazenamento imutável e conta forense isolada? | Proteger as evidências contra alteração e exclusão, inclusive por quem comprometeu as contas de produção |
| Por que a criptografia pode dificultar a forense? | As evidências criptografadas exigem acesso às chaves; as permissões e os procedimentos devem ser planejados |
| O que registrar sobre dados fornecidos pelo provedor? | Que são dados de terceiros, a data, a forma de obtenção e as limitações de verificação |
| O que deve conter um relatório forense? | Resumo executivo, escopo, evidências, método, linha do tempo, achados, limitações, conclusões, recomendações e anexos |

## 9. Casos de uso corporativos

- Treinamento de equipes de resposta, de forense, jurídica e de privacidade em exercícios técnicos de coleta e de análise.
- Diagnóstico de prontidão forense (registros, retenção, conta forense, procedimentos e custódia) e plano de evolução.
- Base para as pastas de segurança específica por provedor (24 a 26).

## 10. Normas e frameworks relevantes

- ISO/IEC 27037, 27041, 27042 e 27043; NIST SP 800-86; NIST IR 8006; RFC 3227; NIST SP 800-53 Rev. 5 (IR-4, AU-9 e AU-11)
- Código de Processo Penal, arts. 158-A a 158-F; Lei 12.965/2014; Lei 13.709/2018
- ISO/IEC 27002:2022 (5.28); MITRE ATT&CK for Cloud

## 11. Referências

- Kent, K. et al. NIST SP 800-86. 2006.
- ISO/IEC 27037:2012 e ISO/IEC 27043:2015.
- Brezinski, D.; Killalea, T. RFC 3227. 2002.
- Arquivos 1 a 7 desta pasta.
