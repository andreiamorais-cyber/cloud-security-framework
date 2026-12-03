# Casos de Uso e Erros Comuns em Segurança no Azure

> **Objetivo pedagógico:** consolidar o aprendizado de segurança no Azure com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: a chave de conta de armazenamento que abriu tudo

| Item | Descrição |
|---|---|
| Situação | Uma aplicação acessava uma conta de armazenamento com dados de clientes usando a **chave de acesso da conta**, copiada para um arquivo de configuração em um repositório |
| Incidente | A chave foi exposta em um repositório público; um atacante a usou para listar e copiar dados, sem deixar rastros por identidade (a chave da conta não identifica quem acessa) |
| Causas | Chave compartilhada habilitada; segredo em repositório; ausência de rede privada e de alertas de acesso em volume; registros de armazenamento desabilitados |
| Resposta | Rotação das chaves, análise dos registros disponíveis (limitados) e avaliação de notificação |
| Correções | Chave compartilhada desabilitada e acesso pelo Entra ID com identidade gerenciada; acesso privado; registros de armazenamento habilitados; política `Deny` para novas contas com chave compartilhada |

**Lição:** chaves de conta dão **poder total sem rastreabilidade**; use identidades do Entra, acesso privado e registros.

## 2. Caso 2: a entidade de serviço com Proprietário na assinatura

| Item | Descrição |
|---|---|
| Situação | O pipeline de implantação usava uma entidade de serviço com a função de **Proprietário** na assinatura de produção e um segredo de 2 anos de validade armazenado como segredo do repositório |
| Incidente | O segredo vazou por um fluxo de trabalho comprometido; o atacante criou máquinas virtuais de mineração, uma identidade de acesso persistente e concedeu a si mesmo funções adicionais |
| Causas | Privilégio excessivo; segredo de longa duração; ausência de federação; sem alerta de atribuição de funções e de criação de credenciais |
| Resposta | Desabilitação da entidade de serviço, remoção das atribuições e dos recursos do atacante, revisão do Activity Log e dos registros do Entra |
| Correções | Credenciais **federadas** (sem segredos) com funções mínimas por ambiente; PIM para atribuições; alertas AZ-001 e AZ-009; política de regiões permitidas |

**Lição:** **Proprietário em pipelines com segredos estáticos** é uma combinação de alto risco; use federação e privilégio mínimo.

## 3. Caso 3: o administrador excluído do acesso condicional

| Item | Descrição |
|---|---|
| Situação | Para evitar bloqueios, a equipe excluiu duas contas de administrador (as de "emergência") de **todas** as políticas de acesso condicional, mas as usava no dia a dia por conveniência |
| Incidente | As credenciais de uma dessas contas foram obtidas por *phishing*; sem MFA exigido, o atacante entrou como Administrador Global e alterou políticas e métodos de autenticação |
| Causas | Contas de emergência usadas rotineiramente; exclusões amplas sem monitoramento; sem alerta de uso; sem MFA resistente a phishing |
| Resposta | Acionamento das demais contas, revogação de sessões, restauração das políticas e revisão completa do locatário |
| Correções | Contas de emergência exclusivas, com credenciais fortes (chaves FIDO2) e **alerta imediato** em qualquer uso; administradores diários elegíveis por PIM e com MFA resistente a phishing; alertas AZ-010 e AZ-011 |

**Lição:** contas de emergência **só para emergências**, monitoradas e protegidas; exclusões de acesso condicional são alvos preferenciais.

## 4. Caso 4: a política `Deny` que travou as implantações

| Item | Descrição |
|---|---|
| Situação | A equipe de plataforma atribuiu, direto em `Deny`, uma política que negava contas de armazenamento sem ponto de extremidade privado, em todas as assinaturas |
| Problema | Pipelines de várias equipes falharam por horas; o processo de criação do ponto de extremidade privado não estava automatizado, e pedidos de exceção sobrecarregaram a equipe |
| Causas | Introdução em `Deny` sem `Audit`; sem comunicação prévia; sem módulos que criassem os pontos de extremidade privados; sem processo de isenção |
| Resposta | Retorno ao modo `Audit`, módulos de IaC com ponto de extremidade privado integrado, comunicação com prazo e processo de isenção com expiração |
| Resultado | Reintrodução em `Deny` após 6 semanas, sem interrupções |

