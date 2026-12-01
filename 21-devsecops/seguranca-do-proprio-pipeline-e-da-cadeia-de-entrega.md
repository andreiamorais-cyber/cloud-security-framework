# Segurança do Próprio Pipeline e da Cadeia de Entrega

> **Objetivo pedagógico:** tratar o pipeline como um **ativo crítico**: conhecer os dez riscos do **OWASP Top 10 CI/CD Security Risks**; eliminar credenciais estáticas com **federação OIDC**; aplicar **permissões mínimas** aos fluxos de trabalho; evitar a **injeção por entradas não confiáveis** em fluxos (e a execução de código de *pull requests* com privilégios); proteger os **executores**; fixar **ações e dependências de terceiros**; garantir a **integridade dos artefatos**; e verificar a configuração com comandos de leitura e ferramentas de análise.

> **Segurança:** os exemplos de injeção são **defensivos**: mostram o padrão inseguro para reconhecê-lo e a correção. Teste em repositório de laboratório. Os identificadores são fictícios.

## 1. Por que o pipeline é um alvo

O pipeline tem acesso a **código-fonte, segredos, identidades de implantação e produção**. Quem o controla pode **inserir código malicioso nos artefatos**, **roubar credenciais** ou **implantar diretamente em produção**, contornando os demais controles.

| Fato | Consequência |
|---|---|
| Executa código de muitas pessoas, de dependências e de ações de terceiros | Superfície ampla de execução de código |
| Detém credenciais poderosas | Comprometimento amplia o impacto |
| Configurado como código, editável por *pull requests* | Alterar o fluxo de trabalho pode bastar para executar comandos |
| Raramente monitorado como produção | Ataques passam despercebidos |

## 2. OWASP Top 10 CI/CD Security Risks

| ID | Risco | Descrição resumida | Controle principal |
|---|---|---|---|
| CICD-SEC-1 | Mecanismos de controle de fluxo insuficientes | Alterações chegam à produção sem revisão ou aprovação | Proteção de ramos, revisão obrigatória e aprovações de ambiente |
| CICD-SEC-2 | Gestão de identidade e acesso inadequada | Contas e permissões excessivas ou sem controle no sistema de CI/CD | Privilégio mínimo, MFA, SSO e revisão de acessos |
| CICD-SEC-3 | Abuso da cadeia de dependências | Pacotes e ações maliciosos ou comprometidos | Fixação, repositório interno e revisão (pasta 15, arquivo 6) |
| CICD-SEC-4 | Execução de pipeline envenenada | Alteração do fluxo para executar código com os privilégios do pipeline | Separar verificações sem privilégios de implantações privilegiadas; proteger arquivos de fluxo |
| CICD-SEC-5 | Controles de acesso baseados no pipeline insuficientes | Pipelines com acesso excessivo a recursos e a segredos | Permissões por fluxo e por ambiente; credenciais temporárias |
| CICD-SEC-6 | Higiene de credenciais insuficiente | Segredos expostos, de longa duração ou compartilhados | Cofres, federação OIDC e rotação |
| CICD-SEC-7 | Configuração insegura de sistemas | Executores e plataformas sem endurecimento | Executores efêmeros, atualizados e isolados |
| CICD-SEC-8 | Uso não governado de serviços de terceiros | Integrações e aplicativos com permissões amplas | Inventário, aprovação e revisão |
| CICD-SEC-9 | Validação de integridade de artefatos inadequada | Artefatos não verificados entre as etapas | Assinatura, proveniência e verificação (pasta 19, arquivo 3) |
| CICD-SEC-10 | Registro e visibilidade insuficientes | Ataques ao pipeline não detectados | Registros de auditoria e alertas |

## 3. Credenciais: federação OIDC em vez de chaves estáticas

Os provedores de CI/CD emitem **tokens OIDC de curta duração** que identificam o **repositório, o ramo e o ambiente** do fluxo de trabalho. A nuvem confia nesses tokens e entrega **credenciais temporárias** a um papel, **sem chaves armazenadas** (pasta 06, arquivo 5).

