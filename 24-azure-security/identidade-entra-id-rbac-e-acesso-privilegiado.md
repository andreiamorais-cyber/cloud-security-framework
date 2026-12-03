# Identidade, Entra ID, RBAC e Acesso Privilegiado

> **Objetivo pedagógico:** proteger a identidade no Azure: configurar o **Microsoft Entra ID** (MFA resistente a phishing, **acesso condicional**, bloqueio de autenticação legada, proteção de identidade), gerir **acesso privilegiado** com **Privileged Identity Management (PIM)** e contas de emergência, distinguir **funções do Entra** de **funções do Azure RBAC**, usar **identidades gerenciadas e federadas** para cargas (evitando segredos), controlar **registros de aplicativos e consentimentos**, e auditar com comandos de leitura.

> **Nota:** recursos e licenciamentos do Entra (por exemplo, PIM e proteção de identidade exigem licenças Premium) e os cronogramas de **MFA obrigatória** para portais e ferramentas de linha de comando evoluem: **confirme na documentação vigente**.

## 1. Dois planos de permissão

| Plano | Escopo | Exemplos de funções |
|---|---|---|
| **Funções do Microsoft Entra ID** | Administração do **diretório** e dos serviços de identidade (usuários, grupos, acesso condicional, aplicativos) | Administrador Global, Administrador de Segurança, Administrador de Acesso Condicional, Administrador de Aplicativos |
| **Azure RBAC** | Gerenciamento de **recursos do Azure** (máquinas virtuais, armazenamento, bancos, redes) | Proprietário (*Owner*), Colaborador (*Contributor*), Leitor (*Reader*), Administrador de Acesso de Usuário (*User Access Administrator*) e funções específicas por serviço |

Os planos são **independentes**: um Administrador Global do Entra não tem acesso automático a recursos do Azure, mas **pode elevar o próprio acesso** para administrar todas as assinaturas do locatário (recurso "Gerenciamento de acesso para recursos do Azure"). Proteja o Administrador Global como o **ativo mais crítico** do ambiente, e monitore o uso da elevação.

## 2. Autenticação forte e acesso condicional

### 2.1 MFA e métodos de autenticação

| Prática | Descrição |
|---|---|
| MFA para todos os usuários | Exigir autenticação multifator por **acesso condicional** (ou, em locatários simples, pelos padrões de segurança) |
| MFA resistente a phishing | Chaves de segurança FIDO2, *passkeys* e Windows Hello para Empresas, especialmente para **administradores** (força de autenticação) |
| MFA obrigatória pela Microsoft | A Microsoft vem exigindo MFA para acesso ao portal do Azure e, em fases, a ferramentas como a CLI, o PowerShell e ferramentas de IaC: confirme o calendário vigente e planeje as **identidades de carga** para essas ferramentas |
| Desabilitar métodos fracos | Reduzir o uso de SMS e de chamadas de voz |
| Registro seguro de métodos | Exigir verificação forte para registrar e alterar métodos de autenticação |
| Proteção por senha | Lista de senhas proibidas e proteção contra ataques de pulverização de senhas |

### 2.2 Políticas de acesso condicional (linha de base recomendada)

| Política | Objetivo |
|---|---|
| Exigir MFA para todos os usuários | Proteção contra credenciais roubadas |
| Exigir MFA resistente a phishing para funções administrativas | Proteger contas de alto valor |
| Bloquear autenticação legada | Protocolos que não suportam MFA (IMAP, POP, SMTP básico) |
| Exigir dispositivo em conformidade ou ingressado para acesso a aplicações críticas | Reduzir o risco de dispositivos não confiáveis |
| Bloquear ou exigir ação para entradas de **risco** (proteção de identidade) | Risco de entrada e risco de usuário |
| Restringir acesso de administração (portais do Azure e do Entra) a dispositivos e locais confiáveis | Reduzir a superfície |
| Exigir termos de uso e controles de sessão em aplicações sensíveis | Governança |
| Políticas para **identidades de carga** (acesso condicional para entidades de serviço) | Restringir uso por locais e riscos, quando licenciado |
| Avaliação contínua de acesso (CAE) e proteção de token | Reduzir o impacto de roubo de tokens (pasta 06, arquivo 2) |

