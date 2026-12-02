# Evidências de Plano de Controle, Identidade e SaaS

> **Objetivo pedagógico:** coletar e preservar a **evidência mais importante da investigação em nuvem**: os registros de auditoria do plano de controle (quem fez o quê, quando e de onde), os registros de identidade e de autenticação, os registros de rede, de dados e de bancos, o histórico de configuração e as exportações de SaaS; conhecer as **retenções padrão** (frequentemente curtas), exportar com antecedência, **verificar a integridade** dos registros, normalizar horários e documentar a origem de dados fornecidos por terceiros.

> **Segurança:** os comandos são de **leitura** ou de **cópia** para o armazenamento de evidências (marcados quando alteram algo). Os identificadores são fictícios. Retenções padrão mudam: **confirme na documentação vigente**.

## 1. Por que os registros do plano de controle são a evidência central

Em incidentes de nuvem, o atacante age por **APIs**. Os registros de auditoria mostram **cada chamada**: identidade, horário, origem, operação, parâmetros e resultado. Eles permitem reconstruir a linha do tempo, determinar o escopo e comprovar acessos a dados.

| Dado do registro | Valor forense |
|---|---|
| Identidade (usuário, papel, chave e sessão) | Quem agiu e com que credencial |
| Origem (endereço, agente de usuário e região) | De onde e com que ferramenta |
| Operação e parâmetros | O que foi feito |
| Resultado e erros | Sucessos, tentativas negadas e reconhecimento |
| Horário | Sequência dos eventos |
| Recurso afetado | Alcance do impacto |

## 2. Fontes e retenções por provedor

| Fonte | AWS | Azure e Microsoft 365 | Google Cloud |
|---|---|---|---|
| Plano de controle | CloudTrail: o **histórico de eventos** cobre os eventos de gerenciamento dos últimos **90 dias**; para períodos maiores e para eventos de dados, é preciso **trilhas** gravadas em armazenamento | Activity Log: retenção padrão de **90 dias**; para mais, exportar por configurações de diagnóstico | Cloud Audit Logs: atividade do administrador retida por **400 dias** (bucket de registros obrigatório); acesso a dados é opcional e, quando habilitado, retido por **30 dias** por padrão |
| Identidade | Registros do IAM Identity Center e do IdP; eventos de login no CloudTrail | Registros de entrada e de auditoria do Entra ID: retenção de **7 dias** (licenças gratuitas) ou **30 dias** (licenças P1 e P2) | Registros do Cloud Identity e do Workspace |
| Auditoria unificada de SaaS | n/a | Registro de auditoria unificado do Microsoft 365: retenção padrão de **180 dias** na maioria dos licenciamentos (confirme conforme sua licença) | Registros de auditoria do Google Workspace (retenção conforme a edição) |
| Rede | Logs de fluxo da VPC (conforme o destino configurado) | Logs de fluxo de NSG | Logs de fluxo de VPC |
| Dados | Eventos de dados do CloudTrail e registros de acesso do S3 (quando habilitados) | Registros de armazenamento e de bancos | Registros de acesso a dados (quando habilitados) |
| Configuração | AWS Config (histórico de configuração) | Registros de recursos e do Defender for Cloud | Cloud Asset Inventory (histórico) |
| Kubernetes | Registros do plano de controle do EKS (quando habilitados) | Registros de auditoria do AKS | Registros de auditoria do GKE |

**Atenção:** as retenções padrão **são curtas e variam por licença, por configuração e por tempo**. Muitos incidentes são descobertos semanas ou meses depois; **sem exportação e retenção prévias, a evidência já não existe**. Esta é a razão central da prontidão forense (arquivo 2).

## 3. Coleta dos registros (cópia para o armazenamento de evidências)

### 3.1 AWS

```bash
# Somente leitura: eventos de gerenciamento de uma identidade nos últimos 90 dias, salvos como evidência
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=usuario-ci-02 \
  --start-time 2026-11-20T00:00:00Z --end-time 2026-11-26T00:00:00Z \
  --output json > cloudtrail-eventos-usuario-ci-02.json
sha256sum cloudtrail-eventos-usuario-ci-02.json > cloudtrail-eventos-usuario-ci-02.json.sha256

# Cópia dos arquivos de registro de uma trilha para o armazenamento de evidências (ALTERA o destino: grava no bucket de evidências)
aws s3 sync s3://trilha-organizacao-exemplo/AWSLogs/111122223333/CloudTrail/sa-east-1/2026/11/ \
  s3://evidencias-forenses-exemplo/INC-2026-117/cloudtrail/ --only-show-errors

# Somente leitura: histórico de configuração de um recurso (AWS Config)
aws configservice get-resource-config-history --resource-type AWS::S3::Bucket --resource-id bucket-extratos \
  --output json > config-historico-bucket-extratos.json

# Somente leitura: relatório de credenciais do IAM (estado das credenciais da conta)
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text | base64 -d > relatorio-credenciais.csv
```

