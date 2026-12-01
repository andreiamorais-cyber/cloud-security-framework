# Casos de Uso e Erros Comuns em DevSecOps

> **Objetivo pedagógico:** consolidar o aprendizado de DevSecOps com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: o fluxo de trabalho que vazou as credenciais de produção

| Item | Descrição |
|---|---|
| Situação | Um repositório público de uma empresa tinha um fluxo de trabalho acionado por `pull_request_target`, que fazia o checkout do código do *pull request* e executava um script de testes, com acesso aos segredos do repositório |
| Incidente | Um colaborador externo enviou um *pull request* com um script de testes alterado, que enviou os segredos do repositório (inclusive uma chave de acesso de longa duração da nuvem) para um servidor externo; a chave foi usada para acessar um armazenamento de artefatos |
| Causas | Gatilho privilegiado executando código de fonte não confiável; segredos de longa duração acessíveis ao fluxo; ausência de revisão de alterações em fluxos; sem ambiente protegido |
| Resposta | Revogação e rotação das credenciais, análise dos acessos, remoção dos artefatos comprometidos e verificação de integridade dos pacotes publicados |
| Correções | Separação entre verificações sem privilégios (sem segredos) e etapas privilegiadas; federação OIDC com condições por repositório e ambiente; permissões mínimas; revisão obrigatória de `.github/workflows/`; análise estática dos fluxos |

**Lição:** código de fontes não confiáveis **nunca** deve executar com credenciais; o pipeline é parte do perímetro.

## 2. Caso 3: a ação de terceiros que mudou sem aviso

| Item | Descrição |
|---|---|
| Situação | Dezenas de repositórios usavam uma ação de terceiros popular, referenciada por etiqueta de versão |
| Incidente | A conta do mantenedor foi comprometida, e a etiqueta passou a apontar para uma versão modificada que registrava variáveis de ambiente e as enviava para fora; os fluxos que usavam a ação expuseram segredos em suas execuções |
| Causas | Ações referenciadas por etiquetas mutáveis; ausência de lista de ações permitidas; segredos amplos nos fluxos; sem monitoramento de saída de rede dos executores |
| Resposta | Rotação de todos os segredos acessíveis nos fluxos afetados, revisão dos registros de execução e substituição da ação |
| Correções | Fixação por resumo (SHA) e atualização por *pull request* revisado; lista de ações permitidas; segredos por ambiente; executores com controle de saída |

**Lição:** etiquetas e ramos de terceiros são **mutáveis**; fixe por resumo e restrinja o que pode executar.

## 3. Caso 4: o pipeline que ninguém queria usar

| Item | Descrição |
|---|---|
| Situação | A equipe de segurança implantou um pipeline com várias ferramentas, todas bloqueando a qualquer achado, inclusive os antigos e os de baixa gravidade |
| Problema | O pipeline passou de 8 para 40 minutos; 70% dos bloqueios eram falsos positivos ou achados antigos; as equipes passaram a contornar o pipeline (repositórios paralelos e exceções amplas) e a pressionar pela retirada das verificações |
| Causas | Critérios sem calibração (bloquear tudo); ausência de distinção entre achado novo e passivo; sem paralelismo; sem canal de exceções e de feedback; sem envolvimento dos desenvolvedores |
| Resposta | Reestruturação: bloqueio apenas de achados novos e corrigíveis de gravidade alta e crítica; passivo com prazos; paralelismo e análise incremental; ajuste de regras; campeões de segurança |
| Resultado | Tempo mediano de 9 minutos; falsos positivos de 70% para 12%; adoção de 93% dos repositórios |

**Lição:** segurança que atrapalha demais **é contornada**; critérios proporcionais, rápidos e acionáveis são a base da adoção.

## 4. Caso 5: infraestrutura criada à mão e o estado perdido

| Item | Descrição |
|---|---|
| Situação | Parte da infraestrutura de uma plataforma era criada manualmente, e o estado do IaC ficava em arquivos locais de um engenheiro |
| Problema | Com a saída do engenheiro, o estado foi perdido; a reimplantação recriou recursos existentes, apagou regras de rede ajustadas manualmente e causou uma exposição temporária de um banco de dados |
| Causas | Estado local e sem controle; alterações manuais; ausência de detecção de deriva; sem revisão do plano antes da aplicação |
| Resposta | Reimportação de recursos ao estado, correção das regras e revisão da exposição |
| Correções | Estado remoto criptografado, com bloqueio e versionamento; alterações apenas por pipeline; política que nega alterações manuais; revisão obrigatória do plano; detecção de deriva |