**Boas práticas de operação:** implantar em **modo somente relatório** antes de impor; manter **exclusões mínimas e documentadas** (as contas excluídas de acesso condicional são alvos preferenciais, arquivo 8); revisar periodicamente; e **monitorar alterações** nas políticas (arquivo 7).

## 3. Acesso privilegiado: PIM e contas de emergência

### 3.1 Privileged Identity Management (PIM)

| Recurso | Descrição |
|---|---|
| Atribuições **elegíveis** | O usuário não tem a função permanentemente; **ativa** quando precisa, por tempo limitado |
| Aprovação e justificativa | Ativação de funções críticas exige justificativa e, quando definido, aprovação |
| MFA na ativação | Autenticação reforçada ao ativar |
| Duração máxima e notificações | Ativações curtas (por exemplo, de 1 a 8 horas) com alertas |
| Revisões de acesso | Revisões periódicas das atribuições elegíveis e ativas |
| Cobertura | Funções do **Entra**, funções do **Azure RBAC** (por assinatura, grupo de gerenciamento e recurso) e **grupos** com acesso privilegiado |
| Registro e alertas | Histórico de ativações e alertas de padrões suspeitos (por exemplo, administradores permanentes em excesso) |

### 3.2 Contas de emergência (*break-glass*)

| Prática | Descrição |
|---|---|
| Quantidade | Duas ou mais contas **apenas em nuvem**, não vinculadas a pessoas |
| Função | Administrador Global permanente, para uso **somente em emergências** (por exemplo, falha do provedor de MFA ou do acesso condicional) |
| Autenticação | Credenciais longas e armazenadas com segurança (cofre físico ou procedimento de custódia dividida); preferir chaves de segurança FIDO2 ou autenticação por certificado, conforme a política |
| Exclusões | Excluídas das políticas de acesso condicional **apenas se necessário** e compensadas por monitoramento rigoroso |
| Monitoramento | **Alerta imediato** a qualquer uso (entrada e atividade) |
| Teste | Exercícios periódicos de uso, com verificação do alerta e rotação das credenciais |

### 3.3 Princípios de privilégio

| Princípio | Prática |
|---|---|
| Poucos Administradores Globais | Em geral, menos de cinco, e **sem uso diário**; usar funções com menor privilégio (Administrador de Segurança, de Acesso Condicional e outras) |
| Contas administrativas separadas | Contas dedicadas (nativas da nuvem) para administração, distintas das contas de uso diário |
| Estações de acesso privilegiado | Dispositivos protegidos para administração (pasta 06, arquivo 4) |
| Sem atribuições permanentes em produção | Funções elegíveis por PIM |
| Revisões de acesso | Periódicas, com remoção do que não é usado |
| Convidados (B2B) | Governança de contas externas, expiração e revisão |

## 4. Azure RBAC

| Elemento | Descrição |
|---|---|
| Escopos | Grupo de gerenciamento, assinatura, grupo de recursos e recurso; as atribuições são **herdadas** |
| Funções internas e personalizadas | Preferir funções específicas por serviço; criar funções personalizadas para necessidades específicas, com **ações mínimas** |
| Proprietário e Administrador de Acesso de Usuário | Podem conceder acesso: restringir fortemente; em produção, apenas elegíveis por PIM |
| Atribuições de negação (*deny assignments*) | Usadas por serviços gerenciados (por exemplo, para proteger recursos de blueprints e de aplicativos gerenciados) |
| Condições de atribuição (ABAC) | Restringem uma atribuição por atributos (por exemplo, acesso a *blobs* com determinadas etiquetas) |
| Grupos em vez de usuários | Atribuir funções a **grupos** do Entra |
| Atribuições a identidades de carga | Identidades gerenciadas e entidades de serviço com o mínimo necessário |

