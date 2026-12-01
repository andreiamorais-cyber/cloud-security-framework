# Pipeline de CI Seguro e Verificações Automatizadas

> **Objetivo pedagógico:** construir o pipeline de integração contínua com as verificações de segurança nas fases de construção e de teste: segredos, SAST, SCA, IaC, imagens e SBOM; definir **critérios de bloqueio** proporcionais (distinguindo achados **novos** dos existentes), padronizar resultados com **SARIF**, controlar o **tempo de execução** e o **ruído**, projetar o fluxo de exceções, e implementar um exemplo completo de fluxo de trabalho (GitHub Actions) com permissões mínimas.

> **Segurança:** os exemplos são ilustrativos. **Fixe as ações de terceiros por resumo (SHA)**, confirme os requisitos de licença e as opções das ferramentas na documentação, e teste em um repositório de laboratório.

## 1. Etapas de verificação

| Etapa | O que verifica | Ferramentas (exemplos) | Quando |
|---|---|---|---|
| Segredos | Credenciais no código e no histórico | gitleaks, TruffleHog e recursos das plataformas | A cada *pull request* e no repositório inteiro, periodicamente |
| SAST | Falhas de segurança no código-fonte | CodeQL, Semgrep e SonarQube | A cada *pull request* (incremental) e na ramo principal |
| SCA | Vulnerabilidades e licenças de dependências | OSV-Scanner, Dependabot, Trivy e Dependency-Check | A cada *pull request* e diariamente (novos CVEs) |
| IaC | Configurações inseguras em Terraform, CloudFormation, Kubernetes e outros | Checkov, Trivy (configuração), KICS e Conftest | A cada *pull request* |
| Dockerfile e imagem | Boas práticas, vulnerabilidades e segredos em imagens | Hadolint, Trivy, Grype e Dockle (pasta 19) | Na construção; reavaliação contínua no registro |
| SBOM e proveniência | Inventário de componentes e origem da construção | Syft, Trivy, BuildKit e ações de SBOM | Na construção de artefatos |
| Licenças | Conformidade de licenças de dependências | Ferramentas de SCA | A cada alteração de dependências |
| DAST e testes de API | Comportamento da aplicação em execução (ambiente de homologação) | OWASP ZAP e Schemathesis (arquivo 6) | Após implantar em homologação |
| Testes de segurança automatizados | Casos de abuso e requisitos de segurança | Testes de unidade e de integração (arquivo 6) | A cada *pull request* |

## 2. Critérios de bloqueio (*gates*)

Critérios bem calibrados evitam tanto **riscos entrando em produção** quanto **bloqueios injustos** que levam à rejeição da ferramenta.

| Princípio | Descrição |
|---|---|
| Bloquear o novo, tratar o existente em paralelo | Bloqueie apenas achados **introduzidos pela alteração**; o passivo existente vira plano de correção com prazos |
| Gravidade e contexto | Bloqueie por severidades altas e críticas, **corrigíveis** (com versão corrigida disponível) |
| Segredos: bloqueio sempre | Qualquer segredo válido detectado bloqueia e aciona rotação |
| Critérios por criticidade | Rigor maior em sistemas críticos |
| Falsos positivos | Mecanismo de supressão com justificativa, revisão e expiração |
| Comunicação clara | Mensagem com o problema, o local, o risco e a correção sugerida |
| Evolução gradual | Introduza novas verificações em modo de aviso, depois de bloqueio |

| Verificação | Critério de bloqueio (exemplo) | Critério de aviso |
|---|---|---|
| Segredos | Qualquer segredo detectado | Padrões de baixa confiança |
| SAST | Achados novos de severidade alta ou crítica | Média |
| SCA | Vulnerabilidades críticas e altas **corrigíveis** em dependências diretas ou transitivas novas; vulnerabilidades do KEV | Média e baixa; sem correção disponível |
| IaC | Violações críticas (exposição pública, administrador amplo e criptografia ausente em dados sensíveis) | Demais |
| Imagem | Críticas e altas corrigíveis; execução como administrador; segredos | Média |
| SBOM e proveniência | Ausência em artefatos de produção | n/a |
| Licenças | Licenças proibidas pela política | Licenças que exigem revisão |

## 3. Resultados padronizados: SARIF

O **SARIF** (Static Analysis Results Interchange Format) é um formato aberto para resultados de análise estática. Padroniza a troca entre ferramentas e permite **centralizar os achados** em painéis (por exemplo, a varredura de código das plataformas de código), com rastreamento, supressões e histórico por repositório.