**Lição:** políticas preventivas exigem **introdução gradual, módulos que facilitem o caminho seguro e processo de isenção**.

## 5. Caso 5: o cofre de chaves que sobreviveu à exclusão

| Item | Descrição |
|---|---|
| Situação | Um atacante com uma identidade de administrador comprometida excluiu o Key Vault de chaves de criptografia de dados, esperando causar destruição de dados |
| Resultado | O cofre tinha **exclusão suave e proteção contra expurgo** habilitadas e um bloqueio `CanNotDelete`; o atacante não conseguiu expurgar as chaves, e a equipe recuperou o cofre; os alertas AZ-014 (remoção de bloqueio) e de exclusão de cofre dispararam em 3 minutos |
| Fatores de sucesso | Proteção contra expurgo; bloqueio; registros e alertas; PIM (a identidade comprometida não tinha atribuição permanente) |
| Aprendizado | Controles de **recuperação** e de **prevenção de destruição** mudam o resultado de um incidente |

**Lição:** proteção contra expurgo, bloqueios e backups imutáveis **limitam o dano** mesmo quando uma identidade privilegiada é comprometida.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Muitos Administradores Globais e Proprietários permanentes | Superfície de privilégio ampla | PIM, funções específicas e revisões de acesso |
| MFA ausente ou fraca para administradores | Comprometimento de contas de maior valor | MFA resistente a phishing por acesso condicional |
| Autenticação legada habilitada | Contorno de MFA | Bloquear por acesso condicional |
| Contas de emergência usadas rotineiramente ou sem monitoramento | Alvo fácil de atacantes | Uso exclusivo, credenciais fortes e alerta imediato |
| Entidades de serviço com segredos de longa duração e privilégios amplos | Uso indevido persistente | Identidades gerenciadas e federadas; funções mínimas |
| Consentimento de aplicativos sem governança | Phishing de consentimento e acesso a dados | Política de consentimento restrita e revisão |
| Chaves compartilhadas e SAS de conta de longa duração | Acesso sem rastreabilidade | Entra ID, SAS de delegação de usuário e expiração |
| Acesso público e por rede pública em PaaS | Exposição de dados | Private Link e políticas `Deny` |
| Portas de administração abertas à internet | Força bruta e exploração | Bastion e acesso just-in-time |
| Key Vault sem proteção contra expurgo, sem RBAC e com acesso público | Perda ou roubo de chaves | Proteção contra expurgo, RBAC e acesso privado |
| Políticas sem introdução gradual | Interrupções e rejeição | `Audit`, comunicação, módulos e isenções com prazo |
| Registros do Activity Log e do Entra sem exportação | Evidências expiradas (retenção curta) | Configurações de diagnóstico para o Log Analytics e armazenamento imutável |
| Defender for Cloud apenas em plano gratuito, sem donos nem prazos nas recomendações | Postura estagnada | Planos por criticidade, atribuição de donos e metas |
| IaC sem revisão do `what-if` e sem políticas | Mudanças inseguras em produção | Pipelines com revisão, verificação e federação |
| Alterações manuais no portal em produção | Deriva e falhas | Implantação por pipeline; política contra alterações manuais |
| Bloqueios e proteção contra exclusão ausentes em recursos críticos | Destruição acidental ou maliciosa | Bloqueios `CanNotDelete` e proteção contra expurgo |
| Ignorar a distinção entre funções do Entra e do Azure RBAC | Elevação inesperada de privilégios | Entender a elevação de acesso e monitorá-la |

## 7. Exercícios práticos

