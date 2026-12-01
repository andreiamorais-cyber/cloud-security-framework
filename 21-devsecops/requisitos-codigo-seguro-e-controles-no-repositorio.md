# Requisitos, Código Seguro e Controles no Repositório

> **Objetivo pedagógico:** aplicar a segurança nas fases de planejamento e de codificação: definir **requisitos de segurança** verificáveis (OWASP ASVS), adotar **padrões de código seguro** e referências de ameaças (OWASP Top 10, API Security Top 10 e CWE Top 25), prevenir problemas antes do envio com **ganchos de pré-commit** (segredos, Dockerfile e IaC), impor **revisão de código** e **proteção de ramos**, usar **commits assinados** e **CODEOWNERS**, escrever regras de **SAST** próprias e verificar a configuração do repositório.

## 1. Requisitos de segurança

| Prática | Descrição |
|---|---|
| Requisitos verificáveis | Escritos como critérios de aceitação testáveis (pasta 14, arquivo 5) |
| OWASP ASVS (Application Security Verification Standard) | Catálogo de requisitos de segurança de aplicações em três níveis (nível 1: básico; nível 2: padrão para a maioria; nível 3: alta garantia); use a versão vigente |
| Seleção por criticidade | Nível 1 para aplicações de baixo risco, nível 2 para a maioria e nível 3 para as críticas |
| Requisitos regulatórios e contratuais | LGPD, PCI DSS e normas setoriais traduzidos em requisitos de produto |
| Histórias de segurança e casos de abuso | "Como atacante, tento acessar o extrato de outro cliente" com critério de aceitação de acesso negado |
| Definição de pronto (*Definition of Done*) | Inclui verificações de segurança aprovadas, revisão e testes |
| Modelagem de ameaças | Leve no refinamento do backlog e aprofundada para mudanças relevantes (pasta 14, arquivo 6) |

## 2. Padrões de código seguro

| Referência | Uso |
|---|---|
| OWASP Top 10 (aplicações web) | Principais categorias de riscos: controle de acesso quebrado, falhas criptográficas, injeção, projeto inseguro, configuração incorreta, componentes vulneráveis, falhas de autenticação, falhas de integridade, falhas de registro e SSRF |
| OWASP API Security Top 10 | Riscos de APIs: autorização quebrada em nível de objeto e de propriedade, autenticação quebrada, consumo irrestrito de recursos e outros |
| CWE Top 25 | Fraquezas mais perigosas de software, atualizadas anualmente |
| OWASP Cheat Sheet Series | Guias práticos por tema (autenticação, sessões, validação, criptografia e outros) |
| Guias por linguagem e por *framework* | Padrões internos adaptados, com exemplos aprovados |
| Bibliotecas aprovadas | Bibliotecas de criptografia, autenticação e validação já avaliadas |

| Prática | Descrição |
|---|---|
| Validação de entradas e codificação de saídas | Validar no servidor; consultas parametrizadas; codificação contextual |
| Autenticação e autorização no servidor | Verificação por objeto em toda requisição; sem confiar em dados do cliente |
| Criptografia com bibliotecas padrão | Sem algoritmos próprios; chaves em cofres (pasta 10) |
| Tratamento de erros e registros seguros | Sem detalhes internos em respostas; sem dados sensíveis em registros |
| Gestão de dependências | Versões fixadas e atualização controlada (pasta 15) |
| Segredos fora do código | Cofre e identidade da carga (pasta 18, arquivo 6) |
| Treinamento contínuo | Oficinas práticas e desafios com os padrões da organização |

## 3. Ganchos de pré-commit

Os **ganchos de pré-commit** executam verificações **na máquina do desenvolvedor**, antes de o código chegar ao repositório, dando feedback imediato. Eles **não substituem** as verificações no pipeline (podem ser contornados localmente), mas reduzem o retrabalho.

```yaml
# .pre-commit-config.yaml — exemplo ilustrativo (ajuste as versões; confirme os identificadores nos repositórios das ferramentas)
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks
  - repo: https://github.com/hadolint/hadolint
    rev: v2.12.0
    hooks:
      - id: hadolint
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.96.1
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
```