### Política de confiança de um papel de implantação (AWS, ilustrativo)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:organizacao-exemplo/extratos:environment:producao"
        }
      }
    }
  ]
}
```

A condição `sub` **restringe o papel** a um repositório e a um ambiente específicos. **Sem essa condição**, qualquer repositório da plataforma poderia assumir o papel. O número da conta e os nomes são **fictícios**.

### Uso no fluxo de trabalho

```yaml
jobs:
  implantar:
    runs-on: ubuntu-latest
    environment: producao          # exige aprovação de revisores definidos no ambiente
    permissions:
      id-token: write              # necessário para solicitar o token OIDC
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::111122223333:role/papel-implantacao-extratos
          aws-region: sa-east-1
      - run: ./implantar.sh
```

Práticas adicionais: **papéis diferentes por ambiente** (homologação e produção), permissões mínimas em cada papel (somente o necessário para implantar), **aprovação por revisores** no ambiente de produção e **registro** das assunções de papéis (pasta 13).

## 4. Permissões e configuração dos fluxos de trabalho

| Prática | Descrição |
|---|---|
| Permissões mínimas do token do fluxo | Padrão de **somente leitura** em nível de organização e elevação por *job* (`permissions`) |
| Ambientes com revisores obrigatórios | Produção só executa com aprovação; segredos de ambiente expostos apenas ao ambiente |
| Segredos por escopo | Segredos de ambiente em vez de segredos de organização amplos; evitar segredos longos |
| Ações de terceiros fixadas por resumo (SHA) | Etiquetas e ramos são mutáveis e podem ser redirecionados para código malicioso |
| Atualização controlada | Ferramentas (Dependabot e Renovate) propõem atualizações por *pull request* |
| Lista de ações permitidas | Política da organização que restringe as ações e os fluxos reutilizáveis aprovados |
| Fluxos reutilizáveis e modelos centrais | Controlados pela plataforma, com CODEOWNERS |
| Proteção dos arquivos de fluxo | Revisão obrigatória pela segurança ou plataforma para alterações em `.github/workflows/` |
| Artefatos e caches | Evitar confiar em artefatos de fluxos que executam código não confiável; validar integridade |

### Exemplo de fixação por resumo

```yaml
# Inseguro: etiqueta mutável
- uses: actions/checkout@v4

# Seguro: resumo (SHA) imutável do commit, com a versão em comentário para atualizações
- uses: actions/checkout@<SHA-COMPLETO-DO-COMMIT>   # v4.x.x
```

## 5. Injeção por entradas não confiáveis em fluxos (padrão a evitar)

Os campos controlados por usuários externos (título e descrição de *pull requests* e *issues*, nomes de ramos, mensagens de commit) **não devem ser inseridos diretamente em comandos** do fluxo de trabalho. A expressão `${{ ... }}` é substituída **antes** da execução do shell, de modo que valores maliciosos podem **alterar o comando executado**.

```yaml
# INSEGURO: o título do pull request é inserido diretamente no comando do shell
- name: Registrar o título
  run: echo "Título: ${{ github.event.pull_request.title }}"

# SEGURO: o valor passa por variável de ambiente e é tratado como dado
- name: Registrar o título
  env:
    TITULO: ${{ github.event.pull_request.title }}
  run: echo "Título: $TITULO"
