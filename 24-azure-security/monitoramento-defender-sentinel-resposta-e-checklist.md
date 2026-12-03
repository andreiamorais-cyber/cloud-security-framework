# Monitoramento, Defender, Sentinel, Resposta e Checklist

> **Objetivo pedagógico:** operar a segurança no Azure: habilitar e centralizar os **registros** (Activity Log, configurações de diagnóstico e Log Analytics), usar o **Microsoft Defender for Cloud** (CSPM, proteção de cargas e conformidade), o **Microsoft Sentinel** (detecção, caça e automação) e o **Defender XDR**, aplicar um **catálogo de detecções em KQL** para o Azure, executar **respostas e preservação de evidências** específicas do Azure, definir **indicadores**, e usar um **checklist** completo de segurança no Azure.

> **Nota:** o Microsoft Sentinel está sendo integrado ao portal do Microsoft Defender, e produtos e planos do Defender mudam com frequência: **confirme as experiências e os licenciamentos vigentes**. Os comandos que **alteram o estado** estão sinalizados e destinam-se a incidentes autorizados ou a laboratório (pastas 22 e 23). Os identificadores são fictícios.

## 1. Fontes de registros e configuração

| Fonte | Conteúdo | Retenção e observações |
|---|---|---|
| **Registro de atividades do Azure** (*Activity Log*) | Operações do plano de controle (criar, alterar, excluir) em cada assinatura | Retenção padrão de **90 dias**: exportar por configurações de diagnóstico para o Log Analytics e para armazenamento |
| **Configurações de diagnóstico** de recursos | Registros e métricas de serviços (armazenamento, Key Vault, SQL, firewall, WAF, AKS e outros) | Devem ser **habilitadas** (por política `DeployIfNotExists`) e enviadas ao Log Analytics, armazenamento ou Event Hubs |
| **Registros do Microsoft Entra ID** | Entradas, auditoria, entidades de serviço, identidades gerenciadas e eventos de risco | Retenção curta por padrão: exportar por configurações de diagnóstico do Entra |
| **Microsoft 365 e Purview** | Registro de auditoria unificado | Retenção conforme a licença |
| **Logs de fluxo e DNS** | Tráfego e consultas (arquivo 5) | Enviar ao Log Analytics e ao armazenamento |
| **Cargas** | Azure Monitor Agent em VMs e Container Insights em AKS | Registros do sistema, de segurança e de aplicações |
| **Defender for Cloud** | Alertas, recomendações e conformidade | Exportação contínua |

Arquitetura recomendada: **espaço de trabalho do Log Analytics centralizado** (na assinatura de gestão), com controle de acesso por tabela e por recurso, retenção definida (por exemplo, 90 dias interativos e arquivamento por 12 meses ou mais, conforme a política) e **armazenamento imutável** para registros críticos (pasta 13, arquivo 3; pasta 23, arquivo 2).

```bash
# Configurações de diagnóstico de um recurso (confirmar que os registros são enviados ao Log Analytics) — somente leitura
az monitor diagnostic-settings list --resource /subscriptions/ID-DA-ASSINATURA/resourceGroups/rg-dados/providers/Microsoft.KeyVault/vaults/kv-dados \
  --query "value[].{nome:name, espacoDeTrabalho:workspaceId, categorias:logs[].category}"

# Espaços de trabalho do Log Analytics e retenção — somente leitura
az monitor log-analytics workspace list --query "[].{nome:name, grupo:resourceGroup, retencaoDias:retentionInDays, sku:sku.name}" --output table
```

## 2. Microsoft Defender for Cloud

