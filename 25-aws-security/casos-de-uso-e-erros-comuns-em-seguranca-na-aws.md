# Casos de Uso e Erros Comuns em Segurança na AWS

> **Objetivo pedagógico:** consolidar o aprendizado de segurança na AWS com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: o bucket aberto por uma política

| Item | Descrição |
|---|---|
| Situação | Uma equipe criou um bucket com relatórios de clientes e, para compartilhar com um parceiro, aplicou uma política com `Principal: "*"`, após desabilitar o bloqueio de acesso público **em nível do bucket** |
| Incidente | Um pesquisador de segurança encontrou o bucket por busca de nomes e notificou a empresa; os registros de acesso mostravam leituras de origens desconhecidas por 11 dias |
| Causas | Bloqueio de acesso público não imposto em nível de conta; ausência de SCP que impedisse a desabilitação; sem alerta de `PutBucketPolicy` e de `DeletePublicAccessBlock`; compartilhamento sem processo |
| Resposta | Bloqueio de acesso público imediato, análise dos registros e dos eventos de dados, avaliação de notificação |
| Correções | Bloqueio de acesso público em todas as contas, protegido por SCP; RCP de perímetro de dados; compartilhamento com parceiros por **URLs pré-assinadas de curta duração** ou por pontos de acesso e papéis; alertas AWS-007 |

**Lição:** o bloqueio de acesso público deve ser **imposto pela organização**, e não deixado à escolha de cada equipe.

## 2. Caso 2: a chave de CI e as regiões esquecidas

| Item | Descrição |
|---|---|
| Situação | Um usuário IAM de integração contínua tinha chaves de acesso de longa duração e a política `PowerUserAccess`; as chaves estavam em variáveis de um repositório |
| Incidente | As chaves vazaram; o atacante lançou centenas de instâncias de mineração em 9 regiões não usadas, onde GuardDuty e CloudTrail alertas não eram monitorados; o custo foi percebido na fatura |
| Causas | Chaves de longa duração; privilégio amplo; GuardDuty habilitado apenas na região principal; sem SCP de regiões permitidas; sem alertas de custo e de uso |
| Resposta | Desativação da chave, encerramento das instâncias, análise do CloudTrail em todas as regiões e contato com o suporte da AWS sobre os custos |
| Correções | Federação OIDC para o pipeline, com papel mínimo por ambiente; SCP de regiões permitidas; GuardDuty e CloudTrail em **todas** as regiões; alertas AWS-004 e AWS-012; alarmes de orçamento |

**Lição:** serviços de segurança devem cobrir **todas as regiões**, e o acesso de pipelines deve usar **credenciais temporárias**.

## 3. Caso 3: do SSRF às credenciais da instância

| Item | Descrição |
|---|---|
| Situação | Uma aplicação web em EC2 permitia a um usuário informar uma URL para importação de imagens, sem validar o destino; as instâncias aceitavam **IMDSv1** e usavam um perfil com acesso amplo ao S3 |
| Incidente | Um atacante forçou a aplicação a consultar o serviço de metadados, obteve credenciais temporárias do papel e listou e copiou dados de buckets de outras aplicações |
| Causas | Falta de validação de URLs (SSRF); IMDSv1; papel com privilégio excessivo; ausência de políticas de bucket com `aws:SourceVpce`; sem detecção de uso das credenciais fora da instância |
| Resposta | Revogação das sessões do papel, correção da aplicação, IMDSv2 obrigatório e análise de acessos nos registros de dados |
| Correções | **IMDSv2 obrigatório** por política declarativa; validação de destinos e bloqueio de endereços internos na aplicação; papéis mínimos por aplicação; condições de rede nas políticas de dados; alerta AWS-014 (GuardDuty) |

**Lição:** vulnerabilidades de aplicação e **configurações de nuvem** se combinam: IMDSv2 e privilégio mínimo reduzem o impacto.

## 4. Caso 4: a SCP que bloqueou a resposta ao incidente

