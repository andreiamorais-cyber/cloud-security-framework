# Casos de Uso e Erros Comuns em Segurança no Google Cloud

> **Objetivo pedagógico:** consolidar o aprendizado de segurança no Google Cloud com casos corporativos fictícios, os erros mais frequentes, suas consequências e a prevenção, exercícios práticos e perguntas de revisão.

Os casos são fictícios e destinados ao treinamento.

## 1. Caso 1: a chave JSON no repositório

| Item | Descrição |
|---|---|
| Situação | Uma conta de serviço de integração tinha a função Editor no projeto de produção, e sua chave JSON estava em um repositório |
| Incidente | A chave vazou; o atacante criou dezenas de VMs de mineração em regiões não usadas e copiou dados de buckets |
| Causas | Chave de longa duração; função básica ampla; sem restrição de regiões; Data Access desabilitado; sem alerta de criação de chaves e de instâncias |
| Resposta | Desabilitação da chave e da conta, remoção das instâncias e análise dos logs disponíveis (limitados) |
| Correções | Criação de chaves desabilitada por política organizacional; **Workload Identity Federation** no pipeline; funções mínimas; `gcp.resourceLocations`; Data Access nos serviços sensíveis; alertas GCP-002 e GCP-012 |

**Lição:** chaves de contas de serviço são credenciais de longa duração com alto privilégio: elimine-as.

## 2. Caso 2: o bucket público por herança de hábito

| Item | Descrição |
|---|---|
| Situação | Uma equipe criou um bucket com ACLs de objetos e concedeu leitura a `allUsers` para compartilhar relatórios com um parceiro |
| Incidente | Um pesquisador encontrou o bucket e notificou a empresa; os logs de acesso a dados não estavam habilitados, e não foi possível determinar quem acessou |
| Causas | Sem prevenção de acesso público imposta; acesso uniforme desabilitado; compartilhamento sem processo; sem Data Access |
| Correções | `storage.publicAccessPrevention` e `storage.uniformBucketLevelAccess` por política organizacional; compartilhamento por **URLs assinadas de curta duração** ou identidades federadas; Data Access nos buckets sensíveis; alerta GCP-007 |

**Lição:** a prevenção de acesso público deve ser **imposta pela organização**, e a **falta de logs** limita a investigação.

## 3. Caso 3: o perímetro que barrou a exfiltração

| Item | Descrição |
|---|---|
| Situação | Um atacante obteve credenciais de um desenvolvedor, com permissão de leitura em conjuntos de dados do BigQuery com dados pessoais |
| Resultado | Os projetos de dados estavam em um perímetro do **VPC Service Controls**; as tentativas de copiar dados para um projeto externo foram **bloqueadas**, e a violação gerou o alerta GCP-011 em minutos |
| Fatores de sucesso | Perímetro imposto após semanas em modo de teste; níveis de acesso por dispositivo e rede; regras de saída mínimas; alertas |
| Aprendizado | O perímetro mitigou o impacto **mesmo com credenciais válidas** |

**Lição:** o VPC Service Controls é uma barreira contra exfiltração por credenciais comprometidas, e deve ser introduzido com o modo de teste.

## 4. Caso 4: a política que quebrou os pipelines

| Item | Descrição |
|---|---|
| Situação | A equipe de plataforma aplicou, direto na organização, a restrição que exige CMEK em todos os serviços |
| Problema | Dezenas de pipelines e de implantações falharam por horas; as equipes não tinham chaves provisionadas e o processo de criação era manual |
| Causas | Sem modo de teste; sem comunicação; sem automação de chaves (Autokey ou módulos); sem processo de exceção por tags |
| Correções | Retorno ao modo de teste, módulos de IaC e Autokey para criar chaves, comunicação com prazo e exceções por tags, com reintrodução gradual por pasta |

**Lição:** restrições preventivas exigem **modo de teste, automação do caminho seguro e processo de exceção**.

## 5. Caso 5: o administrador sem chaves de segurança

| Item | Descrição |
|---|---|
| Situação | Um superadministrador usava a conta no dia a dia, com verificação em duas etapas por SMS |
| Incidente | A conta foi comprometida por *phishing* com interceptação de código; o atacante concedeu a si mesmo funções na organização e criou uma conta de serviço persistente |
| Causas | Superadministrador de uso diário; autenticação fraca; sem política de negação para ações críticas; sem alerta de alterações de IAM na organização |
| Correções | Superadministradores dedicados, com **chaves de segurança**; administração diária por contas com menor privilégio e acesso temporário; alertas GCP-001 e GCP-003; revisão trimestral |

**Lição:** as contas de maior privilégio exigem autenticação **resistente a phishing** e uso restrito.

## 6. Erros comuns, consequências e prevenção

