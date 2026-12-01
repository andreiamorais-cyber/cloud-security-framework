# Detecção, Triagem e Análise de Incidentes

> **Objetivo pedagógico:** transformar um alerta em uma compreensão do incidente: aplicar um **fluxo de triagem** com enriquecimento de contexto, escolher as **fontes de dados** adequadas, usar **consultas de investigação** nos registros dos principais provedores (somente leitura), construir a **linha do tempo**, **delimitar o escopo** pelo raio de impacto da identidade (o que foi acessado, criado, alterado e exfiltrado), formular e testar hipóteses, mapear ao ATT&CK e usar DuckDB para análises de linha do tempo.

> **Segurança:** os comandos e as consultas são de **leitura** e usam identificadores fictícios. Preserve os registros originais e trabalhe sobre cópias quando for analisar em larga escala (pasta 23).

## 1. Fluxo de triagem

```mermaid
flowchart TD
    A["Alerta recebido (SIEM, serviço de detecção, relato de usuário ou terceiro)"] --> B["Enriquecer: ativo, dono, identidade, origem, criticidade e histórico"]
    B --> C{"Parece legítimo (atividade esperada, mudança aprovada)?"}
    C -- "Sim, confirmado com o dono" --> D["Fechar como falso positivo e ajustar a detecção"]
    C -- "Não ou incerto" --> E["Abrir incidente, classificar a severidade inicial e acionar o líder, se necessário"]
    E --> F["Investigar: linha do tempo, escopo e hipóteses"]
    F --> G{"Comprometimento confirmado?"}
    G -- "Sim" --> H["Conter (arquivo 4), preservar evidências e comunicar conforme a severidade"]
    G -- "Não" --> I["Documentar, monitorar e encerrar com lições"]
    H --> J["Reclassificar conforme o escopo e o impacto conhecidos"]
```

### Perguntas de triagem

| Pergunta | Fonte de resposta |
|---|---|
| O que disparou o alerta e em que condições? | Regra de detecção e evento original |
| Quem (identidade) e de onde (endereço, país, agente de usuário)? | Registros do plano de controle e do provedor de identidade |
| É uma ação esperada para essa identidade, esse horário e esse sistema? | Histórico, dono do sistema, calendário de mudanças |
| Que recursos e dados estão envolvidos e qual a criticidade? | Inventário, classificação e etiquetas |
| Há outros eventos relacionados da mesma identidade ou do mesmo endereço? | Consultas de correlação |
| Há indícios de persistência ou de movimentação lateral? | Criação de identidades, de chaves e de recursos |
| Há exfiltração ou dano em andamento? | Volumes de leitura, transferências e exclusões |
| A identidade está ativa agora? | Estado da conta, das chaves e das sessões |

## 2. Fontes de dados por provedor

| Fonte | AWS | Azure e Microsoft 365 | Google Cloud |
|---|---|---|---|
| Atividade do plano de controle | CloudTrail (eventos de gerenciamento e de dados) | Registro de atividades (Activity Log) e registros de recursos | Registros de auditoria do Cloud (atividade do administrador, acesso a dados) |
| Identidade e autenticação | Registros do IAM Identity Center e do IdP; eventos de login no CloudTrail | Registros de entradas e de auditoria do Microsoft Entra ID | Registros do Cloud Identity e do Workspace |
| Rede | Logs de fluxo de VPC, de DNS (Resolver) e de balanceadores | Logs de fluxo de NSG e de firewalls | Logs de fluxo de VPC e de firewall |
| Dados | Logs de acesso do S3 e eventos de dados; auditoria de bancos | Registros de armazenamento e de bancos | Registros de acesso a dados e de armazenamento |
| Detecção nativa | GuardDuty, Security Hub e Detective | Defender for Cloud e Microsoft Sentinel | Security Command Center |
| Kubernetes | Registros do plano de controle do EKS | Registros de auditoria do AKS | Registros de auditoria do GKE |
| Cargas | Agentes, registros de aplicação e detecção em execução | Idem | Idem |