```

| Risco relacionado | Orientação |
|---|---|
| `pull_request_target` e `workflow_run` com código de *pull requests* de fontes não confiáveis | Esses gatilhos executam com **privilégios e segredos do repositório de destino**: **nunca** faça checkout nem execute código vindo de *forks* nesses fluxos |
| Fluxos acionados por comentários e rótulos | Validar autor e permissões antes de executar ações privilegiadas |
| Executores autogerenciados em repositórios públicos | Evitar: código de terceiros pode executar no seu ambiente |
| Dependências de scripts baixados na execução | Fixar versões e verificar integridade |

Ferramentas de análise estática de fluxos de trabalho ajudam a detectar esses padrões: **actionlint** e **zizmor**.

```bash
# Análise estática dos fluxos de trabalho (somente leitura sobre os arquivos)
actionlint
zizmor .github/workflows/
```

## 6. Executores e ambientes de execução

| Controle | Descrição |
|---|---|
| Executores efêmeros | Cada execução em uma máquina ou contêiner novo, descartado ao final: evita persistência e vazamento entre execuções |
| Isolamento | Redes segmentadas; sem acesso a redes internas além do necessário; sem credenciais permanentes no executor |
| Executores hospedados versus autogerenciados | Hospedados reduzem a carga de endurecimento; autogerenciados exigem imagens endurecidas, atualização e monitoramento |
| Endurecimento da imagem do executor | Imagens mínimas, atualizadas e com o mínimo de ferramentas (pasta 18, arquivo 2) |
| Controle de saída | Restringir os destinos de rede dos executores; monitorar conexões incomuns |
| Privilégio mínimo do executor | Identidade da máquina com permissões mínimas |
| Ferramentas de proteção em execução | Soluções que monitoram o tráfego e as ações dos fluxos (por exemplo, o Harden-Runner da StepSecurity) |
| Separação por sensibilidade | Executores distintos para verificações de *pull requests* e para implantações em produção |

## 7. Integridade dos artefatos e proveniência

| Prática | Descrição |
|---|---|
| Construir uma vez, promover o mesmo artefato | O que foi testado é o que vai para produção (arquivo 5) |
| Assinatura e atestações | Assinar imagens e artefatos; anexar SBOM e proveniência (pasta 19, arquivo 3) |
| Verificação nas etapas seguintes | Verificar a assinatura e a identidade antes de promover e na admissão |
| Registro de artefatos protegido | Publicação restrita ao pipeline; imutabilidade; varredura |
| Plataforma de construção reforçada | Alvo de níveis crescentes do SLSA: construções hospedadas, isoladas e com proveniência não falsificável |
| Verificação de dependências | Resumos e fontes verificadas (pasta 15) |

## 8. Visibilidade e detecção

| Detecção | Fonte |
|---|---|
| Alteração de arquivos de fluxo de trabalho fora do processo | Registros do repositório e proteção de ramos |
| Novos segredos, novas ações ou novos executores | Registros de auditoria da plataforma de código |
| Uso do papel de implantação fora do fluxo esperado | Registros da nuvem (assunções de papéis por OIDC com `sub` inesperado) |
| Implantações fora do horário ou sem aprovação | Registros do ambiente e do orquestrador |
| Aumento anômalo de execuções ou de consumo | Métricas da plataforma |
| Integrações novas autorizadas na organização | Registros de auditoria |

Envie os **registros de auditoria da plataforma de código e de CI/CD** ao SIEM e crie alertas (pasta 13).

## 9. Verificações de leitura e avaliação

```bash
# GitHub: política de Actions na organização (ações permitidas) e permissões padrão do token em um repositório — somente leitura
gh api orgs/organizacao-exemplo/actions/permissions
gh api repos/organizacao-exemplo/extratos/actions/permissions/workflow \
  --jq '{permissaoPadraoDoToken: .default_workflow_permissions, podAprovarPRs: .can_approve_pull_request_reviews}'

# OpenSSF Scorecard: avaliação automatizada das práticas de segurança de um repositório (requer token de leitura; somente leitura)
scorecard --repo=github.com/organizacao-exemplo/extratos
```

O Scorecard avalia práticas como proteção de ramos, revisão de código, fixação de dependências, permissões de fluxos e uso de ferramentas de análise. Use-o como **diagnóstico** e acompanhe a tendência.

```mermaid
flowchart TD
    A["Pull request de fonte externa ou interna"] --> B["Fluxo SEM privilégios: verificações sem segredos e com token somente leitura"]
    B --> C["Merge no ramo protegido após revisão"]
    C --> D["Fluxo de liberação COM privilégios: ambiente protegido, aprovação e identidade federada (OIDC)"]
    D --> E["Papel de implantação de curta duração, com condições por repositório e ambiente"]
    E --> F["Artefato assinado, verificado e implantado"]
    G["Fronteira de confiança: código não confiável nunca executa com credenciais de produção"] -. "separa" .-> B
    G -. "separa" .-> D