| Capacidade | Descrição |
|---|---|
| **CSPM básico (gratuito) e Defender CSPM** | Avaliação contínua de configuração contra o MCSB, recomendações, **pontuação segura**; o plano pago acrescenta o **grafo de segurança**, a **análise de caminhos de ataque**, o contexto de dados e a priorização (pasta 17, arquivo 4) |
| **Proteção de cargas** (Defender para Servidores, Contêineres, Armazenamento, SQL, App Service, Key Vault e outros) | Detecção de ameaças e proteção específicas por tipo de recurso; habilite por criticidade |
| Conformidade regulatória | Painéis para padrões (MCSB, CIS, ISO/IEC 27001, NIST SP 800-53, PCI DSS e outros) |
| Multinuvem | Conectores para AWS e Google Cloud |
| Segurança de DevOps | Integração com repositórios e pipelines (GitHub e Azure DevOps) |
| Automação e fluxos de trabalho | Exportação contínua e automações acionadas por recomendações e alertas (Logic Apps) |
| Governança de recomendações | Atribuição de donos e de prazos |
| Alertas | Alertas de segurança integrados ao Sentinel e ao Defender XDR |

```bash
# Recomendações não íntegras (resumo) — somente leitura
az security assessment list --query "[?status.code=='Unhealthy'].{recomendacao:displayName, recurso:resourceDetails.Id}" --output table

# Alertas de segurança recentes — somente leitura
az security alert list --query "[].{nome:alertDisplayName, severidade:reportedSeverity, estado:status, quando:timeGeneratedUtc}" --output table
```

## 3. Microsoft Sentinel e Defender XDR

| Capacidade | Descrição |
|---|---|
| SIEM nativo da nuvem | Coleta (conectores para Azure, Microsoft 365, Entra ID, AWS, GCP e fontes de terceiros), regras analíticas, incidentes e correlação |
| Regras analíticas | Regras programadas em KQL, regras de fusão e modelos de detecção; **análise de comportamento** |
| Caça (*hunting*) | Consultas e *notebooks* para busca proativa |
| Automação e SOAR | **Playbooks** com Logic Apps acionados por incidentes e por alertas (pasta 22, arquivo 6) |
| Inteligência de ameaças | Integração de indicadores e enriquecimento |
| Defender XDR | Detecção e resposta integradas para identidades, endpoints, e-mail e aplicações |
| Controle de acesso | Funções do Sentinel (leitor, respondedor e colaborador) com privilégio mínimo |
| Custos | Controlar a ingestão por tabela, camadas de registros e arquivamento |

```bash
# Regras analíticas do Sentinel (requer a extensão "sentinel" da CLI) — somente leitura
az sentinel alert-rule list --resource-group rg-gestao --workspace-name ws-seguranca --query "[].{nome:displayName, tipo:kind, habilitada:enabled}" --output table
```

## 4. Catálogo de detecções para o Azure (KQL)

| ID | Detecção | Fonte | ATT&CK (referência) | Resposta sugerida |
|---|---|---|---|---|
| AZ-001 | Atribuição de função Owner ou User Access Administrator em escopo amplo | Activity Log | T1098 | Verificar aprovação e PIM; reverter se indevido |
| AZ-002 | Exclusão ou alteração de atribuições de políticas ou de isenções | Activity Log | T1562 | Investigar tentativa de contornar a governança |
| AZ-003 | Exclusão de configurações de diagnóstico ou de espaço de trabalho de registros | Activity Log | T1562.008 | Tratar como incidente |
| AZ-004 | Listagem de chaves de conta de armazenamento ou geração de SAS de conta | Activity Log e registros de armazenamento | T1552, T1530 | Investigar identidade e destino |
| AZ-005 | Alteração de regras de rede do Key Vault, do armazenamento ou de bancos (liberação ampla) | Activity Log | T1562.007 | Reverter; investigar |
| AZ-006 | Regra de NSG aberta para a internet (porta de administração ou ampla) | Activity Log | T1562.007 | Reverter e investigar |
| AZ-007 | Execução de comando remoto em VM (Run Command) | Activity Log | T1651 | Verificar autorização; coletar evidências |
| AZ-008 | Geração de acesso a disco ou a instantâneo (SAS de exportação) | Activity Log | T1537 | Investigar possível exfiltração de dados |
| AZ-009 | Novas credenciais em entidade de serviço ou aplicativo | Registros de auditoria do Entra | T1098.001 | Verificar proprietário e finalidade; revogar |
| AZ-010 | Alteração ou exclusão de política de acesso condicional | Registros de auditoria do Entra | T1562 | Reverter; investigar |
| AZ-011 | Registro de novo método de MFA ou alteração de métodos | Registros de auditoria do Entra | T1556 | Contatar o usuário; investigar |
| AZ-012 | Entrada de risco alto, viagem impossível ou IP anônimo | Proteção de identidade e entradas | T1078 | Revogar sessões; redefinir credenciais |
| AZ-013 | Criação de recursos em regiões não aprovadas ou com picos de custo | Activity Log e custos | T1496, T1578 | Investigar mineração e abuso |
| AZ-014 | Remoção de bloqueios de recursos | Activity Log | T1562 | Investigar |
| AZ-015 | Desabilitação de planos do Defender for Cloud | Activity Log | T1562.001 | Tratar como incidente |