| Benefício | Descrição |
|---|---|
| Visão unificada | Achados de várias ferramentas em um só lugar |
| Anotação em *pull requests* | Comentários no local do código |
| Gestão do ciclo de vida | Abertura, correção, descarte e reabertura rastreados |
| Métricas | Contagens por severidade, por equipe e por tempo |

## 4. Exemplo de fluxo de trabalho de CI (GitHub Actions, ilustrativo)

```yaml
name: ci-seguranca
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  schedule:
    - cron: "0 5 * * *"   # reavaliação diária de dependências (novos CVEs)

# Permissões mínimas por padrão; cada job eleva apenas o que precisa
permissions:
  contents: read

concurrency:
  group: ci-seguranca-${{ github.ref }}
  cancel-in-progress: true

jobs:
  segredos:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Varredura de segredos (gitleaks)
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          # Para organizações, a ação pode exigir uma chave de licença: confirme na documentação

  sast:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v4
      - uses: github/codeql-action/init@v3
        with:
          languages: python
      - uses: github/codeql-action/analyze@v3

  dependencias:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Varredura de dependências (Trivy no sistema de arquivos)
        uses: aquasecurity/trivy-action@0.28.0
        with:
          scan-type: fs
          scan-ref: .
          severity: HIGH,CRITICAL
          ignore-unfixed: true
          exit-code: "1"

  iac:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Verificação de IaC (Checkov)
        uses: bridgecrewio/checkov-action@v12
        with:
          directory: infra/
          framework: terraform
          soft_fail: false

  imagem:
    runs-on: ubuntu-latest
    needs: [segredos, sast, dependencias, iac]
    steps:
      - uses: actions/checkout@v4
      - name: Construir a imagem
        run: docker build -t extratos:${{ github.sha }} .
      - name: Varrer a imagem
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: extratos:${{ github.sha }}
          severity: HIGH,CRITICAL
          ignore-unfixed: true
          exit-code: "1"
      - name: Gerar SBOM (CycloneDX)
        uses: anchore/sbom-action@v0
        with:
          image: extratos:${{ github.sha }}
          format: cyclonedx-json
          output-file: sbom.cdx.json
```

Pontos de atenção do exemplo: (1) as versões por etiqueta (`@v4`, `@v3`) devem ser **substituídas por resumos (SHA)** em produção (arquivo 4); (2) o job `imagem` depende dos demais (`needs`), mas em pipelines reais as verificações independentes devem rodar **em paralelo** para reduzir o tempo; (3) a assinatura da imagem e a publicação no registro estão no fluxo de liberação (pasta 19, arquivo 3; arquivo 5).

## 5. Velocidade, ruído e experiência do desenvolvedor

| Prática | Descrição |
|---|---|
| Paralelismo e cache | Verificações independentes em paralelo; cache de dependências e de bases de vulnerabilidades |
| Análise incremental | Verificar apenas o que mudou no *pull request*; varreduras completas em horários programados |
| Tempo-alvo | Por exemplo, abaixo de 10 a 15 minutos para o pipeline de *pull request* |
| Baixo ruído | Ajustar regras, reduzir falsos positivos e agrupar achados |
| Mensagens acionáveis | Local, explicação e correção sugerida |
| Correção automática onde seguro | *Pull requests* automáticos de atualização de dependências |
| Painel por equipe | Achados abertos, idade e tendência |
| Modo de aviso para novas regras | Medir o impacto antes de bloquear |
| Medir a experiência | Pesquisas com desenvolvedores e métricas de tempo e de falhas por falso positivo |

## 6. Fluxo de exceções

| Etapa | Descrição |
|---|---|
| Solicitação | O dono do repositório solicita a exceção com justificativa e risco |
| Avaliação | Campeão ou segurança avalia, considerando o contexto e os controles compensatórios |
| Aprovação | Alçada proporcional à gravidade e à criticidade |
| Registro | Exceção vinculada ao achado, com prazo de expiração |
| Expiração e revisão | A supressão deixa de valer no prazo; nova justificativa para renovar |
| Indicadores | Exceções ativas, vencidas e por equipe (pasta 17, arquivo 3) |

```mermaid
flowchart TD
    A["Pull request"] --> B["Verificações em paralelo: segredos, SAST, SCA, IaC e Dockerfile"]
    B --> C["Construção da imagem, varredura e SBOM"]
    C --> D{"Achados novos que atingem os critérios de bloqueio?"}
    D -- "Sim" --> E["Bloquear com mensagem acionável"]
    E --> F{"Correção possível?"}
    F -- "Sim" --> G["Corrigir e reenviar"]
    F -- "Não" --> H["Solicitar exceção com justificativa, prazo e controles compensatórios"]
    D -- "Não" --> I["Aprovar para revisão por pares e merge"]
    H --> I
    I --> J["Resultados centralizados (SARIF) e indicadores"]
```

