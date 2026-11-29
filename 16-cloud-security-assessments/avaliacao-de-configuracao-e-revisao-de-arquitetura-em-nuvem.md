# Avaliação de Configuração e Revisão de Arquitetura em Nuvem

> **Objetivo pedagógico:** executar avaliações de configuração e de arquitetura de forma sistemática: escolher os critérios (CIS Foundations Benchmarks, estruturas de boas práticas dos provedores e a linha de base da organização), usar contas de **somente leitura** e ferramentas de avaliação de código aberto, revisar identidade, rede, dados, registros e resiliência, conduzir a revisão de arquitetura com o modelo de ameaças, amostrar e validar evidências, e consolidar os desvios por severidade.

> **Segurança:** execute estas avaliações com autorização e com credenciais de **somente leitura**. Os comandos abaixo são de leitura e usam identificadores fictícios; confirme a sintaxe e as permissões na documentação vigente.

## 1. Critérios de avaliação

| Critério | Descrição | Uso |
|---|---|---|
| CIS Foundations Benchmarks (AWS, Azure e Google Cloud) | Recomendações de configuração segura, com níveis de perfil e de automação | Linha de base técnica independente |
| CIS Benchmarks de Kubernetes, Docker e Microsoft 365 | Complementos por tecnologia | Clusters, contêineres e SaaS |
| Estruturas de boas práticas dos provedores | AWS Well-Architected (pilar de segurança), Azure Well-Architected e Google Cloud Architecture Framework | Revisão de arquitetura |
| CSA CCM v4 | Matriz de controles de nuvem | Mapeamento de controles |
| Linha de base da organização (pasta 12, arquivo 3) | Controles BSL-01 a BSL-30 | Critério principal quando existe |
| Requisitos regulatórios e contratuais | Normas setoriais | Conformidade |

## 2. Acesso de avaliação: somente leitura

| Provedor | Permissões de leitura usuais (referência) |
|---|---|
| AWS | Políticas gerenciadas de auditoria e de visualização, como `SecurityAudit` e `ViewOnlyAccess`; para avaliações de identidade, o Access Analyzer |
| Azure | Funções `Reader` e `Security Reader` no escopo de avaliação |
| Google Cloud | Funções `roles/viewer` e `roles/iam.securityReviewer` no escopo |

| Boa prática | Descrição |
|---|---|
| Identidade dedicada e temporária | Conta ou papel do avaliador, com prazo e monitoramento |
| MFA e origem restrita | Acesso apenas de endereços conhecidos |
| Sem permissões de escrita | Impede alterações acidentais |
| Registro das atividades do avaliador | Correlacionar com os registros da organização |
| Revogação ao final | Parte da limpeza |

## 3. Ferramentas de avaliação de configuração

| Ferramenta | Descrição | Observações |
|---|---|---|
| Prowler (código aberto) | Verificações de segurança e de conformidade para AWS, Azure, Google Cloud, Kubernetes e Microsoft 365, com mapeamentos a CIS e outros padrões | Gera relatórios em formatos como CSV, JSON e HTML |
| ScoutSuite (código aberto) | Auditoria multinuvem com relatório navegável | Útil para visão geral e para evidências |
| Steampipe e módulos de conformidade | Consultas SQL sobre APIs de nuvem, com módulos de benchmarks | Flexibilidade para verificações específicas |
| Cloudsplaining e PMapper (código aberto, AWS) | Análise de políticas de identidade e de caminhos de escalonamento de privilégio | Focadas em identidade |
| Serviços nativos | AWS Security Hub e Config; Microsoft Defender for Cloud e Secure Score; Security Command Center | Avaliação contínua pelo próprio provedor |
| Plataformas comerciais de gestão de postura | Cobertura multinuvem, priorização e contexto (pasta 17) | Custo e integração |

```bash
# Exemplos de execução com Prowler (somente leitura; confirme as opções na documentação da versão instalada)
prowler aws --severity critical high
prowler azure --az-cli-auth
prowler gcp

# Exemplo de auditoria com ScoutSuite (confirme as opções)
scout aws
```

