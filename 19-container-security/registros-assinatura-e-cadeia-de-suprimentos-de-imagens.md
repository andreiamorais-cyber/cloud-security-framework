# Registros, Assinatura e Cadeia de Suprimentos de Imagens

> **Objetivo pedagógico:** proteger a distribuição de imagens: configurar **registros privados** com autenticação, autorização, rede privada, imutabilidade de etiquetas, retenção e varredura; **assinar imagens** (Sigstore e cosign, Notation) e verificar as assinaturas na implantação; anexar **atestações** (SBOM e proveniência); entender os níveis do SLSA; reduzir o risco de imagens públicas com espelhamento e catálogo aprovado; e verificar a configuração dos registros com comandos de leitura.

> **Segurança:** os comandos são de leitura, ou de assinatura e verificação com identificadores fictícios. Confirme a sintaxe e as versões na documentação.

## 1. Riscos da distribuição de imagens

| Risco | Descrição |
|---|---|
| Troca silenciosa de conteúdo | Uma etiqueta mutável passa a apontar para outra imagem (por engano ou por adulteração) |
| Imagem publicada por quem não deveria | Credenciais comprometidas ou permissões amplas permitem publicar |
| Imagens públicas maliciosas ou desatualizadas | Origem desconhecida, mineradores ou componentes vulneráveis |
| Registro exposto | Acesso anônimo ou público a imagens internas, que podem conter segredos |
| Conexões inseguras | Transferência sem criptografia ou sem verificação de certificado |
| Imagens obsoletas | Versões antigas com vulnerabilidades que continuam disponíveis |
| Falta de proveniência | Não é possível provar de que código e de que pipeline a imagem veio |

## 2. Registros privados seguros

| Controle | Prática |
|---|---|
| Autenticação | Identidades federadas e temporárias; sem contas de administrador compartilhadas nem usuários e senhas fixos |
| Autorização | Privilégios mínimos: quem **publica** (somente o pipeline) é diferente de quem **puxa** (cargas e ambientes) |
| Rede | Acesso privado (pontos de extremidade privados) e desabilitação do acesso público, quando possível |
| Criptografia | TLS obrigatório; chaves gerenciadas pelo cliente para dados em repouso, quando exigido |
| Imutabilidade de etiquetas | Impedir a sobrescrita de etiquetas já publicadas; referenciar por resumo |
| Varredura | Varredura ao publicar e **reavaliação contínua** (pasta 15, arquivo 6) |
| Retenção e limpeza | Políticas de ciclo de vida para remover imagens antigas e não usadas |
| Separação de ambientes | Repositórios ou registros distintos para desenvolvimento, homologação e produção, com **promoção** controlada |
| Replicação | Réplicas regionais com os mesmos controles |
| Registros de auditoria | Quem publicou, quem puxou e quem alterou permissões, enviados ao SIEM (pasta 13) |
| Espelho de imagens públicas | Cache interno (*pull-through*) ou espelhamento, com varredura e aprovação |

```bash
# AWS: repositórios do ECR: imutabilidade de etiquetas, varredura ao publicar e criptografia (somente leitura)
aws ecr describe-repositories \
  --query "repositories[].[repositoryName,imageTagMutability,imageScanningConfiguration.scanOnPush,encryptionConfiguration.encryptionType]" --output table

# Azure: configuração de um registro (usuário administrador e acesso à rede pública) — somente leitura
az acr show --name registroexemplo --query "{adminHabilitado:adminUserEnabled, redePublica:publicNetworkAccess, sku:sku.name}" --output table

# Google Cloud: repositórios do Artifact Registry e suas configurações (somente leitura)
gcloud artifacts repositories list --project=ID-DO-PROJETO --format="table(name,format,mode,location)"
```

O usuário administrador de registros (senha compartilhada) deve permanecer **desabilitado**; use identidades federadas. As propriedades disponíveis variam por serviço e por versão da CLI: confirme na documentação.

## 3. Assinatura de imagens

**Assinar** uma imagem prova a **origem** (quem a publicou) e a **integridade** (o conteúdo não foi alterado desde a assinatura). A verificação deve ocorrer **na implantação**, e não apenas na publicação.