1. Em uma assinatura de laboratório, crie um grupo de gerenciamento, atribua a iniciativa do MCSB em `Audit` e analise o resultado de conformidade com `az policy state summarize` (arquivo 3).
2. Escreva a política que nega acesso público a *blobs* com parâmetro de efeito, atribua em `Audit`, crie recursos conformes e não conformes e depois mude para `Deny` e observe (arquivo 3).
3. Implante com Bicep uma conta de armazenamento segura por padrão (arquivo 3), execute `what-if` e verifique as propriedades com `az storage account show` (arquivo 4).
4. Configure o PIM (em um locatário de laboratório) com uma função elegível e uma ativação com aprovação e MFA; revise o histórico de ativações (arquivo 2).
5. Crie uma política de acesso condicional **em modo somente relatório** exigindo MFA para administradores e analise o impacto nos registros de entrada (arquivo 2).
6. Configure uma identidade gerenciada para uma VM ou um aplicativo de laboratório acessar um Key Vault (RBAC) sem segredos; depois remova o acesso e observe o erro (arquivos 2 e 4).
7. Habilite as configurações de diagnóstico de um recurso para um espaço de trabalho do Log Analytics e escreva consultas KQL para as detecções AZ-001, AZ-003 e AZ-009 (arquivo 7).
8. Com os dados sintéticos dos arquivos 3 e 7, execute as consultas em DuckDB e escreva um relatório de uma página com ações priorizadas.
9. Desenhe uma arquitetura hub e spokes com Azure Firewall, pontos de extremidade privados para armazenamento e banco, e Front Door com WAF; liste os controles e as verificações (arquivo 5).
10. Elabore o playbook de "entidade de serviço comprometida" para o Azure, com triagem, contenção, erradicação, recuperação e comunicação (arquivo 7; pasta 22).

Use somente assinaturas e locatários de laboratório, ativos próprios ou autorizados e dados sintéticos nos exercícios técnicos.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Qual a diferença entre funções do Entra ID e funções do Azure RBAC? | As do Entra administram o diretório e a identidade; as do Azure RBAC administram recursos do Azure; são planos distintos, e o Administrador Global pode elevar o acesso ao Azure |
| Para que serve o PIM? | Atribuir funções de forma elegível e ativá-las sob demanda, com tempo limitado, justificativa, MFA e aprovação |
| Por que desabilitar chaves compartilhadas em armazenamento? | Dão poder total sem rastreabilidade por identidade; deve-se usar o Entra ID e RBAC |
| O que é uma identidade gerenciada? | Identidade que o Azure emite e gira automaticamente para uma carga, evitando segredos |
| Quais são os principais efeitos do Azure Policy? | `Audit`, `AuditIfNotExists`, `Deny`, `Modify`, `DeployIfNotExists` e `Disabled` |
| Por que iniciar uma política em `Audit` antes de `Deny`? | Para medir o impacto, corrigir violações e comunicar, evitando interrupções |
| Qual a vantagem do Private Link em relação aos pontos de extremidade de serviço? | O serviço passa a ser acessado por um endereço privado e o acesso público pode ser desabilitado |
| Por que a retenção padrão do Activity Log e dos registros do Entra exige atenção? | É curta; sem exportação para o Log Analytics e armazenamento, a evidência pode expirar antes da investigação |
| O que a proteção contra expurgo do Key Vault faz? | Impede a exclusão permanente de itens e do cofre durante o período de retenção |
| Que indicadores mostram um programa eficaz no Azure? | Cobertura de políticas, permanentes privilegiados, MFA, segredos de longa duração, acesso público, cobertura do Defender e dos registros, pontuação segura e tempos de resposta |

## 9. Casos de uso corporativos

- Treinamento de equipes de plataforma, identidade, segurança e desenvolvimento sobre segurança no Azure.
- Diagnóstico de maturidade da segurança no Azure por domínio (identidade, governança, dados, rede, cargas e operação) e plano de evolução.
- Base para as pastas de AWS e Google Cloud (25 e 26), com comparação de equivalências entre provedores.

## 10. Normas e frameworks relevantes

- Microsoft Cloud Security Benchmark; CIS Microsoft Azure Foundations Benchmark; Azure Well-Architected Framework; Cloud Adoption Framework
- NIST SP 800-53 Rev. 5; ISO/IEC 27017:2015; CSA CCM v4; MITRE ATT&CK for Cloud
- LGPD; Resolução CMN 4.893/2021; Resolução BCB 85/2021

## 11. Referências

- Microsoft. Documentação do Azure, do Microsoft Entra, do Defender for Cloud e do Microsoft Sentinel (versões vigentes).
- CIS. CIS Microsoft Azure Foundations Benchmark.
- Arquivos 1 a 7 desta pasta.
