# Construção Segura de Imagens e Dockerfiles

> **Objetivo pedagógico:** construir imagens seguras desde a origem: escolher imagens-base mínimas e confiáveis, escrever Dockerfiles com privilégio mínimo (construção em múltiplos estágios, usuário sem privilégios e fixação por resumo), tratar **segredos de construção** sem gravá-los nas camadas, evitar padrões inseguros, verificar com ferramentas (Hadolint, Dockle e Trivy), gerar SBOM e atestações no pipeline e manter um ciclo regular de reconstrução.

> **Segurança:** os exemplos usam identificadores fictícios. Confirme a sintaxe e as versões na documentação e teste em ambiente de laboratório.

## 1. Escolha da imagem-base

| Critério | Orientação |
|---|---|
| Procedência | Imagens oficiais verificadas, de fornecedores confiáveis ou de um catálogo interno aprovado; **espelhe** as imagens públicas em um registro interno |
| Tamanho e superfície | Preferir imagens mínimas (por exemplo, *distroless*, imagens sem shell ou distribuições enxutas), com menos pacotes e menos vulnerabilidades |
| Manutenção | Base com correções frequentes e política clara de suporte |
| Reprodutibilidade | Fixar a imagem pelo **resumo (digest)**, e não por etiquetas mutáveis |
| Compatibilidade | Algumas bases mínimas usam bibliotecas diferentes (por exemplo, musl em vez de glibc): teste a aplicação |
| Atualização | Reconstruir regularmente para incorporar correções da base |

Evite `latest` e etiquetas genéricas: o conteúdo muda sem aviso, comprometendo a rastreabilidade e a segurança.

## 2. Padrões seguros de Dockerfile

| Prática | Motivo |
|---|---|
| Construção em múltiplos estágios | Ferramentas de compilação e arquivos intermediários não chegam à imagem final |
| Usuário sem privilégios (`USER`) | Reduz o impacto de uma exploração |
| Fixação da base por resumo e das dependências por versão | Reprodutibilidade e controle de mudanças |
| Instalar apenas o necessário e limpar caches | Menos componentes e menos vulnerabilidades |
| `COPY` em vez de `ADD` (quando não precisa de extração ou de URL) | Evita comportamentos implícitos |
| `.dockerignore` | Impede que arquivos sensíveis e desnecessários (segredos, `.git` e artefatos) entrem no contexto de construção |
| Sem shell interativo e sem ferramentas de rede na imagem final | Dificulta a ação do atacante |
| Sem `curl | sh` e sem downloads sem verificação | Evita a execução de código não verificado |
| Verificação de integridade de downloads | Somas de verificação e assinaturas |
| `HEALTHCHECK` e porta mínima exposta | Operação e superfície |
| Metadados (rótulos) | Origem, versão, responsável e data para rastreabilidade |
| Nunca gravar segredos em `ENV`, `ARG` ou em arquivos copiados | As camadas preservam o histórico, inclusive de segredos apagados depois |

### Exemplo: Dockerfile endurecido para uma aplicação Python (ilustrativo)

```dockerfile
# syntax=docker/dockerfile:1

# Estágio de construção: instala dependências em um ambiente virtual
FROM docker.io/library/python:3.12-slim AS construcao
ENV PIP_NO_CACHE_DIR=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /app
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
# Dependências fixadas (idealmente com verificação de integridade por hashes)
RUN pip install --require-hashes -r requirements.txt

# Estágio final: somente o ambiente virtual e o código; usuário sem privilégios
# Para reprodutibilidade, fixe a imagem pelo resumo: FROM docker.io/library/python:3.12-slim@sha256:<RESUMO>
FROM docker.io/library/python:3.12-slim
LABEL org.opencontainers.image.source="https://github.com/organizacao-exemplo/extratos" \
      org.opencontainers.image.title="servico-extratos"
RUN groupadd --system --gid 10001 app && useradd --system --uid 10001 --gid app --no-create-home app
COPY --from=construcao /opt/venv /opt/venv
WORKDIR /app
COPY --chown=app:app src/ ./src/
ENV PATH="/opt/venv/bin:$PATH" PYTHONUNBUFFERED=1
USER 10001:10001
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/saude')"]
ENTRYPOINT ["python", "-m", "src.principal"]
```

Os nomes, as versões e o *healthcheck* são **ilustrativos**. Para imagens sem shell e sem interpretador, use verificações de saúde do orquestrador, e não do contêiner.