| Solução | Descrição |
|---|---|
| Sigstore e cosign | Projeto aberto de assinatura e verificação; permite a assinatura **sem chaves de longa duração (*keyless*)**, com identidades OIDC (por exemplo, a do pipeline), certificados de curta duração e um registro público de transparência |
| Notation (Notary Project) | Padrão de assinatura de artefatos OCI, com integração aos principais registros e provedores |
| Assinaturas com chaves gerenciadas | Chaves em KMS ou HSM (pasta 10), para organizações que exigem controle próprio das chaves |
| Recursos nativos dos provedores | Políticas de autorização e de verificação de imagens (por exemplo, autorização binária no Google Cloud e políticas de verificação em serviços de contêineres) |

```mermaid
flowchart LR
    A["Pipeline confiável constrói a imagem a partir do código revisado"] --> B["Publica no registro e obtém o resumo (digest)"]
    B --> C["Assina o resumo (identidade OIDC do pipeline) e anexa SBOM e proveniência"]
    C --> D["Registro armazena a imagem, a assinatura e as atestações"]
    D --> E["Na implantação, a política de admissão verifica assinatura, identidade e atestações"]
    E --> F{"Verificação válida?"}
    F -- "Sim" --> G["Implantar"]
    F -- "Não" --> H["Negar e alertar"]
```

### Exemplo de assinatura e verificação com cosign (sem chaves, ilustrativo)

```bash
# Assinatura do resumo da imagem pelo pipeline (a identidade vem do provedor OIDC do pipeline; sem chaves de longa duração)
cosign sign --yes registro.exemplo.org/extratos/servico@sha256:RESUMO_DA_IMAGEM

# Verificação: exige a identidade do pipeline esperado e o emissor OIDC
cosign verify registro.exemplo.org/extratos/servico@sha256:RESUMO_DA_IMAGEM \
  --certificate-identity-regexp "^https://github.com/organizacao-exemplo/extratos/.github/workflows/.*@refs/heads/main$" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com"

# Atestação de SBOM e verificação
cosign attest --yes --predicate sbom.cdx.json --type cyclonedx registro.exemplo.org/extratos/servico@sha256:RESUMO_DA_IMAGEM
cosign verify-attestation --type cyclonedx registro.exemplo.org/extratos/servico@sha256:RESUMO_DA_IMAGEM \
  --certificate-identity-regexp "^https://github.com/organizacao-exemplo/extratos/.github/workflows/.*@refs/heads/main$" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com"
```

Assine sempre o **resumo** (e não a etiqueta). A verificação **deve especificar a identidade e o emissor esperados**: verificar apenas "existe uma assinatura" não prova a origem. Opções e comportamento variam entre versões do cosign: confirme na documentação.

### Exemplo de verificação na admissão (Kyverno, em modo de auditoria)

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verificar-assinatura-de-imagens
spec:
  validationFailureAction: Audit
  webhookTimeoutSeconds: 30
  rules:
    - name: verificar-assinatura-keyless
      match:
        any:
          - resources:
              kinds:
                - Pod
      verifyImages:
        - imageReferences:
            - "registro.exemplo.org/extratos/*"
          attestors:
            - entries:
                - keyless:
                    issuer: "https://token.actions.githubusercontent.com"
                    subject: "https://github.com/organizacao-exemplo/extratos/.github/workflows/*"
                    rekor:
                      url: https://rekor.sigstore.dev
