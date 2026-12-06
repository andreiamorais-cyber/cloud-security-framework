# Identidade, IAM, Contas de Serviço e Acesso Privilegiado

> **Objetivo pedagógico:** proteger a identidade no Google Cloud: proteger os **superadministradores** e a autenticação (verificação em duas etapas e chaves de segurança), usar **federação** com o provedor corporativo, aplicar **IAM** com privilégio mínimo (funções, condições e **políticas de negação**), tratar **contas de serviço** sem chaves (federação de identidade de carga, identidades anexadas e personificação), conhecer os caminhos de **escalonamento de privilégio**, usar **recomendações e análise de políticas** e auditar com comandos de leitura.

> **Segurança:** os comandos são de leitura, com identificadores fictícios. Alterar políticas de IAM pode interromper cargas: teste em projetos de laboratório.

## 1. Identidade humana: Cloud Identity e Workspace

| Controle | Prática |
|---|---|
| Superadministradores | Poucas contas, **dedicadas** e sem uso diário; **chaves de segurança** (FIDO2); contas de emergência armazenadas com segurança, com alerta de uso |
| Verificação em duas etapas | Obrigatória para todos; **chaves de segurança ou passkeys** para administradores |
| Federação com o provedor corporativo | SSO por SAML com o provedor de identidade (por exemplo, Microsoft Entra ID ou Okta) e provisionamento de usuários e grupos |
| **Workforce Identity Federation** | Acesso de identidades externas (sem contas do Cloud Identity) ao Google Cloud, com mapeamento de atributos |
| Acesso sensível ao contexto | Access Context Manager e BeyondCorp Enterprise: nível de acesso por dispositivo, local e identidade (pasta 07) |
| Controle de sessão | Duração de sessão e reautenticação para o console e para a linha de comando |
| Grupos | Permissões atribuídas a **grupos** do provedor, e não a pessoas |
| Desligamento | Remoção da conta no provedor revoga o acesso (pasta 06, arquivo 6) |
| Domínio restrito | Restrição organizacional de **compartilhamento por domínio** (`iam.allowedPolicyMemberDomains`), impedindo a concessão de acesso a contas fora da organização |

## 2. IAM: modelo de permissões

| Elemento | Descrição |
|---|---|
| Principais | Usuários, grupos, contas de serviço, domínios e conjuntos de identidades de federação |
| Funções | **Básicas** (Owner, Editor e Viewer: amplas, **evitar** em produção), **predefinidas** (por serviço, preferir) e **personalizadas** (para necessidades específicas) |
| Políticas de permissão (*allow policies*) | Vinculam principais a funções em um recurso; **herdadas** da organização até o recurso |
| **Condições de IAM** | Restringem uma vinculação por atributos (tempo, recurso, tags e outros) |
| **Políticas de negação** (*deny policies*) | **Negam** permissões específicas a principais, **prevalecendo** sobre permissões concedidas |
| **Limites de acesso de principais** (*principal access boundary*) | Definem a quais recursos um conjunto de principais pode ter acesso, independentemente das permissões concedidas |
| **Privileged Access Manager (PAM)** | Concessões **temporárias** e com aprovação de funções privilegiadas, com justificativa e registro (confirme a disponibilidade) |

### Exemplo de condição de IAM: acesso temporário

```bash
# ALTERA o estado (laboratório): concede a função de visualizador de logs até uma data
gcloud projects add-iam-policy-binding projeto-exemplo \
  --member="group:analistas-seguranca@exemplo.org" \
  --role="roles/logging.viewer" \
  --condition='expression=request.time < timestamp("2026-12-31T23:59:59Z"),title=acesso-temporario-auditoria'
```

### Exemplo de política de negação: impedir a destruição de versões de chaves por quem não é administrador

```json
{
  "displayName": "Negar destruicao de versoes de chaves KMS",
  "rules": [
    {
      "denyRule": {
        "deniedPrincipals": ["principalSet://goog/public:all"],
        "exceptionPrincipals": ["principalSet://goog/group/admins-plataforma@exemplo.org"],
        "deniedPermissions": ["cloudkms.googleapis.com/cryptoKeyVersions.destroy"]
      }
    }
  ]
}
```