| Item | Descrição |
|---|---|
| Situação | A equipe de plataforma aplicou uma SCP que negava a modificação de grupos de segurança e de papéis em toda a organização, sem exceções |
| Problema | Durante um incidente de instância comprometida, a equipe de resposta não conseguiu **isolar a instância** nem ajustar permissões, pois o papel de resposta estava sujeito à SCP; a contenção atrasou 2 horas até a remoção temporária da política |
| Causas | Sem exceção para papéis de segurança e de resposta; política não testada em UO de laboratório; sem exercício de resposta que a exercitasse |
| Correções | Condição `ArnNotLike` para papéis de plataforma e de segurança, **papel de emergência** de resposta documentado, testes em UO de laboratório e **exercícios** que validam o acesso de resposta |

**Lição:** barreiras preventivas devem preservar a **capacidade de resposta**; teste-as em exercícios.

## 5. Caso 5: a tentativa de apagar os registros

| Item | Descrição |
|---|---|
| Situação | Um atacante com acesso a uma conta de carga tentou **parar a trilha** e excluir o bucket de registros para ocultar suas ações |
| Resultado | A trilha era **organizacional**, gravada em uma conta de arquivamento separada com **Object Lock** e validação de integridade; a SCP de proteção negou `StopLogging` e `DeleteTrail`, e o alerta AWS-003 disparou em 2 minutos; os registros permaneceram íntegros e sustentaram a investigação |
| Fatores de sucesso | Conta de arquivamento isolada; imutabilidade; SCP de proteção; alertas; GuardDuty em todas as regiões |
| Aprendizado | A **arquitetura de contas** e a imutabilidade dos registros determinam se a investigação será possível |

**Lição:** registros em **conta separada e imutável** preservam as evidências mesmo com a conta de carga comprometida.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Poucas contas, com produção e desenvolvimento misturados | Raio de impacto amplo | Estrutura de contas e UOs pela SRA |
| Conta raiz sem MFA, com chaves ou sem alerta | Comprometimento total da conta | MFA resistente a phishing, sem chaves e alerta de uso |
| Usuários IAM e chaves de acesso de longa duração | Vazamento e uso indevido persistente | Identity Center, papéis e federação OIDC |
| Políticas com `*` em ações e recursos | Escalonamento e acesso excessivo | Privilégio mínimo, Access Analyzer e verificações no pipeline |
| Bloqueio de acesso público do S3 não imposto | Exposição de dados | Bloqueio em conta, protegido por SCP |
| IMDSv1 habilitado | Roubo de credenciais por SSRF | IMDSv2 obrigatório por política declarativa |
| Serviços de segurança apenas na região principal | Abuso em regiões não monitoradas | Habilitar em todas as regiões e restringir regiões por SCP |
| CloudTrail por conta, sem conta de arquivamento e sem imutabilidade | Registros apagáveis | Trilha organizacional em conta separada, com Object Lock |
| SCPs sem testes e sem exceções para a resposta | Interrupções e bloqueio da contenção | UO de laboratório, exceções e exercícios |
| Relações de confiança sem condições | Assunção de papéis por contas não autorizadas | `aws:PrincipalOrgID`, identificador externo e MFA |
| Chaves do KMS sem políticas mínimas e sem alertas | Acesso indevido ou perda de dados | Políticas com administradores e usuários separados; alertas |
| Bancos publicamente acessíveis e sem criptografia | Exposição de dados | Sub-redes isoladas, criptografia e autenticação do IAM |
| Portas de administração abertas à internet | Força bruta e exploração | Session Manager e Firewall Manager |
| Funções Lambda com URL sem autenticação | Invocação pública | `AuthType = AWS_IAM`, WAF e validação |
| Backups sem imutabilidade e na mesma conta | Perda total em um ransomware | Vault Lock e conta de recuperação |
| Achados do GuardDuty e do Security Hub sem donos e sem prazos | Postura estagnada | Roteamento por etiquetas, metas e indicadores |
| Alterações manuais no console em produção | Deriva e falhas | IaC como caminho único, detecção de deriva e políticas |

## 7. Exercícios práticos