## 3. Consultas de investigação (leitura)

### 3.1 AWS

```bash
# Eventos recentes de uma identidade (CloudTrail, eventos de gerenciamento dos últimos 90 dias) — somente leitura
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=usuario-ci-02 \
  --max-results 50 \
  --query "Events[].[EventTime,EventName,EventSource,Username]" --output table
```

```
# CloudWatch Logs Insights (grupo de logs do CloudTrail): logins no console sem MFA
fields @timestamp, userIdentity.arn, sourceIPAddress, eventName
| filter eventName = "ConsoleLogin" and additionalEventData.MFAUsed = "No"
| sort @timestamp desc
| limit 50
```

```sql
-- Amazon Athena sobre os registros do CloudTrail: tudo que uma chave de acesso fez, em ordem
SELECT eventtime, eventname, eventsource, useridentity.arn, sourceipaddress, awsregion
FROM cloudtrail_logs
WHERE useridentity.accesskeyid = 'ID_DA_CHAVE_DE_ACESSO'
ORDER BY eventtime;
```

### 3.2 Azure e Microsoft Entra ID (KQL no Log Analytics ou no Sentinel)

```
// Atividade administrativa de um chamador no plano de controle do Azure
AzureActivity
| where Caller == "usuario@exemplo.org"
| project TimeGenerated, OperationNameValue, CallerIpAddress, ActivityStatusValue, ResourceGroup
| order by TimeGenerated desc

// Entradas de um usuário no Entra ID: origem, país, aplicativo e resultado
SigninLogs
| where UserPrincipalName == "usuario@exemplo.org"
| project TimeGenerated, IPAddress, Location, AppDisplayName, ResultType, ConditionalAccessStatus
| order by TimeGenerated desc
```

### 3.3 Google Cloud

```bash
# Atividade de uma identidade nos registros de auditoria — somente leitura
gcloud logging read \
  'protoPayload.authenticationInfo.principalEmail="sa-integracao@ID-DO-PROJETO.iam.gserviceaccount.com" AND timestamp>="2026-11-25T00:00:00Z"' \
  --project=ID-DO-PROJETO --limit=50 \
  --format="table(timestamp, protoPayload.methodName, protoPayload.requestMetadata.callerIp)"
```

## 4. Análise: o raio de impacto da identidade

Em incidentes de nuvem, a pergunta central é: **o que esta identidade fez e o que ela poderia fazer?**

| Pergunta | O que verificar |
|---|---|
| O que a identidade **fez**? | Todas as ações no período suspeito (linha do tempo) |
| O que a identidade **pode fazer**? | Permissões efetivas, papéis assumíveis, relações de confiança e chaves ativas |
| Que **recursos foram criados**? | Instâncias, funções, usuários, chaves, papéis, regras de rede e regras de eventos |
| Que **configurações foram alteradas**? | Políticas, registros, detectores, chaves e regras de rede |
| Que **dados foram acessados ou copiados**? | Leituras em massa, instantâneos, compartilhamentos e transferências |
| A identidade **assumiu outros papéis** ou usou outras contas? | Eventos de assunção de papéis e de federação |
| Há **persistência**? | Novos usuários, novas chaves, novos papéis, novas confianças, tarefas agendadas e aplicativos autorizados |
| Há **atividade em outras regiões e contas**? | Consultas em toda a organização |
| Quando começou? | Primeira atividade anômala (limite inicial do escopo) |

### Padrões frequentes em incidentes de nuvem

| Padrão | Sinais |
|---|---|
| Reconhecimento | Chamadas de listagem e de descrição em volume (identidade, armazenamento e computação) |
| Escalonamento de privilégio | Criação de políticas e de papéis, associação de políticas, alteração de relações de confiança |
| Persistência | Criação de usuários e de chaves de acesso, novas confianças, regras de caixa de correio, aplicativos autorizados |
| Evasão de defesas | Parada de trilhas e de detectores, exclusão de registros, uso de regiões não monitoradas |
| Impacto | Criação de instâncias de mineração, exclusão de dados e de backups, agendamento de exclusão de chaves |
| Exfiltração | Leitura em massa de objetos, compartilhamento de instantâneos e imagens, transferências para o exterior |