```

Inicie em **`Audit`**, meça o impacto e só então altere para `Enforce` (pasta 15, arquivo 6; pasta 20). O endereço e o assunto são **fictícios**.

## 4. Atestações, SBOM e proveniência

| Elemento | Descrição | Uso |
|---|---|---|
| SBOM | Lista de componentes da imagem (SPDX ou CycloneDX) | Responder "quais imagens usam o componente X?" (pasta 15, arquivo 2) |
| Proveniência de construção | Registro de **como, onde e a partir de que código** a imagem foi construída (por exemplo, no formato do in-toto e do SLSA) | Provar a origem e detectar construções fora do pipeline |
| Atestação de varredura | Resultado assinado de uma varredura de vulnerabilidades | Políticas que exigem varredura recente |
| VEX | Declaração de explorabilidade (pasta 15, arquivo 4) | Reduzir ruído |
| Atestação de aprovação | Aprovações de revisão e de testes | Promoção entre ambientes |

### SLSA: níveis de garantia da construção (versão 1.0)

| Nível | Garantia (resumo) |
|---|---|
| Construção nível 1 | A proveniência existe, mas pode ser falsificável |
| Construção nível 2 | Construção em uma plataforma hospedada, com proveniência **assinada** pela plataforma |
| Construção nível 3 | Plataforma de construção reforçada: isolamento entre construções e proveniência que não pode ser falsificada por quem executa o fluxo |

Adote o SLSA de forma **gradual**: comece pela proveniência assinada em plataforma hospedada e avance conforme a criticidade.

## 5. Redução do risco de imagens públicas

| Prática | Descrição |
|---|---|
| Catálogo de bases aprovadas | Apenas imagens oficiais ou de editores verificados, espelhadas no registro interno |
| Espelhamento com varredura | Puxar, varrer e aprovar antes de disponibilizar internamente |
| Fixação por resumo | Impede troca silenciosa por quem controla a imagem de origem |
| Política de admissão | Negar imagens de registros não aprovados (pasta 20) |
| Limites de taxa e disponibilidade | O espelho interno evita dependência de limites e de indisponibilidades de registros públicos |
| Revisão de novas bases | Avaliação de manutenção, reputação e necessidade antes de adotar |
| Monitoramento de avisos | Alertas sobre imagens comprometidas ou descontinuadas |

## 6. Exemplo prático: assinatura e verificação ponta a ponta

| Etapa | Ação | Resultado |
|---|---|---|
| Situação inicial | Imagens por etiqueta mutável, sem assinatura; pipeline com chaves de registro de longa duração |
| Registro | Etiquetas imutáveis; identidade federada para o pipeline; acesso público desabilitado; varredura ao publicar |
| Assinatura | O pipeline assina o resumo (sem chaves) e anexa SBOM e proveniência | 100% das imagens de produção assinadas em 8 semanas |
| Verificação | Política de admissão em auditoria por 4 semanas e depois imposta; apenas imagens assinadas pelo pipeline de produção são admitidas | 17 violações em auditoria (imagens públicas e construções manuais), todas corrigidas |
| Resultado | Não é mais possível implantar uma imagem construída fora do pipeline; um teste de intrusão posterior não conseguiu implantar uma imagem substituta | |

## 7. Casos de uso corporativos

- Registros privados padronizados, com identidade federada, imutabilidade e varredura contínua.
- Política de assinatura e verificação obrigatória para produção, com proveniência e SBOM.
- Programa de espelhamento e de aprovação de imagens públicas.

## 8. Normas e frameworks relevantes

- NIST SP 800-190 (riscos de registros e de imagens); NIST SP 800-218 (SSDF) e NIST SP 800-161 Rev. 1 (cadeia de suprimentos); NIST SP 800-53 Rev. 5 (SI-7 e SR)
- SLSA v1.0; Sigstore (cosign, Fulcio e Rekor); Notation (Notary Project); in-toto; OCI Distribution e Image Specs
- ISO/IEC 27002:2022 (5.21, 8.19 e 8.24); CIS Docker Benchmark (confiança em imagens); OpenSSF

## 9. Checklist operacional: registros e cadeia de suprimentos

- [ ] Registros privados com identidade federada, privilégios mínimos, acesso privado e TLS; usuário administrador desabilitado
- [ ] Etiquetas imutáveis e referência por resumo nas implantações
- [ ] Varredura ao publicar e reavaliação contínua; política de retenção e de limpeza
- [ ] Separação de ambientes e promoção controlada
- [ ] Assinatura de imagens por pipeline confiável; verificação de identidade e emissor na admissão
- [ ] SBOM, proveniência e atestações anexadas e armazenadas junto à imagem
- [ ] Catálogo de bases aprovadas e espelhamento com varredura de imagens públicas
- [ ] Registros de auditoria de publicações e de acessos enviados ao SIEM
- [ ] Meta de nível SLSA definida e acompanhada
- [ ] Revisão trimestral de permissões e de políticas

## 10. Referências

- Sigstore (sigstore.dev): cosign, Fulcio e Rekor (documentação).
- Notary Project: Notation (notaryproject.dev).
- SLSA (slsa.dev): Specification v1.0; in-toto (in-toto.io).
- Documentação de Amazon ECR, Azure Container Registry e Google Artifact Registry (versões vigentes).
- Pastas 10, 15, 20 e 21 deste repositório.