A política é anexada a um projeto, pasta ou organização por `gcloud iam policies create ... --kind=denypolicies` (**altera o estado**). Confirme o formato dos principais e das permissões na documentação, **teste em laboratório** e preserve o acesso das contas de resposta.

## 3. Contas de serviço

As contas de serviço são **identidades de cargas**, e também um dos principais vetores de ataque no Google Cloud.

| Risco | Controle |
|---|---|
| **Chaves de contas de serviço** (arquivos JSON de longa duração) | **Desabilitar a criação** por restrição organizacional (`iam.disableServiceAccountKeyCreation`); usar federação e identidades anexadas; as exceções com rotação e alertas |
| Contas de serviço padrão com função **Editor** | Restrição `iam.automaticIamGrantsForDefaultServiceAccounts` para não conceder funções automaticamente; usar contas dedicadas por carga |
| Privilégio excessivo | Uma conta por carga e função; **recomendador de IAM** para remover permissões não usadas |
| **Personificação** (`iam.serviceAccountTokenCreator`) e `iam.serviceAccountUser` (*actAs*) | Caminhos clássicos de **escalonamento de privilégio**: conceder apenas a quem precisa e em escopo restrito; monitorar |
| Contas de serviço entre projetos | Revisar vinculações entre projetos; evitar que contas de um projeto de baixa confiança acessem produção |
| Criação livre de contas de serviço | Restringir a criação (`iam.disableServiceAccountCreation`) em ambientes controlados |
| Contas sem dono ou sem uso | Inventariar, desabilitar e remover |

### Alternativas às chaves

| Carga | Mecanismo |
|---|---|
| Compute Engine, Cloud Run, GKE e funções | **Conta de serviço anexada** ao recurso (credenciais temporárias pelo servidor de metadados) |
| GKE | **Workload Identity Federation para GKE** (mapeia contas de serviço do Kubernetes a principais do IAM, sem chaves) |
| AWS, Azure e provedores OIDC (por exemplo, GitHub Actions e GitLab) | **Workload Identity Federation** (troca de tokens externos por credenciais de curta duração, com condições de atributos como repositório e ramo; pasta 21, arquivo 4) |
| Cargas locais | Federação com certificados ou por provedor OIDC |
| Desenvolvedores | Credenciais de aplicação padrão do usuário e **personificação** de contas de serviço, em vez de chaves |

```bash
# Contas de serviço e chaves gerenciadas pelo usuário (as de risco) — somente leitura
gcloud iam service-accounts list --project=projeto-exemplo --format="table(email, disabled)"
gcloud iam service-accounts keys list --iam-account=sa-api@projeto-exemplo.iam.gserviceaccount.com \
  --managed-by=user --format="table(name.basename(), validAfterTime, validBeforeTime)"

# Titulares com funções básicas (Owner e Editor) em um projeto — somente leitura
gcloud projects get-iam-policy projeto-exemplo --flatten="bindings[].members" \
  --filter="bindings.role:(roles/owner OR roles/editor)" --format="table(bindings.role, bindings.members)"

# Política de IAM da organização (administradores e contas externas) — somente leitura
gcloud organizations get-iam-policy 123456789012 --flatten="bindings[].members" \
  --format="table(bindings.role, bindings.members)"
```

## 4. Análise e redução de privilégios

| Ferramenta | Uso |
|---|---|
| **Recomendador de IAM** | Sugere remover ou substituir funções amplas, com base no uso observado |
| **Policy Analyzer** | Responde "quem tem acesso a este recurso?" e "a quais recursos esta identidade tem acesso?" |
| **Policy Troubleshooter** | Explica por que um acesso é permitido ou negado |
| **Policy Simulator** | Simula o efeito de uma alteração de política antes de aplicá-la |
| Cloud Asset Inventory | Busca de políticas e de recursos em toda a organização |
| Security Command Center | Achados de IAM (por exemplo, funções básicas, contas de serviço com privilégio e chaves antigas) |
| CIEM (edição Enterprise) | Gestão de direitos de acesso em nuvens (confirme a edição) |