### 3.2 Azure e Microsoft Entra ID

```bash
# Somente leitura: registro de atividades do Azure (últimos 7 dias, com filtro de chamador)
az monitor activity-log list --offset 7d --caller usuario@exemplo.org --output json > azure-activity-usuario.json

# Somente leitura: registros de entrada do Entra ID via Microsoft Graph (requer permissões de leitura de auditoria)
az rest --method GET --url "https://graph.microsoft.com/v1.0/auditLogs/signIns?\$filter=userPrincipalName eq 'usuario@exemplo.org'&\$top=100" \
  > entraid-signins-usuario.json
```

```powershell
# Microsoft 365 (Exchange Online PowerShell) — somente leitura: pesquisa no registro de auditoria unificado (requer permissões e o módulo)
Search-UnifiedAuditLog -StartDate "2026-11-20" -EndDate "2026-11-26" -UserIds "usuario@exemplo.org" -ResultSize 5000 |
  Export-Csv -Path "auditoria-unificada-usuario.csv" -NoTypeInformation
```

### 3.3 Google Cloud

```bash
# Somente leitura: eventos de auditoria de uma identidade em um período, em formato JSON
gcloud logging read \
  'protoPayload.authenticationInfo.principalEmail="sa-integracao@ID-DO-PROJETO.iam.gserviceaccount.com" AND timestamp>="2026-11-20T00:00:00Z" AND timestamp<="2026-11-26T00:00:00Z"' \
  --project=ID-DO-PROJETO --format=json > gcp-auditoria-sa-integracao.json
sha256sum gcp-auditoria-sa-integracao.json > gcp-auditoria-sa-integracao.json.sha256
```

As consultas pontuais são úteis para **preservação rápida**. Para investigações amplas, **exporte os registros completos** do período (trilhas, destinos de exportação e arquivos brutos) para o armazenamento de evidências, e não apenas os resultados filtrados: o filtro de hoje pode deixar de fora o que a análise de amanhã precisará.

## 4. Integridade dos registros

| Mecanismo | Descrição |
|---|---|
| Validação de integridade das trilhas (AWS) | O CloudTrail pode gerar arquivos de **resumo assinados** que permitem verificar se os registros foram alterados ou excluídos |
| Armazenamento imutável | Registros gravados em armazenamento com bloqueio (arquivo 2) |
| Resumos na coleta | SHA-256 de cada arquivo exportado |
| Contas de registros separadas | Registros fora do alcance das contas de carga (pasta 13, arquivo 3) |
| Comparação entre fontes | Confrontar registros de fontes independentes (por exemplo, plano de controle e rede) |
| Registro de lacunas | Documentar períodos sem registro ou com falhas |

```bash
# AWS — somente leitura: validar a integridade dos arquivos de registro de uma trilha em um período
aws cloudtrail validate-logs \
  --trail-arn arn:aws:cloudtrail:sa-east-1:111122223333:trail/trilha-organizacao \
  --start-time 2026-11-20T00:00:00Z --end-time 2026-11-26T00:00:00Z
```

A validação exige que a **validação de integridade tenha sido habilitada** na trilha antes do período investigado: mais um motivo para a prontidão (pasta 13).

## 5. Tempo e normalização

| Prática | Descrição |
|---|---|
| UTC como referência | Converter todos os horários para UTC na análise |
| Desvios de relógio | Verificar o desvio entre sistemas (em especial em registros de cargas); anotar |
| Fusos e formatos | Padronizar formatos de data (ISO 8601) |
| Atrasos de entrega | Alguns serviços entregam registros com atraso (minutos ou mais): considerar na correlação |
| Identificadores estáveis | Usar identificadores imutáveis (por exemplo, o ID da chave e da sessão) em vez de nomes que podem mudar |

## 6. Dados fornecidos pelo provedor

Em alguns casos, a evidência necessária só o provedor possui (por exemplo, registros internos da plataforma ou informações de um serviço gerenciado). O pedido segue **canais formais**.

| Prática | Descrição |
|---|---|
| Casos de suporte e canais de segurança | Solicitar informações pelos canais contratados, com identificadores precisos |
| Solicitações legais | Em investigações com processo judicial, ordens judiciais e cooperação formal, conforme a legislação (arquivo 7) |
| Documentar a origem | Registrar que o dado foi **fornecido pelo provedor**, a data e o conteúdo; o investigador **não coletou** o dado diretamente |
| Verificar integridade | Solicitar formato e resumo quando possível |
| Limitações | Declarar no relatório o que depende de terceiros e o que não pôde ser verificado |