### Exemplos em KQL

```
// AZ-001: atribuições de função com privilégio alto no Azure RBAC
AzureActivity
| where OperationNameValue =~ "MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE"
| where ActivityStatusValue =~ "Success"
| extend funcao = tostring(parse_json(Properties).requestbody)
| where funcao has_any ("8e3af657-a8ff-443c-a75c-2fe8c4bcb635", "18d7d88d-d35e-4fb5-a5c3-7773c20a72d9")   // Owner e User Access Administrator (IDs das funções internas)
| project TimeGenerated, Caller, CallerIpAddress, ResourceGroup, funcao
| order by TimeGenerated desc

// AZ-003: exclusão de configurações de diagnóstico
AzureActivity
| where OperationNameValue =~ "MICROSOFT.INSIGHTS/DIAGNOSTICSETTINGS/DELETE"
| where ActivityStatusValue =~ "Success"
| project TimeGenerated, Caller, CallerIpAddress, ResourceGroup, Resource=tostring(split(_ResourceId, "/")[-1])

// AZ-009: novas credenciais adicionadas a entidades de serviço ou aplicativos
AuditLogs
| where OperationName in~ ("Add service principal credentials", "Update application – Certificates and secrets management")
| project TimeGenerated, OperationName, Ator=tostring(InitiatedBy.user.userPrincipalName), Alvo=tostring(TargetResources[0].displayName), Resultado=Result
| order by TimeGenerated desc
```

Os identificadores de funções, os nomes de operações e os campos dependem do esquema e da versão: **teste as consultas** no seu espaço de trabalho e ajuste. Cada detecção deve ter **dono, severidade, resposta e teste** (pasta 13, arquivo 4; pasta 16, arquivo 5).

## 5. Resposta a incidentes no Azure: ações específicas

As etapas gerais estão na pasta 22 e a preservação, na pasta 23. No Azure:

| Cenário | Ações (marcadas as que alteram o estado) |
|---|---|
| Usuário comprometido | Desabilitar a conta e **revogar as sessões**; redefinir credenciais e métodos de MFA; revisar métodos registrados, regras de e-mail e consentimentos; investigar com os registros de entrada |
| Entidade de serviço ou aplicativo comprometido | Desabilitar a entidade de serviço; remover credenciais suspeitas; revisar permissões e funções; investigar uso; recriar credenciais por federação |
| VM comprometida | Isolar por NSG de quarentena na interface de rede (sem desligar); capturar memória e criar instantâneos de discos; preservar; só depois substituir (pasta 23, arquivo 3) |
| Armazenamento exposto | Desabilitar o acesso público e revogar SAS (rotacionando as chaves da conta, se necessário); analisar registros de acesso |
| Chave ou segredo exposto | Rotacionar; revisar acessos ao cofre nos registros; verificar identidades que leram o segredo |
| Locatário ou administrador comprometido | Acionar contas de emergência; revisar funções do Entra, PIM, aplicativos, federação e políticas; contatar o suporte da Microsoft |
| Cargas em AKS | Quarentena do pod, `cordon` do nó e preservação (pastas 20 e 23) |