Nenhuma ferramenta substitui o **julgamento do avaliador**: valide amostras dos achados, avalie o contexto e identifique falsos positivos.

## 4. Comandos de leitura para evidências manuais

```bash
# AWS: identidade usada, resumo da conta, relatório de credenciais e trilhas de auditoria
aws sts get-caller-identity
aws iam get-account-summary
aws iam generate-credential-report && aws iam get-credential-report --query Content --output text | base64 -d | head -5
aws cloudtrail describe-trails --query "trailList[].[Name,IsMultiRegionTrail,LogFileValidationEnabled,KmsKeyId]" --output table
aws accessanalyzer list-analyzers --query "analyzers[].[name,type,status]" --output table
aws ec2 describe-security-groups --filters Name=ip-permission.cidr,Values=0.0.0.0/0 \
  --query "SecurityGroups[].[GroupId,GroupName]" --output table

# Azure: assinatura atual, atribuições de funções e avaliações do Defender for Cloud
az account show --query "{assinatura:name, id:id}" --output table
az role assignment list --all --query "[?roleDefinitionName=='Owner'].{principal:principalName, escopo:scope}" --output table
az security assessment list --query "[?status.code=='Unhealthy'].{nome:displayName}" --output table

# Google Cloud: política de IAM do projeto e regras de firewall abertas ao mundo
gcloud projects get-iam-policy ID-DO-PROJETO --flatten="bindings[].members" --format="table(bindings.role,bindings.members)"
gcloud compute firewall-rules list --filter="sourceRanges:0.0.0.0/0" --format="table(name,direction,allowed[].map().firewall_rule().list())"
```

O comando que gera o relatório de credenciais da AWS cria um relatório (ação benigna, mas registrada nos logs): informe o SOC conforme o modelo de comunicação acordado.

## 5. Domínios da avaliação de configuração

| Domínio | Perguntas-chave | Pasta de referência |
|---|---|---|
| Identidade e acesso | MFA para todos os humanos? Contas raiz protegidas? Permissões excessivas? Chaves de longa duração? Confianças entre contas com condições? Acesso privilegiado temporário? | 06 |
| Registros e monitoramento | Trilhas de auditoria habilitadas em todas as regiões, centralizadas, imutáveis e com integridade verificada? Alertas essenciais ativos? | 13 |
| Rede | Portas de administração abertas à internet? Segmentação? Acesso privado a serviços? Controle de saída? | 08 |
| Dados e armazenamento | Bloqueio de acesso público? Criptografia em repouso e em trânsito? Backups protegidos e testados? Compartilhamentos externos? | 09 e 10 |
| Chaves e segredos | Política de chaves mínima? Rotação? Proteção contra exclusão? Segredos fora do código? | 10 |
| Computação | Imagens atualizadas? Metadados com sessão obrigatória? Agentes e inventário ativos? | 15 e 18 |
| Contêineres e Kubernetes | Servidor de API não exposto? RBAC mínimo? Políticas de admissão? Versões suportadas? | 19 e 20 |
| Funções sem servidor | Papéis mínimos? Ambientes de execução suportados? Gatilhos protegidos? | 18 |
| Pipelines e IaC | Revisão obrigatória? Identidades federadas? Segredos protegidos? Verificação de políticas? | 21 |
| Governança | Estrutura de contas, políticas organizacionais, etiquetas, regiões aprovadas e custos | 03 |
| Resiliência | Backups imutáveis, redundância e testes de recuperação | 05 e 09 |
| SaaS | Configurações de identidade, consentimentos de aplicativos e compartilhamentos externos | 12, arquivo 6 |

## 6. Revisão de arquitetura

### 6.1 Processo