| Erro | Consequência provável | Prevenção |
|---|---|---|
| Projetos sem hierarquia, com produção e testes misturados | Herança de governança ausente | Pastas e projetos por ambiente e função |
| Chaves de contas de serviço de longa duração | Vazamento e uso persistente | Desabilitar a criação; federação e contas anexadas |
| Funções básicas (Owner e Editor) amplamente usadas | Privilégio excessivo | Funções predefinidas, recomendador e negações |
| Contas padrão do Compute com função Editor | Escalonamento por VMs e funções | Contas dedicadas; restrição de concessões automáticas |
| Superadministradores de uso diário e com autenticação fraca | Comprometimento total | Contas dedicadas e chaves de segurança |
| Acesso público a buckets e IP público em bancos | Exposição de dados | Políticas organizacionais de prevenção |
| Sem VPC Service Controls para dados críticos | Exfiltração com credenciais válidas | Perímetros, com modo de teste |
| Data Access desabilitado | Impossibilidade de investigar acessos a dados | Habilitar nos serviços sensíveis e agregar |
| Registros sem agregação, retenção e bloqueio | Evidências perdidas ou alteráveis | Coletores agregados e buckets com retenção bloqueada |
| Portas de administração abertas e VMs com IP externo | Força bruta e exploração | IAP, OS Login e IP privado |
| Restrições sem modo de teste e sem exceções | Interrupções e rejeição | Dry run, automação e exceções por tags |
| Cloud Run `allUsers` sem necessidade | Invocação pública | Exigir autenticação e entrada interna |
| Achados do SCC sem donos e prazos | Postura estagnada | Roteamento por labels, metas e indicadores |
| Alterações manuais no console em produção | Deriva e falhas | IaC como caminho único e validação de políticas |
| Sem projeto de recuperação e backups imutáveis | Perda total em ransomware | Backup and DR com cofre imutável |

## 7. Exercícios práticos

1. Em uma organização de laboratório, crie uma pasta de testes, aplique em **modo de teste** a restrição `storage.publicAccessPrevention` e analise as violações (arquivo 3).
2. Desabilite a criação de chaves de contas de serviço por política organizacional e verifique a política efetiva com `gcloud org-policies describe --effective` (arquivo 3).
3. Escreva o módulo Terraform do bucket seguro (arquivo 3), valide com `terraform validate` e Checkov e introduza uma falha para observar a detecção.
4. Configure a Workload Identity Federation para um pipeline de laboratório, com condição por repositório, e elimine a chave da conta de serviço (arquivo 2).
5. Crie uma política de negação para a destruição de versões de chaves, com exceção para um grupo, e teste com e sem o grupo (arquivo 2).
6. Crie um perímetro do VPC Service Controls em **modo de teste** para um projeto de dados e analise as violações geradas por acessos de fora (arquivo 5).
7. Habilite os logs de acesso a dados no Cloud Storage de um projeto e escreva os filtros GCP-001, GCP-002 e GCP-004 no Logging (arquivo 7).
8. Com os dados sintéticos do arquivo 3, execute as consultas em DuckDB e escreva um relatório de uma página com ações priorizadas.
9. Desenhe uma arquitetura com Shared VPC, Private Service Connect, Cloud Armor e VPC Service Controls; liste os controles e as verificações (arquivo 5).
10. Elabore o playbook de "conta de serviço comprometida" para o Google Cloud, com triagem, contenção, erradicação, recuperação e comunicação (arquivo 7; pasta 22).

Use somente organizações e projetos de laboratório, ativos próprios ou autorizados e dados sintéticos nos exercícios técnicos.

## 8. Perguntas de revisão

| Pergunta | Resposta esperada (resumo) |
|---|---|
| Qual é o principal limite de isolamento no Google Cloud? | O projeto, organizado em pastas, com políticas e permissões herdadas |
| Qual a diferença entre IAM e Organization Policy? | O IAM define quem pode fazer algo; a Organization Policy define o que pode ser configurado, independentemente de quem |
| Por que evitar chaves de contas de serviço? | São credenciais de longa duração que vazam; use contas anexadas, Workload Identity e federação |
| O que são políticas de negação do IAM? | Regras que negam permissões a principais e prevalecem sobre permissões concedidas |
| Para que serve o VPC Service Controls? | Criar perímetros ao redor de serviços e projetos para reduzir a exfiltração de dados, mesmo com credenciais válidas |
| Por que usar o modo de teste (dry run)? | Para medir o impacto de políticas e de perímetros antes de impô-los |
| Que logs de auditoria vêm desabilitados por padrão? | Os de acesso a dados (Data Access), exceto no BigQuery; devem ser habilitados nos serviços sensíveis |
| O que o Binary Authorization garante? | Que apenas imagens assinadas e atestadas sejam implantadas |
| Qual a vantagem do IAP e do OS Login? | Acesso administrativo por identidade e contexto, sem IP externo e sem chaves SSH |
| Que indicadores mostram um programa eficaz no Google Cloud? | Cobertura de políticas, chaves de contas de serviço, buckets e bancos públicos, cobertura de perímetros e de logs, conformidade com o CIS e tempos de resposta |

## 9. Casos de uso corporativos

- Treinamento de equipes de plataforma, identidade, segurança e desenvolvimento sobre segurança no Google Cloud.
- Diagnóstico de maturidade por domínio (identidade, governança, dados, rede, cargas e operação) e plano de evolução.
- Base de comparação entre Azure (24), AWS (25) e Google Cloud (26) na pasta de auditorias e de casos.

## 10. Normas e frameworks relevantes

- Google Cloud Architecture Framework; CIS Google Cloud Platform Foundation Benchmark
- NIST SP 800-53 Rev. 5; ISO/IEC 27017:2015 e 27018:2019; CSA CCM v4; MITRE ATT&CK for Cloud
- LGPD; Resolução CMN 4.893/2021; Resolução BCB 85/2021

## 11. Referências

- Google Cloud. Documentação de IAM, Organization Policy, VPC Service Controls e Security Command Center (versões vigentes).
- CIS. CIS Google Cloud Platform Foundation Benchmark.
- Arquivos 1 a 7 desta pasta.