```bash
# ALTERA o estado (somente em incidente autorizado ou laboratório)
# Usuário: desabilitar a conta e revogar as sessões de entrada
az ad user update --id usuario@exemplo.org --account-enabled false
az rest --method POST --url "https://graph.microsoft.com/v1.0/users/ID_DO_USUARIO/revokeSignInSessions"

# Entidade de serviço: desabilitar e remover uma credencial específica
az ad sp update --id ID_DO_APLICATIVO --set accountEnabled=false
az ad app credential delete --id ID_DO_APLICATIVO --key-id ID_DA_CREDENCIAL

# VM: isolar associando a interface de rede a um NSG de quarentena (sem desligar a VM)
az network nic update --ids /subscriptions/ID-DA-ASSINATURA/resourceGroups/rg-pagamentos/providers/Microsoft.Network/networkInterfaces/nic-vm-api-01 \
  --network-security-group nsg-quarentena

# Evidência: instantâneo de disco gerenciado (cria recurso)
az snapshot create --resource-group rg-pagamentos --name snap-evidencia-117 \
  --source /subscriptions/ID-DA-ASSINATURA/resourceGroups/rg-pagamentos/providers/Microsoft.Compute/disks/disco-os-vm-api-01
```

Preserve as evidências **antes** de excluir ou reconstruir. **Retenções curtas** (Activity Log de 90 dias e registros do Entra de 7 a 30 dias) exigem **exportação prévia**: sem ela, a evidência pode já não existir (pasta 23, arquivo 4).

## 6. Análise de incidentes com DuckDB

`alertas_defender.csv` (fictício, exportado):

```
alerta,severidade,recurso,criado_em,reconhecido_em,resolvido_em,tipo
Atividade suspeita em conta de armazenamento,alta,stextratos01,2026-11-20 08:00:00,2026-11-20 08:25:00,2026-11-20 12:00:00,armazenamento
Tentativa de forca bruta em VM,media,vm-api-01,2026-11-21 02:10:00,2026-11-21 06:30:00,2026-11-21 07:00:00,servidor
Credenciais acessadas no Key Vault por identidade incomum,alta,kv-dados,2026-11-24 14:00:00,2026-11-24 14:12:00,2026-11-24 18:30:00,keyvault
Comando remoto executado em VM,media,vm-batch-02,2026-11-25 22:00:00,2026-11-26 08:00:00,2026-11-26 09:00:00,servidor
```

```sql
-- Tempos médios (em minutos) de reconhecimento e de resolução, por severidade
SELECT severidade, count(*) AS alertas,
       round(avg(date_diff('minute', CAST(criado_em AS TIMESTAMP), CAST(reconhecido_em AS TIMESTAMP))), 1) AS mtta_min,
       round(avg(date_diff('minute', CAST(criado_em AS TIMESTAMP), CAST(resolvido_em AS TIMESTAMP))), 1) AS mttr_min
FROM read_csv_auto('alertas_defender.csv')
GROUP BY severidade
ORDER BY severidade;

-- Alertas reconhecidos além da meta (alta: 30 minutos; média: 240 minutos)
SELECT alerta, severidade, recurso, date_diff('minute', CAST(criado_em AS TIMESTAMP), CAST(reconhecido_em AS TIMESTAMP)) AS minutos_ate_reconhecer
FROM read_csv_auto('alertas_defender.csv')
WHERE date_diff('minute', CAST(criado_em AS TIMESTAMP), CAST(reconhecido_em AS TIMESTAMP)) >
      CASE severidade WHEN 'alta' THEN 30 WHEN 'media' THEN 240 ELSE 1440 END
ORDER BY minutos_ate_reconhecer DESC;
```