**Lição:** o estado do IaC é um ativo crítico e sensível; **tudo por código, nada manual**.

## 5. Caso 6: a segurança que acelerou a entrega

| Item | Descrição |
|---|---|
| Situação | Uma empresa substituiu o comitê semanal de mudanças por classificação por risco: mudanças padrão (baixo risco, com verificações aprovadas) seguiam por evidências automáticas; apenas as de alto risco passavam por revisão humana |
| Resultado | 82% das mudanças aprovadas automaticamente, com evidências geradas pelo pipeline; revisores concentrados nas mudanças de identidade, rede, chaves e pipelines; frequência de implantação de semanal para diária e taxa de falhas reduzida em 45% |
| Fatores de sucesso | Critérios claros de classificação; verificações automáticas confiáveis; separação de funções por proteção de ramos; reversão rápida |

**Lição:** DevSecOps bem feito **melhora a segurança e a velocidade** ao mesmo tempo, automatizando o repetível e concentrando o julgamento humano onde ele agrega valor.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Tratar a segurança como etapa final | Descoberta tardia, correção cara e atrasos | Verificações em cada alteração (shift-left) |
| Ferramentas sem critérios calibrados (bloquear tudo) | Rejeição, contornos e pipelines paralelos | Bloquear o novo e corrigível; passivo com prazos; modo de aviso para novas regras |
| Pipeline lento e barulhento | Perda de adesão | Paralelismo, análise incremental, ajuste de regras e metas de tempo |
| Pipeline sem proteção (credenciais estáticas e permissões amplas) | Comprometimento da produção por meio do pipeline | OIDC, permissões mínimas, ambientes protegidos e executores efêmeros |
| Gatilhos privilegiados executando código não confiável | Roubo de segredos e de credenciais | Separar fluxos sem e com privilégios |
| Injeção de entradas externas em comandos de fluxos | Execução arbitrária no pipeline | Variáveis de ambiente e análise estática dos fluxos |
| Ações e dependências por etiquetas mutáveis | Cadeia de suprimentos comprometida | Fixação por resumo, lista de permitidas e atualização revisada |
| Segredos de longa duração no pipeline e no repositório | Vazamento persistente | Federação, cofres, ganchos e varredura de segredos |
| Regras de proteção de ramo sem se aplicarem a administradores | Contornos silenciosos | Regras valendo para todos, com exceções registradas |
| Estado do IaC local, sem criptografia nem bloqueio | Perda e exposição de dados sensíveis | Estado remoto protegido |
| Alterações manuais em produção | Deriva e falhas de segurança | Pipeline como único caminho; detecção de deriva |
| Reconstruir por ambiente em vez de promover o mesmo artefato | O que foi testado não é o que roda | Artefato único, assinado e verificado |
| Dados reais em ambientes de teste | Vazamentos e problemas de privacidade | Dados sintéticos ou mascarados |
| Testes de segurança só ao final (testes de intrusão anuais) | Falhas descobertas tarde | Testes contínuos e testes de abuso |
| DAST ativo contra produção sem autorização | Danos e problemas legais | Homologação, autorização e limites |
| Medir apenas atividade (número de varreduras) | Falsa sensação de segurança | Métricas de risco, tempo e adoção, junto às de entrega |
| Segurança sem donos nas equipes | Achados sem tratamento | Responsabilidade compartilhada e campeões |
| Ignorar a experiência dos desenvolvedores | Resistência e contornos | Pesquisas, ajustes e via pavimentada |

## 7. Exercícios práticos