```bash
# Quem tem acesso público (allUsers ou allAuthenticatedUsers) em recursos da organização — somente leitura
gcloud asset search-all-iam-policies --scope=organizations/123456789012 \
  --query="policy:allUsers OR policy:allAuthenticatedUsers" --format="table(resource, policy.bindings.role)"

# Recomendações de redução de privilégios em um projeto — somente leitura
gcloud recommender recommendations list --project=projeto-exemplo --location=global \
  --recommender=google.iam.policy.Recommender --format="table(name.basename(), description)"
```

## 5. Escalonamento de privilégio e confiança

| Risco | Controle |
|---|---|
| Permissões que permitem **alterar políticas de IAM** (`setIamPolicy`) ou **criar chaves de contas de serviço** | Restringir fortemente; negar por política de negação; monitorar (arquivo 7) |
| Permissões de implantação (por exemplo, criar instâncias ou funções com uma conta de serviço privilegiada) | Controlar `actAs`; limitar contas de serviço utilizáveis |
| Acesso a metadados e a tokens de contas de serviço por vulnerabilidades de aplicação (SSRF) | Validar destinos; usar contas mínimas; limitar o acesso ao servidor de metadados por contêineres |
| Pipelines com função de proprietário | Federação com papéis mínimos por ambiente (pasta 21) |
| Acesso de terceiros e de fornecedores | Grupos e contas de serviço dedicados, com condições e prazo; Access Transparency e Access Approval para acesso da Google |

## 6. Exemplo prático: endurecimento da identidade

| Item | Antes | Depois |
|---|---|---|
| Superadministradores | 8, usados no dia a dia | 3 dedicados, com chaves de segurança, mais 2 de emergência com alerta |
| Verificação em duas etapas | 70% dos usuários | 100% (chaves de segurança para administradores) |
| Chaves de contas de serviço | 90 chaves de mais de 1 ano | Criação desabilitada por política organizacional; 83 migradas para federação ou contas anexadas; 7 exceções com alerta |
| Funções básicas | 210 vinculações de Owner e Editor | 12, com o recomendador e a substituição por funções predefinidas |
| Compartilhamento externo | Contas pessoais com acesso a projetos | Domínio restrito (`iam.allowedPolicyMemberDomains`) |
| Pipelines | Chaves de longa duração | Workload Identity Federation com condição por repositório e ramo |
| Resultado | Credenciais de longa duração com privilégio reduzidas em 92% | |

## 7. Casos de uso corporativos

- Modelo de identidade com federação, grupos e acesso temporário por PAM ou condições.
- Biblioteca de políticas organizacionais e de negação testadas.
- Programa de eliminação de chaves de contas de serviço.

## 8. Normas e frameworks relevantes

- Google Cloud Architecture Framework (Gerenciamento de identidade e acesso); CIS Google Cloud Platform Foundation Benchmark (seção de IAM)
- NIST SP 800-53 Rev. 5 (AC e IA); NIST SP 800-63B; NIST SP 800-207; ISO/IEC 27002:2022 (5.15 a 5.18, 8.2 e 8.5)
- CSA CCM v4 (IAM); pasta 06 deste repositório

## 9. Checklist operacional: identidade no Google Cloud

- [ ] Superadministradores mínimos, dedicados, com chaves de segurança e alerta de uso; verificação em duas etapas para todos
- [ ] Federação com o provedor corporativo; permissões por grupos; domínio restrito para compartilhamento
- [ ] Sem funções básicas em produção; funções predefinidas e condições; negações para ações críticas
- [ ] Criação de chaves de contas de serviço desabilitada; federação, contas anexadas e Workload Identity para GKE
- [ ] Contas de serviço por carga, com privilégio mínimo; personificação e `actAs` controlados
- [ ] Recomendador, Policy Analyzer e Cloud Asset Inventory usados periodicamente
- [ ] Revisão trimestral de acessos e de contas de serviço

## 10. Referências

- Google Cloud. IAM; Service accounts best practices; Workload Identity Federation; Deny policies; Privileged Access Manager (documentação vigente).
- Pastas 06, 07 e 12 deste repositório.