## 7. Análise de cobertura do pipeline com DuckDB

`pipelines.csv` (fictício):

```
repositorio,equipe,criticidade,segredos,sast,sca,iac,imagem,sbom,assinatura
extratos-api,Pagamentos,critica,sim,sim,sim,sim,sim,sim,sim
relatorios,Dados,alta,sim,nao,sim,nao,sim,nao,nao
portal-web,Portal,alta,sim,sim,sim,sim,sim,sim,nao
legado-conciliacao,Operacoes,media,nao,nao,sim,nao,nao,nao,nao
```

```sql
-- Repositórios críticos e altos com etapas obrigatórias ausentes
SELECT repositorio, equipe, criticidade,
       concat_ws(', ',
         CASE WHEN segredos = 'nao' THEN 'segredos' END,
         CASE WHEN sast = 'nao' THEN 'SAST' END,
         CASE WHEN sca = 'nao' THEN 'SCA' END,
         CASE WHEN iac = 'nao' THEN 'IaC' END,
         CASE WHEN imagem = 'nao' THEN 'imagem' END,
         CASE WHEN sbom = 'nao' THEN 'SBOM' END,
         CASE WHEN assinatura = 'nao' THEN 'assinatura' END) AS etapas_ausentes
FROM read_csv_auto('pipelines.csv')
WHERE criticidade IN ('critica', 'alta')
  AND (segredos = 'nao' OR sast = 'nao' OR sca = 'nao' OR iac = 'nao' OR imagem = 'nao' OR sbom = 'nao' OR assinatura = 'nao')
ORDER BY criticidade, repositorio;
```

## 8. Exemplo prático: padronização do pipeline de 120 repositórios

| Etapa | Ação | Resultado |
|---|---|---|
| Modelo único | Fluxo de trabalho reutilizável com segredos, SAST, SCA, IaC, imagem e SBOM; equipes herdam o modelo | 78 repositórios migrados em 4 meses |
| Critérios | Bloqueio de segredos e de críticas corrigíveis novas; aviso para os demais por 30 dias antes de bloquear | Sem interrupções de entrega |
| Ruído | Regras de SAST ajustadas; deduplicação por causa; supressões com expiração | Falsos positivos de 38% para 11% |
| Velocidade | Paralelismo, cache e análise incremental | Tempo mediano de pipeline de 21 para 9 minutos |
| Centralização | Resultados em SARIF no painel de varredura de código | Visão por equipe e por severidade |
| Resultado | Cobertura de verificações obrigatórias em 94% dos repositórios críticos e altos; achados críticos corrigidos no *pull request* em 71% dos casos | |

## 9. Casos de uso corporativos

- Modelo de pipeline obrigatório para sistemas críticos, com critérios de bloqueio documentados.
- Painel central de achados por equipe, com idade e tendência.
- Processo de exceções com expiração integrado ao registro de riscos.

## 10. Normas e frameworks relevantes

- NIST SP 800-218 (PW.7 revisão e análise de código; PW.8 testes; RV.1 identificar vulnerabilidades); NIST SP 800-53 Rev. 5 (SA-11, SA-15 e RA-5)
- ISO/IEC 27002:2022 (8.25 a 8.29 e 8.8); OWASP DSOMM (dimensão de testes e verificação); PCI DSS v4.0.1 (6.2 e 6.3)
- SARIF (OASIS); documentação de CodeQL, Semgrep, Trivy, Checkov e Gitleaks

## 11. Checklist operacional: pipeline de CI

- [ ] Etapas obrigatórias definidas por criticidade: segredos, SAST, SCA, IaC, Dockerfile e imagem, SBOM
- [ ] Critérios de bloqueio documentados: bloquear o novo e corrigível, tratar o passivo em plano separado; segredos sempre bloqueiam
- [ ] Novas verificações introduzidas em modo de aviso antes do bloqueio
- [ ] Resultados centralizados em formato padrão (SARIF) e métricas por equipe
- [ ] Pipeline rápido, paralelo e incremental; ruído medido e reduzido
- [ ] Reavaliação diária de dependências diante de novos CVEs
- [ ] Fluxo de exceções com justificativa, alçada, prazo e expiração
- [ ] Modelo de pipeline reutilizável adotado, com verificação periódica da cobertura
- [ ] Revisão trimestral dos critérios e das ferramentas

## 12. Referências

- OASIS. Static Analysis Results Interchange Format (SARIF) Version 2.1.0.
- GitHub. Code scanning e Actions (documentação).
- Documentação de gitleaks, Semgrep, CodeQL, Trivy, Checkov e Syft.
- Pastas 15, 17 e 19 deste repositório.