```

## 10. Exemplo prático: endurecimento do pipeline de uma plataforma

| Item | Antes | Depois |
|---|---|---|
| Credenciais | 14 chaves de acesso de longa duração em segredos da organização | 0: federação OIDC com condições por repositório e ambiente |
| Permissões do token | Padrão de leitura e escrita em 60% dos repositórios | Somente leitura por padrão; elevação por job |
| Ações de terceiros | 100% por etiqueta | 100% fixadas por resumo, com atualização por *pull request* automático; lista de ações permitidas |
| Injeção em fluxos | 9 fluxos com entradas de *pull requests* em comandos | Corrigidos para variáveis de ambiente; análise com actionlint e zizmor no pipeline |
| Gatilhos privilegiados | 3 fluxos com `pull_request_target` executando código de *forks* | Reescritos para separar verificações sem privilégios das etapas privilegiadas |
| Executores | Autogerenciados e persistentes, com credenciais locais | Efêmeros, isolados e sem credenciais permanentes |
| Produção | Implantação direta por quem tivesse acesso | Ambiente protegido com revisores, papel de produção restrito ao ramo principal |
| Visibilidade | Sem alertas | Registros de auditoria no SIEM; alertas para alterações de fluxos, de segredos e de integrações |
| Resultado | Em um teste de intrusão, um *pull request* malicioso não conseguiu obter credenciais nem implantar; pontuação média do Scorecard de 4,1 para 7,8 | |

## 11. Casos de uso corporativos

- Padrão de segurança do pipeline (OIDC, permissões, ambientes, ações fixadas e executores) como requisito de plataforma.
- Verificação contínua da configuração dos repositórios e dos fluxos com ferramentas de análise.
- Detecção de alterações em fluxos de trabalho e de uso anômalo de identidades de implantação.

## 12. Normas e frameworks relevantes

- OWASP Top 10 CI/CD Security Risks; NIST SP 800-218 (PS, proteger o software); NIST SP 800-204D (estratégias de integração de práticas de cadeia de suprimentos em pipelines de CI/CD); NIST SP 800-53 Rev. 5 (SA-10, SA-15, SI-7 e CM-5)
- ISO/IEC 27002:2022 (8.4, 8.9, 8.19, 8.25 e 8.32); SLSA; OpenSSF Scorecard; CISA e NSA, Defending Continuous Integration/Continuous Delivery (CI/CD) Environments
- Documentação de OIDC das plataformas de CI/CD e dos provedores de nuvem

## 13. Checklist operacional: segurança do pipeline

- [ ] Inventário de plataformas, repositórios, fluxos, executores e integrações de CI/CD, com donos
- [ ] Credenciais estáticas eliminadas: federação OIDC com condições por repositório, ramo e ambiente; papéis distintos por ambiente
- [ ] Permissões do token do fluxo somente leitura por padrão; elevação por job; segredos por ambiente
- [ ] Ambiente de produção com revisores obrigatórios e restrição ao ramo principal
- [ ] Ações e dependências de terceiros fixadas por resumo, com lista de permitidas e atualização controlada
- [ ] Sem injeção por entradas não confiáveis; gatilhos privilegiados (`pull_request_target` e `workflow_run`) sem execução de código de fontes não confiáveis; análise estática de fluxos no pipeline
- [ ] Executores efêmeros, isolados, endurecidos, com saída controlada; separação entre verificações e implantações
- [ ] Artefatos assinados, com SBOM e proveniência, verificados antes da promoção e da admissão
- [ ] Registros de auditoria do CI/CD enviados ao SIEM, com alertas para alterações críticas
- [ ] Avaliação periódica (Scorecard e revisões) e revisão trimestral

## 14. Referências

- OWASP. Top 10 CI/CD Security Risks (owasp.org/www-project-top-10-ci-cd-security-risks).
- NSA e CISA. Defending Continuous Integration/Continuous Delivery (CI/CD) Environments. 2023.
- GitHub. Security hardening for GitHub Actions e OpenID Connect (documentação).
- OpenSSF Scorecard; actionlint e zizmor (documentação).
- Pastas 06, 13, 15 e 19 deste repositório.