```bash
# Proprietários (Owner) e Administradores de Acesso de Usuário, inclusive herdados, em todos os escopos acessíveis — somente leitura
az role assignment list --all --include-inherited \
  --query "[?roleDefinitionName=='Owner' || roleDefinitionName=='User Access Administrator'].{principal:principalName, tipo:principalType, funcao:roleDefinitionName, escopo:scope}" \
  --output table

# Funções personalizadas (revisar permissões amplas) — somente leitura
az role definition list --custom-role-only true --query "[].{nome:roleName, acoes:permissions[0].actions}" --output json

# Atribuições de funções do diretório (Entra) via Microsoft Graph — somente leitura (requer permissões de leitura)
az rest --method GET --url "https://graph.microsoft.com/v1.0/roleManagement/directory/roleAssignments?\$expand=principal" \
  --query "value[].{funcao:roleDefinitionId, principal:principal.displayName}" --output table

# Políticas de acesso condicional (nome, estado e condições resumidas) — somente leitura (requer Policy.Read.All)
az rest --method GET --url "https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies" \
  --query "value[].{nome:displayName, estado:state}" --output table
```

## 5. Identidades de carga: sem segredos

| Mecanismo | Descrição | Quando usar |
|---|---|---|
| **Identidades gerenciadas** (atribuídas pelo sistema ou pelo usuário) | O Azure emite e gira as credenciais automaticamente; a carga obtém tokens sem segredos | **Padrão** para cargas no Azure (VMs, App Service, Functions, Container Apps, AKS e outros) |
| **Credenciais federadas** (federação de identidade de carga) | Entidades de serviço ou aplicativos confiam em tokens de um provedor externo (por exemplo, GitHub Actions e clusters Kubernetes), sem segredos armazenados | Pipelines de CI/CD e cargas fora do Azure (pasta 21, arquivo 4) |
| Entidades de serviço com certificado | Credencial de certificado em vez de segredo | Quando a federação não é possível |
| Entidades de serviço com segredo | Segredo com validade e rotação | **Último recurso**: curta duração, em cofre e com alertas de expiração e de uso |

### Registros de aplicativos e consentimentos

| Risco | Controle |
|---|---|
| Segredos de aplicativos de longa duração | Limitar validade; preferir certificados e credenciais federadas; revisar periodicamente |
| Permissões de API excessivas | Princípio do menor privilégio; revisão das permissões concedidas |
| Consentimento de usuários a aplicativos maliciosos (*consent phishing*) | Política de consentimento restrita; fluxo de aprovação do administrador (pasta 12, arquivo 6) |
| Aplicativos de múltiplos locatários | Avaliar a necessidade e as proteções |
| Proprietários de aplicativos | Quem pode adicionar credenciais: restringir e monitorar |
| Aplicativos órfãos | Remover entidades de serviço e registros sem dono |

```bash
# Identidades gerenciadas atribuídas pelo usuário na assinatura — somente leitura
az identity list --query "[].{nome:name, grupo:resourceGroup, idPrincipal:principalId}" --output table

# Registros de aplicativos e datas de expiração das credenciais (revisão de segredos longos) — somente leitura
az ad app list --all --query "[].{nome:displayName, appId:appId, segredos:passwordCredentials[].endDateTime, certificados:keyCredentials[].endDateTime}" --output json
```

## 6. Auditoria e monitoramento da identidade

| O que monitorar | Fonte |
|---|---|
| Entradas de risco, falhas e anomalias | Registros de entrada do Entra e proteção de identidade |
| Alterações de funções, de PIM e de acesso condicional | Registros de auditoria do Entra |
| Uso das contas de emergência | Alerta imediato |
| Criação e alteração de credenciais de aplicativos e de entidades de serviço | Registros de auditoria |
| Novos consentimentos de aplicativos | Registros de auditoria |
| Elevação de acesso do Administrador Global ao Azure | Registros de atividade do Azure |
| Atribuições de funções do Azure RBAC | Registro de atividades |