## 5. Linha do tempo

| Prática | Descrição |
|---|---|
| Fonte única de verdade | Uma linha do tempo mantida pelo escriba, com horários em UTC |
| Eventos, ações e decisões | Registrar atividade do atacante **e** ações da equipe (para distinguir o que foi do atacante do que foi da resposta) |
| Fontes e referências | Cada item com a origem (registro, consulta e evidência) |
| Confiança | Marcar o que é confirmado, provável e hipótese |
| Atualização contínua | A linha do tempo evolui com a investigação |

### Análise com DuckDB

`eventos.csv` (fictício, a partir de registros consolidados):

```
momento,fonte,ator,acao,recurso,origem_ip,resultado
2026-11-25T02:11:08Z,cloudtrail,usuario-ci-02,ListBuckets,*,203.0.113.50,sucesso
2026-11-25T02:11:40Z,cloudtrail,usuario-ci-02,GetObject,bucket-extratos/relatorios/2026-10.csv,203.0.113.50,sucesso
2026-11-25T02:14:02Z,cloudtrail,usuario-ci-02,CreateAccessKey,usuario-ci-02,203.0.113.50,sucesso
2026-11-25T02:20:31Z,cloudtrail,usuario-ci-02,RunInstances,i-0abc,203.0.113.50,sucesso
2026-11-25T02:21:00Z,cloudtrail,usuario-ci-02,RunInstances,i-0abd,203.0.113.50,sucesso
2026-11-24T14:05:00Z,cloudtrail,usuario-ci-02,PutObject,bucket-artefatos/build-8812.zip,198.51.100.20,sucesso
```

```sql
-- 1) Linha do tempo de um ator (ordem cronológica)
SELECT momento, acao, recurso, origem_ip, resultado
FROM read_csv_auto('eventos.csv')
WHERE ator = 'usuario-ci-02'
ORDER BY momento;

-- 2) Origens de rede usadas pelo ator: contagem, primeira e última aparição (identifica origens novas)
SELECT origem_ip, count(*) AS eventos, min(momento) AS primeira_vez, max(momento) AS ultima_vez
FROM read_csv_auto('eventos.csv')
WHERE ator = 'usuario-ci-02'
GROUP BY origem_ip
ORDER BY primeira_vez;

-- 3) Ações do ator a partir da primeira aparição de uma origem incomum (exemplo: 203.0.113.50), agrupadas por tipo de ação
SELECT acao, count(*) AS quantidade
FROM read_csv_auto('eventos.csv')
WHERE ator = 'usuario-ci-02' AND origem_ip = '203.0.113.50'
GROUP BY acao
ORDER BY quantidade DESC;
```

O resultado do exemplo mostra uma origem nova que lista buckets, lê dados, cria uma nova chave de acesso (persistência) e lança instâncias (mineração), reclassificando o incidente (arquivo 1, item 7). Em ambientes reais, os volumes exigem o SIEM; o DuckDB serve para análises pontuais e exercícios.

## 6. Hipóteses e mapeamento ao ATT&CK

| Prática | Descrição |
|---|---|
| Formular hipóteses | "A chave foi vazada em um repositório"; "o desenvolvedor foi alvo de phishing"; "o provedor de CI foi comprometido" |
| Testar com dados | Cada hipótese indica o que deveria ser observado; buscar evidências a favor e contra |
| Mapear técnicas | Associar as ações observadas às técnicas do ATT&CK, para completar a visão do ataque e para identificar o que ainda não foi visto |
| Procurar o vetor inicial | Como o atacante entrou (credencial exposta, vulnerabilidade, consentimento, pipeline) |
| Evitar vieses | Não parar na primeira explicação; considerar atividade em outras contas e identidades |
| Registrar lacunas | O que não pode ser determinado por falta de registros, para melhoria posterior |