## 7. Indicadores de segurança no Azure

| Família | Indicador | Definição | Meta típica |
|---|---|---|---|
| Governança | Assinaturas sob grupos de gerenciamento com políticas | Assinaturas cobertas ÷ total | 100% |
| Governança | Conformidade com a iniciativa do MCSB | Recursos conformes ÷ avaliados | Acima de 90% |
| Governança | Recursos com etiquetas de dono | Com dono ÷ total | Acima de 98% |
| Identidade | Atribuições permanentes de funções privilegiadas | Contagem (Entra e Azure) | Zero em produção |
| Identidade | Usuários com MFA registrado e exigido | MFA ÷ usuários | 100% (administradores com MFA resistente a phishing) |
| Identidade | Entidades de serviço com segredos de longa duração | Contagem | Zero em produção |
| Dados | Contas de armazenamento e bancos com acesso por rede pública | Contagem | Zero (exceções documentadas) |
| Dados | Key Vaults com proteção contra expurgo e RBAC | Conformes ÷ total | 100% |
| Cargas | Cobertura de proteção do Defender nas cargas críticas e altas | Cobertas ÷ total | 100% |
| Visibilidade | Recursos críticos com configurações de diagnóstico enviadas ao Log Analytics | Cobertos ÷ total | 100% |
| Operação | Pontuação segura | Percentual do Defender for Cloud | Crescente (acima de 80%) |
| Resposta | MTTA e MTTR de incidentes de alta severidade | Minutos ou horas | Dentro das metas (pasta 22, arquivo 7) |
| Resposta | Recomendações de alta severidade abertas além do prazo | Contagem | Zero |

## 8. Modelos

### 8.1 Padrão de segurança do Azure por criticidade (resumo)

| Controle | Crítica | Alta | Média |
|---|---|---|---|
| Assinatura em zona de aterrissagem com políticas herdadas | Obrigatório | Obrigatório | Obrigatório |
| PIM e sem funções permanentes privilegiadas | Obrigatório | Obrigatório | Recomendado |
| Acesso condicional com MFA; resistente a phishing para administradores | Obrigatório | Obrigatório | Obrigatório |
| Identidades gerenciadas e federadas (sem segredos de longa duração) | Obrigatório | Obrigatório | Recomendado |
| Acesso privado a PaaS e acesso público desabilitado | Obrigatório | Obrigatório | Recomendado |
| Chaves do cliente e Key Vault com proteção contra expurgo | Obrigatório (HSM quando exigido) | Obrigatório | Recomendado |
| Backups imutáveis e autorização multiusuário | Obrigatório | Obrigatório | Recomendado |
| Defender for Cloud (CSPM e proteção de cargas) | Obrigatório | Obrigatório | CSPM obrigatório |
| Configurações de diagnóstico e Sentinel | Obrigatório | Obrigatório | Recomendado |
| Trusted Launch, criptografia no host e atualização gerenciada | Obrigatório | Obrigatório | Recomendado |
| IaC com `what-if`, políticas e pipelines com identidade federada | Obrigatório | Obrigatório | Recomendado |

### 8.2 Lista de integração de uma nova assinatura

| Item | Verificação |
|---|---|
| Criada pelo processo padrão, no grupo de gerenciamento correto | |
| Políticas e iniciativas herdadas aplicadas; regiões permitidas | |
| Funções por grupos; PIM configurado; sem atribuições permanentes privilegiadas | |
| Configurações de diagnóstico e Activity Log enviados ao espaço de trabalho central | |
| Defender for Cloud habilitado com os planos definidos | |
| Rede conectada ao hub; NSG e rotas padrão; acesso privado a PaaS | |
| Etiquetas obrigatórias (dono, ambiente, criticidade e classificação) | |
| Bloqueios em recursos críticos | |
| Dono, contato e calendário de revisão registrados | |

## 9. Checklist de segurança no Azure

**Escopo:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 9.1 Estrutura e identidade