1. Em um repositório de laboratório, configure a proteção do ramo principal (pull request, revisão obrigatória e verificações exigidas), adicione um CODEOWNERS e verifique a configuração com a API da plataforma (arquivo 2).
2. Configure o pre-commit com gitleaks e Hadolint, tente fazer *commit* de um segredo falso e de um Dockerfile inseguro e observe os bloqueios (arquivo 2).
3. Escreva uma regra do Semgrep que detecte uma prática insegura do seu contexto (por exemplo, SQL por concatenação), com exemplos positivos e negativos (arquivo 2).
4. Monte um fluxo de trabalho de CI com segredos, SAST, SCA, IaC e varredura de imagem, com permissões mínimas, e defina os critérios de bloqueio (arquivo 3).
5. Reescreva um fluxo de trabalho com injeção por entradas externas para usar variáveis de ambiente e execute actionlint e zizmor para verificar (arquivo 4).
6. Configure a federação OIDC entre uma plataforma de CI e uma conta de nuvem de laboratório, com a condição de `sub` restrita a um repositório e um ambiente, e confirme que outro repositório não consegue assumir o papel (arquivo 4).
7. Crie um módulo de IaC seguro por padrão (armazenamento com bloqueio de acesso público e criptografia), uma política em Rego que o verifique e execute o Checkov e o Conftest sobre o plano (arquivo 5).
8. Escreva três testes de abuso (por exemplo, autorização por objeto, ausência de token e identificador malformado) e execute-os em um ambiente de homologação de laboratório (arquivo 6).
9. Com os dados sintéticos dos arquivos 3 e 7, execute as consultas em DuckDB e escreva um relatório de uma página com as ações recomendadas.
10. Faça uma autoavaliação com o OWASP DSOMM (ou SAMM) de um contexto real ou fictício, identifique três atividades de maior valor e planeje o roteiro dos próximos 6 meses (arquivo 7).

Use somente ambientes de laboratório, ativos próprios ou autorizados e dados sintéticos nos exercícios técnicos.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| O que é DevSecOps? | Integrar a segurança a todo o ciclo de desenvolvimento e de operação, de forma automatizada e compartilhada, com feedback rápido |
| O que diferencia shift-left de shift-right? | Shift-left antecipa a segurança para as fases iniciais; shift-right valida e monitora em produção; são complementares |
| O que é uma via pavimentada? | Conjunto de modelos, módulos e serviços aprovados que tornam o caminho seguro o mais fácil |
| Por que bloquear apenas o achado novo e corrigível? | Evita bloquear por passivo existente e por problemas sem solução; o passivo vai para um plano com prazos |
| Por que o pipeline é um alvo de alto valor? | Tem acesso a código, segredos e produção; quem o controla pode inserir código malicioso ou implantar diretamente |
| Como eliminar credenciais estáticas do pipeline? | Com federação OIDC, em que a nuvem confia em tokens de curta duração do CI/CD, com condições por repositório e ambiente |
| Por que fixar ações de terceiros por resumo? | Etiquetas e ramos são mutáveis e podem ser redirecionados para código malicioso |
| Por que `pull_request_target` com código do PR é perigoso? | Executa com privilégios e segredos do repositório de destino sobre código não confiável |
| O que significa construir uma vez e implantar muitas? | O mesmo artefato testado, assinado e verificado é promovido entre ambientes, com configuração separada |
| Quais métricas indicam um programa eficaz? | Adoção do pipeline padrão, cobertura de verificações, tempo de correção, achados que chegam à produção, falsos positivos, tempo do pipeline e métricas DORA |

## 9. Casos de uso corporativos

- Treinamento de equipes de desenvolvimento, de plataforma e de segurança em DevSecOps com exercícios práticos.
- Diagnóstico do programa (adoção, pipeline, entrega e métricas) e roteiro de evolução com DSOMM ou SAMM.
- Base para as pastas de resposta a incidentes, forense, ferramentas de nuvem e métricas (22 a 27).

## 10. Normas e frameworks relevantes

- NIST SP 800-218 (SSDF); NIST SP 800-204C e 800-204D; OWASP Top 10 CI/CD Security Risks; OWASP DSOMM e SAMM
- ISO/IEC 27002:2022 (8.25 a 8.32); SLSA; OpenSSF Scorecard; CISA e NSA, Defending CI/CD Environments
- Métricas DORA

## 11. Referências

- Souppaya, M.; Scarfone, K.; Dodson, D. NIST SP 800-218. 2022.
- OWASP. Top 10 CI/CD Security Risks; DSOMM; SAMM.
- NSA e CISA. Defending Continuous Integration/Continuous Delivery (CI/CD) Environments. 2023.
- Arquivos 1 a 7 desta pasta.