```bash
# Instalação e execução dos ganchos (na máquina do desenvolvedor)
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

| Gancho | Finalidade |
|---|---|
| Varredura de segredos (por exemplo, gitleaks) | Impedir o envio de chaves e senhas |
| Linter de Dockerfile (Hadolint) | Boas práticas e segurança (pasta 19, arquivo 2) |
| Formatação e validação de IaC | Qualidade e erros antes do pipeline |
| Verificações de arquivos grandes e chaves privadas | Evitar o envio acidental |

Complementos no lado do servidor: **proteção contra o envio de segredos** (*push protection*) nas plataformas de código, que bloqueia o envio quando detecta credenciais conhecidas.

## 4. Revisão de código e proteção de ramos

| Controle | Descrição |
|---|---|
| Ramo principal protegido | Sem *push* direto; alterações por *pull request* |
| Revisão obrigatória | Ao menos uma (duas para sistemas críticos) aprovação de pessoas diferentes do autor |
| Verificações de status obrigatórias | O pipeline de segurança deve passar antes do *merge* |
| Resolução de conversas | Comentários de revisão resolvidos antes do *merge* |
| Descartar aprovações obsoletas | Novas alterações exigem nova revisão |
| Commits assinados | Rastreabilidade e autenticidade da autoria |
| Histórico linear e proibição de *force push* | Integridade do histórico |
| CODEOWNERS | Revisores obrigatórios por área sensível (por exemplo, infraestrutura, pipelines e criptografia) |
| Aplicação a administradores | Regras valem também para administradores (sem exceções silenciosas) |
| Revisão de segurança focada | Mudanças em autenticação, autorização, criptografia, pipelines e IaC de contas críticas exigem a revisão da segurança ou de um campeão |

### Exemplo de CODEOWNERS (ilustrativo)

```
# Arquivo CODEOWNERS: revisores obrigatórios por caminho
/infra/                      @organizacao-exemplo/plataforma
/.github/workflows/          @organizacao-exemplo/seguranca @organizacao-exemplo/plataforma
/src/autenticacao/           @organizacao-exemplo/seguranca
/Dockerfile                  @organizacao-exemplo/plataforma
```

### O que o revisor deve olhar (lista curta de segurança)

| Pergunta | Foco |
|---|---|
| A autorização é verificada no servidor, por objeto? | Controle de acesso quebrado |
| As entradas são validadas e as consultas parametrizadas? | Injeção |
| Há segredos, chaves ou dados pessoais no código ou nos registros? | Vazamentos |
| Novas dependências ou ações de terceiros foram adicionadas? São confiáveis e fixadas? | Cadeia de suprimentos |
| A mudança altera permissões, redes ou exposição? | IaC e configuração |
| Os testes cobrem os casos de abuso? | Qualidade da segurança |

## 5. SAST e regras próprias

A análise estática de código (SAST) encontra padrões inseguros no código-fonte. Ferramentas comuns: **CodeQL**, **Semgrep** e **SonarQube**. Regras próprias permitem codificar os **padrões da organização**.

```yaml
# Regra ilustrativa do Semgrep: consulta SQL montada por formatação de texto (Python)
rules:
  - id: sql-por-concatenacao
    languages: [python]
    severity: ERROR
    message: "Consulta SQL montada por concatenação ou f-string: use consultas parametrizadas."
    pattern-either:
      - pattern: $CURSOR.execute(f"...")
      - pattern: $CURSOR.execute("..." + $ENTRADA)
      - pattern: $CURSOR.execute("..." % $ENTRADA)
```

```bash
# Executar a regra localmente e testar (somente leitura sobre o código; confirme a sintaxe na versão instalada)
semgrep --config regras/sql-por-concatenacao.yml src/
```

Teste as regras com exemplos positivos e negativos (o Semgrep oferece um mecanismo de testes de regras) para controlar falsos positivos antes de impô-las.

## 6. Verificação da configuração do repositório

```bash
# GitHub: proteção do ramo principal (requer permissões de administração do repositório; somente leitura)
gh api repos/organizacao-exemplo/extratos/branches/main/protection \
  --jq '{revisoes: .required_pull_request_reviews.required_approving_review_count, verificacoes: .required_status_checks.contexts, administradores: .enforce_admins.enabled, commitsAssinados: .required_signatures.enabled, forcePush: .allow_force_pushes.enabled}'