- [ ] Hierarquia de grupos de gerenciamento e assinaturas por zonas de aterrissagem; políticas herdadas
- [ ] MFA para todos, resistente a phishing para administradores; autenticação legada bloqueada; acesso condicional em relatório antes de imposição
- [ ] PIM, contas de emergência monitoradas, poucos Administradores Globais; RBAC por grupos e menor privilégio
- [ ] Identidades gerenciadas e federadas como padrão; segredos de aplicativos de curta duração

### 9.2 Dados, rede e cargas

- [ ] Acesso público e chaves compartilhadas desabilitados em armazenamento; Key Vault com RBAC e proteção contra expurgo; bancos com autenticação do Entra
- [ ] Acesso privado a PaaS; Firewall, WAF e DDoS conforme a criticidade; Bastion e just-in-time
- [ ] VMs com Trusted Launch e Defender for Servers; AKS, ACR, App Service e Functions conforme os padrões

### 9.3 Detecção, resposta e governança

- [ ] Registros do Azure, do Entra e de recursos centralizados, com retenção e exportação imutável; Sentinel com catálogo de detecções validado
- [ ] Defender for Cloud com recomendações com donos e prazos; pontuação segura acompanhada
- [ ] Playbooks de resposta para identidade, VM, armazenamento, chaves e locatário; evidências preservadas
- [ ] Indicadores reportados mensalmente; revisão trimestral e exercícios semestrais

## 10. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem exposição pública de dados, privilégios permanentes excessivos ou ausência de registros críticos, com plano e prazos |
| Não conforme | Administradores Globais ou Proprietários permanentes em excesso, ausência de MFA para administradores, dados expostos por acesso público, registros do Entra e do Activity Log sem exportação, ausência de Defender em cargas críticas, ou ausência de playbooks de resposta; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 11. Exemplo prático: resultado de um ano de programa de segurança no Azure

| Indicador | Início | Após 12 meses |
|---|---|---|
| Assinaturas sob grupos de gerenciamento com políticas | 0 de 31 | 31 de 31 |
| Proprietários permanentes em produção | 26 | 0 |
| Administradores Globais permanentes | 11 | 0 (3 elegíveis e 2 de emergência) |
| Usuários com MFA exigido | 60% | 100% |
| Contas de armazenamento com acesso público ou chave compartilhada | 58 | 0 |
| Entidades de serviço com segredos de longa duração | 143 | 4 (exceções com alerta) |
| Cobertura de configurações de diagnóstico em recursos críticos | 40% | 100% |
| Pontuação segura | 49% | 87% |
| Tempo médio de reconhecimento de alertas de alta severidade | 3 horas | 14 minutos |
| Incidentes por configuração ou por credenciais | 3 | 0 |

## 12. Casos de uso corporativos

- Painel de segurança do Azure com pontuação segura, conformidade, identidade e alertas por equipe.
- Catálogo de detecções em KQL versionado e validado em exercícios de equipe roxa.
- Relatórios mensais ao comitê de riscos e evidências de conformidade para auditorias.

## 13. Normas e frameworks relevantes

- Microsoft Cloud Security Benchmark (Registro e detecção de ameaças, Resposta a incidentes, Postura); CIS Microsoft Azure Foundations Benchmark (registro e monitoramento)
- NIST SP 800-53 Rev. 5 (AU, SI, IR e CA); NIST SP 800-61; ISO/IEC 27002:2022 (8.15, 8.16 e 5.24 a 5.28)
- MITRE ATT&CK for Cloud; pastas 13, 17, 22 e 23 deste repositório

## 14. Referências

- Microsoft. Azure Monitor, Microsoft Defender for Cloud, Microsoft Sentinel e Microsoft Defender XDR (documentação vigente).
- Microsoft. Microsoft Cloud Security Benchmark e CIS Microsoft Azure Foundations Benchmark.
- Pastas 13, 22 e 23 deste repositório.