```mermaid
flowchart TD
    A["Preparação: diagramas, ADRs, IaC, modelo de ameaças e classificação de dados"] --> B["Entrevistas com arquitetos, desenvolvedores e operações"]
    B --> C["Verificar as fronteiras de confiança e os fluxos críticos do DFD"]
    C --> D["Confrontar o desenho com os princípios e padrões (pasta 05) e com as ameaças (pasta 14)"]
    D --> E["Verificar as evidências: configuração real, IaC e testes por amostragem"]
    E --> F["Registrar lacunas, riscos, decisões aceitas e recomendações"]
    F --> G["Apresentar e acordar o plano e os responsáveis"]
```

### 6.2 Perguntas-guia por domínio

| Domínio | Perguntas |
|---|---|
| Identidade | Quem pode administrar o ambiente? Como se detectaria o uso indevido de uma credencial? Há caminho de escalonamento para administrador? |
| Rede e exposição | O que está exposto e por quê? Há acesso direto à origem sem passar pela borda? Como se controla a saída de dados? |
| Dados | Onde estão os dados mais sensíveis? Quem e o que pode acessá-los? Quem controla as chaves? |
| Isolamento | O que impede um comprometimento de se espalhar entre contas, redes e locatários? |
| Detecção e resposta | Quais ameaças do modelo têm detecção validada? Como se contém um comprometimento em horas? |
| Resiliência | O que ocorre se uma região, uma conta ou uma chave for perdida? Os backups são recuperáveis e isolados? |
| Pipelines | Quem pode alterar o que chega à produção? Como se verifica a integridade dos artefatos? |
| Premissas | Que premissas sobre o provedor e terceiros não foram verificadas? |
| Evolução | Como as mudanças são revisadas quanto à segurança? |

## 7. Amostragem e validação de evidências

| Prática | Descrição |
|---|---|
| Evidência direta | Configuração observada por comando, painel ou arquivo (preferida) |
| Evidência de ferramenta | Resultado de ferramentas, validado por amostra manual |
| Evidência declarada | Afirmação em entrevista ou em documento (precisa de confirmação) |
| Amostragem | Amostras representativas por conta, por região e por serviço; ampliar a amostra ao encontrar desvios |
| Rastreabilidade | Cada achado com recurso, data e hora, fonte e comando ou captura |
| Validação de falsos positivos | Verificar o contexto (por exemplo, um armazenamento público intencional de arquivos públicos) |
| Reprodutibilidade | Outra pessoa deve conseguir reproduzir a observação |

## 8. Consolidação dos resultados com DuckDB

`postura.csv` (fictício, a partir da exportação de uma ferramenta):

```
servico,verificacao,severidade,resultado,recurso
armazenamento,bloqueio-acesso-publico,critical,FAIL,bucket-legado-01
armazenamento,criptografia-em-repouso,high,PASS,bucket-extratos
identidade,mfa-para-usuarios-humanos,critical,FAIL,usuario-suporte-07
identidade,chaves-de-acesso-antigas,high,FAIL,usuario-ci-02
registros,trilha-multirregiao,high,PASS,trilha-org
rede,porta-administracao-aberta,critical,PASS,sg-api-prod
rede,porta-administracao-aberta,critical,FAIL,sg-teste-09
chaves,rotacao-de-chaves,medium,FAIL,chave-dados-03
```

```sql
-- Desvios por severidade e percentual de conformidade
SELECT severidade,
       count(*) FILTER (WHERE resultado = 'FAIL') AS falhas,
       count(*) AS total,
       round(100.0 * count(*) FILTER (WHERE resultado = 'PASS') / count(*), 1) AS pct_conforme
FROM read_csv_auto('postura.csv')
GROUP BY severidade
ORDER BY CASE severidade WHEN 'critical' THEN 1 WHEN 'high' THEN 2 WHEN 'medium' THEN 3 ELSE 4 END;

-- Serviços com mais falhas críticas e altas
SELECT servico, count(*) AS falhas_graves
FROM read_csv_auto('postura.csv')
WHERE resultado = 'FAIL' AND severidade IN ('critical', 'high')
GROUP BY servico
ORDER BY falhas_graves DESC;
```