1. Em uma organização de laboratório, crie uma UO de testes, anexe a SCP de regiões permitidas (arquivo 2) e verifique o efeito com um usuário de teste (arquivos 2 e 3).
2. Habilite o bloqueio de acesso público do S3 em nível de conta e escreva uma SCP que impeça a sua remoção; teste com um papel comum e com o papel de plataforma (arquivos 3 e 4).
3. Escreva o modelo do CloudFormation do bucket seguro (arquivo 3), valide com `cfn-guard` e `aws cloudformation validate-template` e introduza uma falha para observar a detecção.
4. Configure o IAM Identity Center (em conta de laboratório) com um conjunto de permissões de leitura e outro de administração temporária; revise o registro de uso (arquivo 2).
5. Use o IAM Access Analyzer para identificar um acesso externo criado propositalmente (por exemplo, um bucket compartilhado com outra conta) e remova-o (arquivo 2).
6. Crie uma instância com IMDSv1 em laboratório, detecte-a com `describe-instances` e corrija com `HttpTokens=required` (arquivo 6).
7. Habilite o CloudTrail e o GuardDuty em uma conta de laboratório e execute as consultas AWS-001, AWS-003 e AWS-004 no Athena (arquivo 7).
8. Com os dados sintéticos dos arquivos 3 e 7, execute as consultas em DuckDB e escreva um relatório de uma página com ações priorizadas.
9. Desenhe uma arquitetura com Transit Gateway, VPC de inspeção com Network Firewall, endpoints de VPC para S3 e KMS e CloudFront com WAF; liste os controles e as verificações (arquivo 5).
10. Elabore o playbook de "chave de acesso comprometida" para a AWS, com triagem, contenção, erradicação, recuperação e comunicação (arquivo 7; pasta 22).

Use somente contas de laboratório, ativos próprios ou autorizados e dados sintéticos nos exercícios técnicos.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Por que a conta é um limite de segurança importante na AWS? | Isola identidade, recursos e cotas, limitando o raio de impacto; por isso se usam muitas contas em UOs |
| Qual a diferença entre uma SCP e uma RCP? | A SCP limita as permissões máximas das identidades das contas-membro; a RCP limita as permissões máximas sobre recursos de serviços suportados |
| Uma SCP concede permissões? | Não; apenas define o teto, e a permissão ainda depende de políticas de identidade ou de recurso |
| Por que evitar chaves de acesso de longa duração? | Vazam e persistem; devem ser substituídas por papéis, Identity Center e federação OIDC |
| O que o IMDSv2 mitiga? | O roubo de credenciais da instância por SSRF e por requisições simples ao serviço de metadados |
| Por que habilitar GuardDuty e CloudTrail em todas as regiões? | Para detectar abuso em regiões não usadas, onde atacantes costumam operar |
| Qual a função do Object Lock e da conta de arquivamento de registros? | Garantir que os registros não possam ser alterados ou apagados, mesmo com contas de carga comprometidas |
| Para que serve o IAM Access Analyzer? | Identificar acesso externo e não utilizado e validar políticas, reduzindo exposição e privilégios |
| O que o Vault Lock do AWS Backup faz? | Torna o cofre imutável, impedindo a exclusão e a alteração da retenção dos backups |
| Que indicadores mostram um programa eficaz na AWS? | Cobertura de SCPs, contas raiz protegidas, chaves de longa duração, acesso público, IMDSv1, cobertura de serviços de segurança, conformidade com o FSBP e tempos de resposta |

## 9. Casos de uso corporativos

- Treinamento de equipes de plataforma, identidade, segurança e desenvolvimento sobre segurança na AWS.
- Diagnóstico de maturidade da segurança na AWS por domínio (identidade, governança, dados, rede, cargas e operação) e plano de evolução.
- Base de comparação com as pastas de Azure (24) e Google Cloud (26).

## 10. Normas e frameworks relevantes

- AWS Security Reference Architecture; AWS FSBP; CIS AWS Foundations Benchmark; AWS Well-Architected Framework (pilar de segurança)
- NIST SP 800-53 Rev. 5; ISO/IEC 27017:2015; CSA CCM v4; MITRE ATT&CK for Cloud
- LGPD; Resolução CMN 4.893/2021; Resolução BCB 85/2021

## 11. Referências

- AWS. Documentação de IAM, Organizations, Control Tower, GuardDuty e Security Hub (versões vigentes).
- CIS. CIS Amazon Web Services Foundations Benchmark.
- Arquivos 1 a 7 desta pasta.