### `.dockerignore` (ilustrativo)

```
.git
.gitignore
.env
*.pem
*.key
**/__pycache__
tests/
docs/
Dockerfile
docker-compose*.yml
```

## 3. Segredos de construção

Alguns passos da construção precisam de credenciais (por exemplo, para acessar um repositório privado de pacotes). **Nunca** use `ARG`, `ENV` ou `COPY` para isso: o valor fica nas **camadas** e no histórico da imagem, recuperável por quem a obtiver (`docker history` e extração das camadas).

| Abordagem | Descrição |
|---|---|
| Segredos do BuildKit (`--mount=type=secret`) | O segredo fica disponível **apenas durante o passo**, em um sistema de arquivos temporário, e **não é gravado** na camada |
| Montagem de agente SSH (`--mount=type=ssh`) | Para acesso a repositórios por SSH sem copiar chaves |
| Construção em estágios | Segredos usados apenas no estágio de construção, que é descartado (ainda assim, prefira os segredos do BuildKit) |
| Credenciais de curta duração | Tokens emitidos para o pipeline, com escopo mínimo e validade curta |

```dockerfile
# syntax=docker/dockerfile:1
FROM docker.io/library/node:22-slim AS construcao
WORKDIR /app
COPY package*.json ./
# O arquivo de credenciais do gerenciador de pacotes é montado apenas durante este passo e não fica na camada
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci --omit=dev
COPY . .
```

```bash
# Construção com o segredo fornecido por arquivo (não é gravado na imagem)
docker build --secret id=npmrc,src="$HOME/.npmrc" -t registro.exemplo.org/extratos/portal:1.0.0 .
```

Se um segredo **já foi** gravado em uma imagem publicada, trate-o como **comprometido**: rotacione imediatamente e remova as imagens afetadas dos registros (arquivo 8, caso 1).

## 4. Verificação da imagem e do Dockerfile

| Ferramenta | Função |
|---|---|
| Hadolint | Linter de Dockerfile: boas práticas e problemas de segurança |
| Dockle | Verifica a imagem contra boas práticas e itens do CIS (por exemplo, usuário não definido e segredos em arquivos) |
| Trivy | Vulnerabilidades, configuração (`trivy config`) e segredos em imagens e arquivos |
| Grype e Syft | Vulnerabilidades e SBOM (pasta 15, arquivo 2) |
| Dive | Inspeção das camadas e do desperdício de espaço |
| Docker Scout e verificações dos registros | Análise de vulnerabilidades e recomendações de bases |
| Política como código (Conftest) | Regras próprias sobre o Dockerfile (arquivo 6) |

```bash
# Verificações locais (somente leitura sobre o código e a imagem)
hadolint Dockerfile
trivy config --severity HIGH,CRITICAL .
trivy image --scanners vuln,secret --severity HIGH,CRITICAL registro.exemplo.org/extratos/portal:1.0.0
dockle registro.exemplo.org/extratos/portal:1.0.0
```

### Exemplo de fluxo de trabalho: construir, gerar SBOM e proveniência e varrer (GitHub Actions)

```yaml
# Exemplo ilustrativo: fixe as ações de terceiros por resumo (SHA) e confirme as opções na documentação vigente
name: construir-imagem
on:
  push:
    branches: [main]
permissions:
  contents: read
  packages: write
jobs:
  imagem:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hadolint/hadolint-action@v3.1.0
        with:
          dockerfile: Dockerfile
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Construir e publicar com SBOM e proveniência
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ghcr.io/organizacao-exemplo/extratos:${{ github.sha }}
          sbom: true
          provenance: true
      - name: Varrer a imagem publicada
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: ghcr.io/organizacao-exemplo/extratos:${{ github.sha }}
          severity: HIGH,CRITICAL
          ignore-unfixed: true
          exit-code: "1"
```

O exemplo publica antes de varrer (para varrer a imagem do registro e anexar atestações). Em ambientes críticos, prefira **varrer antes de promover** a imagem ao repositório de produção (por exemplo, publicando em um repositório de quarentena e promovendo após a aprovação). A assinatura está no arquivo 3.

## 5. Padrões inseguros comuns