## 9. Classificação dos achados de configuração

| Fator | Pergunta |
|---|---|
| Exposição | O recurso afetado é alcançável de fora? |
| Dados e privilégios | Que dados ou permissões estão envolvidos? |
| Facilidade de exploração | Quantas condições o atacante precisa? |
| Controles compensatórios | Há outra camada verificada que reduz o risco? |
| Sistemicidade | É um caso isolado ou um padrão (causa comum)? |

Severidade final = severidade da ferramenta **ajustada pelo contexto** (por exemplo, "crítico" de ferramenta em um ambiente de testes isolado pode ser médio; um "médio" que expõe dados restritos pode ser alto).

## 10. Exemplo prático: avaliação de configuração de 60 contas

| Etapa | Resultado |
|---|---|
| Preparação | Papel de leitura em todas as contas por organização; escopo de 60 contas e 4 regiões; informado o SOC |
| Execução | Prowler e verificações manuais por amostragem em 12 contas; revisão de identidade com análise de caminhos de escalonamento |
| Achados brutos | 1.140 desvios |
| Validação | 190 falsos positivos ou aceitos por contexto; 950 confirmados |
| Consolidação por causa | 9 causas raiz explicavam 71% dos desvios (por exemplo, módulo de armazenamento sem bloqueio público, contas legadas fora da política organizacional e chaves de CI de longa duração) |
| Classificação | 6 críticos, 41 altos, 190 médios e 713 baixos |
| Ação | Correção das causas raiz por módulos e políticas; as 6 críticas corrigidas em 10 dias e verificadas por reteste |
| Resultado | Conformidade com a linha de base de 74% para 93% em 90 dias | |

## 11. Casos de uso corporativos

- Avaliações periódicas de configuração e de arquitetura de contas críticas e plataformas.
- Revisão de arquitetura obrigatória para novos sistemas críticos, integrada à modelagem de ameaças.
- Avaliação de integração de ambientes de aquisições.

## 12. Normas e frameworks relevantes

- CIS Foundations Benchmarks (AWS, Azure e Google Cloud); CIS Kubernetes Benchmark; AWS, Azure e Google Cloud Well-Architected e Architecture Framework
- NIST SP 800-53A Rev. 5; NIST SP 800-210 (controles de acesso para computação em nuvem); NIST SP 800-144
- CSA CCM v4; ISO/IEC 27017:2015; ISO/IEC 27002:2022 (5.23, segurança da informação para uso de serviços em nuvem)

## 13. Checklist operacional: configuração e arquitetura

- [ ] Critérios definidos (benchmarks, linha de base da organização e requisitos regulatórios)
- [ ] Identidade de avaliação de somente leitura, temporária, com MFA e monitorada
- [ ] Ferramentas de avaliação executadas em todas as contas, regiões e serviços do escopo
- [ ] Revisão manual por amostragem para validar achados e identificar falsos positivos
- [ ] Revisão de identidade (incluindo caminhos de escalonamento), rede, dados, chaves, registros, pipelines e resiliência
- [ ] Revisão de arquitetura com o modelo de ameaças e entrevistas
- [ ] Evidências rastreáveis e reproduzíveis
- [ ] Severidade ajustada pelo contexto; causas raiz agrupadas
- [ ] Relatório e plano de correção acordados com os responsáveis
- [ ] Reteste planejado para críticos e altos

## 14. Referências

- CIS. CIS Amazon Web Services Foundations Benchmark; CIS Microsoft Azure Foundations Benchmark; CIS Google Cloud Platform Foundation Benchmark.
- Prowler; ScoutSuite; Steampipe; Cloudsplaining; PMapper (documentação).
- Amazon Web Services. Well-Architected Framework: Security Pillar; Microsoft. Azure Well-Architected Framework; Google Cloud. Architecture Framework (documentação vigente).
- Ross, R. et al. NIST SP 800-53A Rev. 5. 2022.
- Pastas 05, 06, 12, 13 e 14 deste repositório.