Envie os **registros de entrada e de auditoria do Entra** para o Log Analytics/Sentinel (configurações de diagnóstico do Entra), pois a **retenção padrão é curta** (pasta 23, arquivo 4).

## 7. Exemplo prático: endurecimento da identidade de um locatário

| Item | Antes | Depois |
|---|---|---|
| Administradores Globais | 11 permanentes, usados no dia a dia | 3 elegíveis por PIM, com MFA resistente a phishing, e 2 contas de emergência monitoradas |
| Acesso condicional | MFA para 60% dos usuários; autenticação legada habilitada | MFA para todos; autenticação legada bloqueada; MFA resistente a phishing para administradores; entradas de alto risco bloqueadas |
| Proprietários em produção | 26 permanentes | 0 permanentes; elegíveis por PIM, com aprovação |
| Entidades de serviço | 143 com segredos de até 2 anos de validade | 71% migradas para identidades gerenciadas ou credenciais federadas; os segredos restantes com 90 dias e alerta de expiração |
| Consentimentos | Usuários podiam consentir permissões amplas | Consentimento restrito, com fluxo de aprovação |
| Monitoramento | Sem alertas | Alertas para uso das contas de emergência, alterações de acesso condicional e de PIM, e novas credenciais de aplicativos |
| Resultado | Superfície de privilégio permanente reduzida em 90%; nenhuma credencial de aplicativo de longa duração em produção | |

## 8. Casos de uso corporativos

- Modelo de identidade e acesso privilegiado com PIM, contas de emergência e revisões de acesso.
- Baseline de acesso condicional versionado e verificado.
- Programa de migração de segredos de aplicativos para identidades gerenciadas e federadas.

## 9. Normas e frameworks relevantes

- Microsoft Cloud Security Benchmark (domínios Gerenciamento de identidades, Acesso privilegiado e Controle de acesso); CIS Microsoft Azure Foundations Benchmark (seção de identidade)
- NIST SP 800-53 Rev. 5 (AC e IA); NIST SP 800-63B; NIST SP 800-207; ISO/IEC 27002:2022 (5.15 a 5.18, 8.2 e 8.5)
- CSA CCM v4 (IAM); pasta 06 deste repositório

## 10. Checklist operacional: identidade no Azure

- [ ] MFA para todos os usuários; MFA resistente a phishing para administradores; autenticação legada bloqueada; implantação de políticas em modo de relatório antes da imposição
- [ ] Poucos Administradores Globais, sem uso diário; funções com menor privilégio; contas administrativas separadas
- [ ] PIM para funções do Entra e do Azure RBAC; sem atribuições permanentes em produção; revisões de acesso
- [ ] Contas de emergência protegidas, monitoradas e testadas; exclusões de acesso condicional mínimas e documentadas
- [ ] Azure RBAC por grupos, em escopos adequados, com funções específicas; Proprietário e Administrador de Acesso de Usuário restritos
- [ ] Identidades gerenciadas e credenciais federadas como padrão para cargas; segredos de aplicativos de curta duração, com rotação e alertas
- [ ] Política de consentimento restrita; revisão de permissões e de aplicativos órfãos
- [ ] Registros de entrada e de auditoria do Entra enviados ao SIEM com retenção suficiente; alertas definidos
- [ ] Revisão trimestral de acessos e de políticas

## 11. Referências

- Microsoft. Microsoft Entra ID: Conditional Access, Privileged Identity Management, Workload Identity Federation e Managed Identities (documentação vigente).
- Microsoft. Azure RBAC e Emergency access accounts (documentação).
- Pastas 06, 07 e 12 deste repositório.