| Padrão | Risco | Correção |
|---|---|---|
| `FROM imagem:latest` | Conteúdo imprevisível e sem rastreabilidade | Versão fixa e resumo |
| Executar como administrador (sem `USER`) | Impacto ampliado | `USER` com UID numérico sem privilégios |
| Segredos em `ENV`, `ARG` ou arquivos copiados | Vazamento nas camadas | Segredos do BuildKit e cofre em execução |
| Pacotes de depuração e compiladores na imagem final | Superfície ampliada | Múltiplos estágios e imagem mínima |
| `ADD` com URLs remotas | Código não verificado | `COPY` e verificação de integridade |
| `curl | bash` de instaladores | Execução de código arbitrário | Pacotes verificados e versões fixas |
| Instalação sem fixar versões | Mudança silenciosa de dependências | Arquivos de bloqueio e hashes |
| Imagem com SSH ou serviços extras | Vias de acesso desnecessárias | Um processo por contêiner e sem SSH |
| Contexto de construção sem `.dockerignore` | Arquivos sensíveis na imagem | `.dockerignore` rigoroso |
| Imagens antigas nunca reconstruídas | Vulnerabilidades acumuladas | Reconstrução periódica automática |

## 6. Ciclo regular de reconstrução

| Prática | Descrição |
|---|---|
| Reconstrução periódica | Reconstruir ao menos a cada 30 dias, mesmo sem mudanças de código, para incorporar correções da base |
| Atualização automática de bases e de dependências | Por *pull requests* automáticos com testes (por exemplo, Dependabot e Renovate) |
| Rastreabilidade | Cada imagem com SBOM, origem do código, versão da base e resultados de varredura |
| Retirada de versões antigas | Política de retenção e remoção de imagens não usadas |
| Notificação | Equipes avisadas de novas vulnerabilidades nas imagens em produção (pasta 15) |

## 7. Exemplo prático: padronização das imagens de uma plataforma

| Etapa | Ação | Resultado |
|---|---|---|
| Situação inicial | 340 imagens; 63% executando como administrador; 41% de bases públicas sem verificação; 9 imagens com segredos em camadas | |
| Padrão | Duas imagens-base mínimas aprovadas, mantidas pela plataforma; modelo de Dockerfile em múltiplos estágios, com usuário sem privilégios | |
| Segredos | Segredos do BuildKit e varredura de segredos no pipeline; rotação das 9 credenciais expostas | 0 segredos em camadas novas |
| Verificação | Hadolint, Trivy e Dockle no pipeline; bloqueio de imagens como administrador e de bases fora do catálogo | |
| Reconstrução | Reconstrução automática mensal e a cada correção da base | Idade mediana de imagens de 97 para 14 dias |
| Resultado | Vulnerabilidades altas e críticas por imagem reduzidas em 83%; 0% executando como administrador | |

## 8. Casos de uso corporativos

- Modelos de Dockerfile aprovados por linguagem e por tipo de aplicação.
- Catálogo de imagens-base mantidas pela plataforma, com reconstrução automática.
- Verificação de Dockerfile e de imagem como etapa obrigatória do pipeline.

## 9. Normas e frameworks relevantes

- NIST SP 800-190 (riscos de imagens); CIS Docker Benchmark (seção de imagens e de arquivos de construção); NIST SP 800-218 (SSDF: PS e PW)
- ISO/IEC 27002:2022 (8.25, 8.28 e 8.30); OWASP Docker Security Cheat Sheet; documentação oficial do Docker (boas práticas de Dockerfile e BuildKit)

## 10. Checklist operacional: construção de imagens

- [ ] Imagens-base aprovadas, mínimas, espelhadas e fixadas por resumo; sem `latest`
- [ ] Modelos de Dockerfile com múltiplos estágios, usuário sem privilégios e `.dockerignore`
- [ ] Segredos de construção por BuildKit ou credenciais de curta duração; nunca em `ARG`, `ENV` ou arquivos copiados
- [ ] Hadolint, Dockle e Trivy (vulnerabilidades, configuração e segredos) no pipeline, com critérios de bloqueio e exceções
- [ ] SBOM e proveniência geradas e armazenadas junto à imagem
- [ ] Reconstrução periódica e retirada de imagens antigas
- [ ] Resposta definida para segredos encontrados em imagens (rotação imediata e remoção)
- [ ] Revisão semestral dos modelos e das bases

## 11. Referências

- Docker. Best practices for writing Dockerfiles e BuildKit secrets (documentação).
- OWASP. Docker Security Cheat Sheet.
- Hadolint, Dockle, Trivy e Dive (documentação).
- Souppaya, M. et al. NIST SP 800-190. 2017.
- Pastas 10, 15 e 21 deste repositório.