## 7. SaaS e provedores de identidade

| Elemento | Evidências |
|---|---|
| Autenticação | Entradas, falhas, fatores de autenticação usados e alterações de métodos de MFA |
| Sessões e tokens | Origem das sessões, aplicativos usados e tokens emitidos |
| Aplicativos e consentimentos | Aplicativos autorizados, permissões concedidas e datas |
| Regras e delegações de e-mail | Regras de encaminhamento, de exclusão e delegações de caixas |
| Acesso e compartilhamento de arquivos | Downloads em massa, compartilhamentos externos e alterações de permissões |
| Administração | Alterações de políticas, criação de contas e de funções administrativas |
| Exportações | Exportação de dados e de caixas de correio como evidência (com autorização e privacidade) |

Para cada serviço SaaS crítico, **conheça de antemão** quais registros existem, quanto tempo são retidos, como exportá-los e quem tem permissão (pasta 12, arquivo 6).

## 8. Exemplo prático: preservação dos registros de um incidente de credenciais

| Passo | Ação | Resultado |
|---|---|---|
| 1 | Congelar as rotinas de exclusão (retenção legal) e confirmar a retenção das trilhas e do histórico de configuração | Nenhum registro será removido |
| 2 | Copiar para o armazenamento de evidências os arquivos brutos da trilha organizacional dos últimos 45 dias, de todas as contas e regiões | 12.400 arquivos, com resumos registrados |
| 3 | Validar a integridade das trilhas do período | Validação bem-sucedida em todas as contas; uma lacuna de 40 minutos em uma conta, documentada |
| 4 | Exportar o histórico de configuração dos recursos envolvidos e o relatório de credenciais | Estado das identidades no momento do incidente preservado |
| 5 | Exportar registros de entrada e de auditoria do provedor de identidade (retenção de 30 dias) | Preservados antes de expirarem |
| 6 | Solicitar ao provedor de nuvem confirmação de que não houve acessos internos relacionados e dados adicionais de uma conta | Resposta formal documentada como dado de terceiro |
| Resultado | Base completa para a linha do tempo e para a avaliação de notificação; a lacuna de registros foi documentada como limitação | |

## 9. Casos de uso corporativos

- Catálogo de fontes de registros por provedor e por serviço, com retenção, formato, custos e como exportar.
- Rotina de exportação e retenção estendida de registros críticos para o armazenamento imutável.
- Procedimentos de pedido de dados a provedores, com modelos e prazos.

## 10. Normas e frameworks relevantes

- ISO/IEC 27037 e 27042; NIST SP 800-86; NIST SP 800-92 (gestão de registros); NIST SP 800-53 Rev. 5 (AU-2, AU-9, AU-11 e AU-12)
- ISO/IEC 27002:2022 (8.15 registros; 8.17 sincronização de relógios); CIS Controls v8.1 (controle 8); CSA CCM v4 (LOG)
- Lei 12.965/2014 (Marco Civil da Internet), arts. 13 e 15; documentação de CloudTrail, Azure Monitor, Microsoft Purview e Cloud Logging

## 11. Checklist operacional: plano de controle, identidade e SaaS

- [ ] Fontes de registros por provedor e por SaaS mapeadas, com retenção padrão conhecida e retenção estendida configurada
- [ ] Trilhas e registros centralizados em conta separada, com armazenamento imutável e validação de integridade habilitada
- [ ] Exportação rápida de registros brutos (e não apenas de consultas filtradas) no incidente, com resumos
- [ ] Registros de identidade, de SaaS, de rede, de dados, de bancos e de Kubernetes cobertos
- [ ] Histórico de configuração e relatório de credenciais preservados quando relevantes
- [ ] Horários normalizados em UTC; lacunas e desvios documentados
- [ ] Procedimentos formais para pedir dados ao provedor, com registro da origem e das limitações
- [ ] Retenção legal aplicada aos registros do caso
- [ ] Revisão trimestral do catálogo de fontes e das retenções

## 12. Referências

- Kent, K.; Souppaya, M. NIST SP 800-92: Guide to Computer Security Log Management. 2006.
- Documentação de AWS CloudTrail (histórico de eventos e validação de integridade), Azure Monitor e Microsoft Entra ID (retenção de relatórios), Microsoft Purview (auditoria) e Google Cloud Audit Logs (versões vigentes).
- Pastas 12, 13 e 22 deste repositório.