```

Plataformas recentes também oferecem **conjuntos de regras** (*rulesets*) em nível de organização. Padronize as regras por criticidade e **verifique periodicamente** o desvio (por exemplo, repositórios sem proteção de ramo).

```mermaid
flowchart LR
    A["Desenvolvedor: gancho de pré-commit (segredos, Dockerfile e IaC)"] --> B["Pull request"]
    B --> C["Verificações automáticas: SAST, SCA, segredos e IaC (arquivo 3)"]
    C --> D["Revisão por pares e CODEOWNERS"]
    D --> E{"Verificações e revisões aprovadas, commits assinados?"}
    E -- "Sim" --> F["Merge no ramo protegido"]
    E -- "Não" --> G["Correção e nova revisão"]
```

## 7. Exemplo prático: padrões de repositório para uma plataforma de pagamentos

| Item | Antes | Depois |
|---|---|---|
| Requisitos | Sem requisitos de segurança escritos | ASVS nível 2 (nível 3 para pagamentos), traduzido em critérios de aceitação por história |
| Ramo principal | 31% dos repositórios sem proteção; *push* direto frequente | 100% com proteção, revisão obrigatória e verificações exigidas |
| Revisão | Sem CODEOWNERS | CODEOWNERS para infraestrutura, pipelines e autenticação |
| Segredos | 14 segredos descobertos em repositórios no último ano | Ganchos e proteção contra envio de segredos; 0 novos segredos em 6 meses |
| Commits | Sem assinatura | Commits assinados exigidos nos repositórios críticos |
| SAST | Regras genéricas e ruidosas | Regras próprias para padrões da organização (SQL, autorização e criptografia), com testes |
| Resultado | Redução de 60% em vulnerabilidades de código encontradas após a fusão; revisão focada em riscos altos | |

## 8. Casos de uso corporativos

- Padrão de repositório (proteção de ramos, CODEOWNERS e commits assinados) aplicado por conjuntos de regras da organização.
- Catálogo de requisitos de segurança (ASVS) por nível de criticidade, usado no planejamento.
- Regras de SAST próprias mantidas com testes e revisadas periodicamente.

## 9. Normas e frameworks relevantes

- OWASP ASVS, Top 10, API Security Top 10 e Cheat Sheet Series; CWE Top 25; NIST SP 800-218 (PW.1, PW.4, PW.5 e PW.7)
- ISO/IEC 27002:2022 (8.4 acesso ao código-fonte; 8.25 a 8.29 e 8.32); NIST SP 800-53 Rev. 5 (SA-11, SA-15 e CM-3)
- Documentação de proteção de ramos e de conjuntos de regras das plataformas de código; pre-commit, Gitleaks e Semgrep

## 10. Checklist operacional: repositório e código

- [ ] Requisitos de segurança (ASVS) por nível de criticidade, traduzidos em critérios de aceitação
- [ ] Padrões de código seguro, bibliotecas aprovadas e treinamento contínuo
- [ ] Ganchos de pré-commit e proteção contra o envio de segredos em todos os repositórios
- [ ] Ramo principal protegido: pull request, revisão obrigatória, verificações exigidas, sem *force push*, regras valendo para administradores
- [ ] CODEOWNERS para áreas sensíveis; revisão de segurança para mudanças de alto risco
- [ ] Commits assinados exigidos em repositórios críticos
- [ ] SAST com regras da organização, testadas, com tratamento de falsos positivos
- [ ] Verificação periódica da configuração dos repositórios e correção de desvios
- [ ] Revisão anual dos padrões

## 11. Referências

- OWASP. Application Security Verification Standard; Top 10; API Security Top 10; Cheat Sheet Series.
- MITRE. CWE Top 25 Most Dangerous Software Weaknesses.
- pre-commit (pre-commit.com); Gitleaks; Semgrep (semgrep.dev) e CodeQL (documentação).
- Pastas 10, 14, 15 e 18 deste repositório.