## 7. Decisões durante a análise

| Decisão | Considerações |
|---|---|
| Conter imediatamente ou observar mais | Contenção rápida reduz o dano; observar pode revelar o escopo, mas aumenta o risco; **dano em andamento (exfiltração, destruição e custos) pede contenção imediata** |
| Escopo da contenção | Identidade, recursos, rede ou conta inteira |
| Acionar o jurídico e a privacidade | Quando há dados pessoais ou obrigações regulatórias possíveis (arquivo 5) |
| Acionar o provedor ou apoio externo | Incidentes graves, comprometimento do plano de controle ou necessidade de especialistas |
| Preservar evidências | Antes de qualquer ação destrutiva (pasta 23) |

## 8. Exemplo prático: do alerta ao escopo

| Etapa | Resultado |
|---|---|
| Alerta | Uso de uma chave de acesso de uma conta de serviço por um endereço de outro país |
| Triagem | A chave era usada apenas pelo pipeline, sempre do mesmo conjunto de endereços; sem justificativa para a nova origem |
| Investigação | Em 3 minutos, a origem listou buckets, leu relatórios com dados pessoais, criou uma nova chave de acesso e lançou 40 instâncias de mineração em duas regiões não usadas |
| Escopo | Chave de um sistema de integração; 1 armazenamento com dados pessoais lido; 40 instâncias; 1 chave de persistência |
| Vetor provável | A chave havia sido exposta em um repositório público 9 dias antes (descoberta pela varredura de segredos, ainda sem rotação) |
| Classificação | SEV-2, com avaliação de notificação |
| Resultado | Contenção em 22 minutos após o alerta; escopo delimitado em 3 horas; sem outras contas afetadas |

## 9. Casos de uso corporativos

- Biblioteca de consultas de investigação por provedor e por cenário.
- Fluxo padronizado de triagem com enriquecimento automático de contexto.
- Modelo de linha do tempo e de registro de decisões.

## 10. Normas e frameworks relevantes

- NIST SP 800-61 (detecção e análise); NIST SP 800-86 (integração de técnicas forenses à resposta); NIST SP 800-53 Rev. 5 (IR-4, IR-5 e AU-6)
- ISO/IEC 27035-2 (detecção e relato; avaliação e decisão); ISO/IEC 27002:2022 (5.25, 8.15 e 8.16); MITRE ATT&CK for Cloud
- Documentação de CloudTrail, Azure Monitor e Microsoft Sentinel, e Cloud Logging

## 11. Checklist operacional: detecção, triagem e análise

- [ ] Fluxo de triagem com enriquecimento de contexto (ativo, dono, identidade, origem e histórico)
- [ ] Fontes de dados por provedor identificadas, acessíveis e com retenção suficiente
- [ ] Biblioteca de consultas de investigação testadas e documentadas
- [ ] Análise do raio de impacto da identidade (feito, pode fazer, criado, alterado, acessado, persistência e outras contas)
- [ ] Linha do tempo em UTC, mantida por um escriba, com ações do atacante e da equipe
- [ ] Hipóteses testadas e mapeadas ao ATT&CK; vetor inicial investigado
- [ ] Critérios para contenção imediata quando houver dano em andamento
- [ ] Classificação e reclassificação da severidade; acionamento do jurídico, da privacidade e de apoio externo conforme o caso
- [ ] Evidências preservadas antes de ações destrutivas
- [ ] Revisão trimestral das consultas e dos fluxos

## 12. Referências

- Kent, K. et al. NIST SP 800-86. 2006.
- Documentação de AWS CloudTrail e Athena, Azure Monitor (KQL), Microsoft Entra ID e Google Cloud Logging (versões vigentes).
- MITRE. ATT&CK for Cloud.
- Pastas 13, 14 e 23 deste repositório.
