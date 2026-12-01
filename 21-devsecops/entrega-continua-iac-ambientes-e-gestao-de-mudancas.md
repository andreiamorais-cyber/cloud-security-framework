# Entrega Contínua, IaC, Ambientes e Gestão de Mudanças

> **Objetivo pedagógico:** liberar e implantar com segurança: tratar a **infraestrutura como código (IaC)** como código de produção (revisão, verificação e módulos seguros), proteger o **estado** do IaC, **promover artefatos** entre ambientes ("construir uma vez, implantar muitas"), separar **ambientes e identidades**, aplicar **aprovações e segregação de funções** automatizadas, usar **entrega progressiva** (canário e *blue/green*) e *feature flags* com segurança, planejar **reversão**, gerar **evidências de mudança** e tratar dados de teste.

> **Segurança:** os exemplos são ilustrativos e usam identificadores fictícios. Aplique alterações de infraestrutura por pipeline, com revisão, e teste em contas de laboratório.

## 1. IaC seguro

| Prática | Descrição |
|---|---|
| Tudo como código, em repositório | Infraestrutura, políticas e configurações versionadas e revisadas |
| Módulos seguros por padrão | Armazenamento, rede, bancos, papéis e clusters com a linha de base embutida (pasta 17, arquivo 5) |
| Registro de módulos aprovados | Fonte controlada, com versões fixas e revisão de mudanças |
| Verificação no pipeline | Análise estática (Checkov, Trivy e KICS) e **políticas como código** (OPA e Conftest) sobre o código e o plano (pasta 17, arquivo 3) |
| Revisão do plano | O resultado de `plan` é revisado antes de `apply`, inclusive por mini modelagem de ameaças (pasta 14, arquivo 6) |
| Alterações apenas pelo pipeline | Identidades humanas sem permissão de escrita em produção; política que nega alterações fora do pipeline |
| Detecção de deriva | Comparação periódica entre o código e o real (pasta 17, arquivo 5) |
| Separação de pilhas | Pilhas por ambiente e por domínio, com raio de impacto limitado |
| Sem segredos no código | Segredos em cofres, referenciados por identidade (pasta 18, arquivo 6) |

```bash
# Verificação de IaC no pipeline (somente leitura sobre os arquivos)
checkov -d infra/ --framework terraform --compact
terraform fmt -check -recursive
terraform validate

# Plano em JSON avaliado por políticas (não aplica mudanças)
terraform plan -out=plano.tfplan -input=false
terraform show -json plano.tfplan > plano.json
conftest test plano.json --policy politicas/
```

### Exemplo de módulo seguro por padrão: armazenamento (Terraform, ilustrativo)

```hcl
resource "aws_s3_bucket" "dados" {
  bucket = var.nome
}

resource "aws_s3_bucket_public_access_block" "dados" {
  bucket                  = aws_s3_bucket.dados.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_server_side_encryption_configuration" "dados" {
  bucket = aws_s3_bucket.dados.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = var.chave_kms
    }
  }
}

resource "aws_s3_bucket_versioning" "dados" {
  bucket = aws_s3_bucket.dados.id
  versioning_configuration {
    status = "Enabled"
  }
}
```

O módulo entrega **segurança por padrão**: as equipes consomem o módulo e não precisam recordar cada configuração. O exemplo é parcial (registros de acesso, política de ciclo de vida e outras proteções complementam o módulo real).

## 2. Proteção do estado do IaC

O **estado** do IaC (por exemplo, o arquivo de estado do Terraform) descreve a infraestrutura real e **pode conter dados sensíveis** (identificadores, parâmetros e, às vezes, valores de segredos).

| Controle | Descrição |
|---|---|
| Armazenamento remoto | Estado em armazenamento protegido, e não em máquinas locais ou em repositórios |
| Criptografia | Em repouso, com chaves gerenciadas (pasta 10) |
| Controle de acesso | Leitura e escrita restritas à identidade do pipeline e a poucos administradores |
| Bloqueio de estado | Evita execuções concorrentes e corrupção |
| Versionamento e backups | Recuperação de estados anteriores |
| Separação por ambiente | Estados distintos por ambiente e por domínio |
| Registros de acesso | Monitoramento de leituras e escritas do estado |

```hcl
# Exemplo ilustrativo de backend remoto com criptografia e bloqueio (Terraform)
terraform {
  backend "s3" {
    bucket       = "estado-terraform-exemplo"
    key          = "extratos/producao/terraform.tfstate"
    region       = "sa-east-1"
    encrypt      = true
    kms_key_id   = "alias/estado-terraform"
    use_lockfile = true   # bloqueio nativo em versões recentes; em versões anteriores, use uma tabela de bloqueio
  }
}
```

As opções variam por versão da ferramenta e do provedor: confirme na documentação.

## 3. Promoção entre ambientes: construir uma vez, implantar muitas

| Princípio | Descrição |
|---|---|
| Artefato imutável | O mesmo artefato (imagem identificada por resumo) é promovido de desenvolvimento a homologação e a produção |
| Configuração separada do artefato | Variações por ambiente em configuração e em cofres, e não em reconstruções |
| Verificações na promoção | Assinatura, varredura, SBOM, proveniência e testes aprovados antes de cada etapa |
| Ambientes isolados | Contas, redes, identidades e dados separados por ambiente (pasta 05) |
| Menor privilégio por ambiente | Identidades de implantação distintas e restritas |
| Produção protegida | Aprovações, restrição ao ramo principal e janelas de mudança |
| Dados de teste | Dados sintéticos ou **mascarados**; sem dados reais em desenvolvimento e em homologação (pasta 09, arquivo 4) |
| Ambientes efêmeros | Ambientes por *pull request*, descartados ao final, com custos e limpeza controlados |

```mermaid
flowchart LR
    A["Construção única: imagem identificada por resumo, com SBOM, proveniência e assinatura"] --> B["Desenvolvimento: testes e verificações"]
    B --> C["Homologação: DAST, testes de API e aprovação"]
    C --> D{"Aprovação e verificação de assinatura e política"}
    D -- "Aprovado" --> E["Produção: entrega progressiva com monitoramento"]
    D -- "Reprovado" --> F["Bloqueio e correção"]
    E --> G["Monitoramento e reversão automática, se necessário"]
```

## 4. Aprovações, segregação de funções e gestão de mudanças

| Prática | Descrição |
|---|---|
| Segregação de funções automatizada | Quem escreve o código não é quem aprova a implantação em produção; garantida por proteção de ramos e por ambientes com revisores |
| Mudanças padrão (pré-aprovadas) | Mudanças de baixo risco, repetíveis e com verificações automáticas aprovadas no pipeline, sem comitês manuais |
| Mudanças normais e emergenciais | Avaliação de risco proporcional; mudanças de alto risco com revisão adicional; emergências com registro posterior |
| Evidências automáticas | O pipeline registra quem alterou, o que mudou, as verificações aprovadas, quem aprovou e quando |
| Janelas e congelamentos | Períodos críticos com restrições e exceções controladas |
| Integração com a gestão de mudanças corporativa | Registro automático das implantações no sistema de gestão de mudanças (pasta 12, arquivo 4) |
| Revisão de mudanças de alto risco | Alterações em identidade, rede, chaves e pipelines passam por revisão da segurança |

**Princípio:** a gestão de mudanças em DevSecOps substitui a **aprovação manual por evidências automáticas** para mudanças de baixo risco, concentrando a análise humana nas de alto risco.

## 5. Entrega progressiva e *feature flags*

| Técnica | Descrição | Segurança |
|---|---|---|
| Implantação canário | Parte pequena do tráfego recebe a nova versão; ampliada conforme as métricas | Limita o impacto de falhas e de regressões de segurança; monitorar erros de autenticação e de autorização |
| *Blue/green* | Duas versões em paralelo, com troca de tráfego | Reversão rápida |
| *Feature flags* | Ativação de funcionalidades por configuração | Controlar quem pode alterar flags; auditar mudanças; evitar flags que contornem controles de segurança |
| Reversão automática | Retorno à versão anterior quando indicadores degradam | Definir critérios, incluindo sinais de segurança |
| Observabilidade da nova versão | Métricas, registros e detecções específicas da versão | Detectar abusos e anomalias introduzidas |

## 6. Reversão e recuperação

| Prática | Descrição |
|---|---|
| Artefatos anteriores disponíveis | Versões e imagens anteriores mantidas, assinadas e verificadas |
| Reversão testada | Procedimentos exercitados regularmente |
| Alterações de banco compatíveis | Migrações reversíveis ou compatíveis com a versão anterior |
| Reversão do IaC | Estados anteriores e *pull requests* de reversão |
| Comunicação | Responsáveis e canais claros |

## 7. Evidências e métricas de entrega

| Evidência ou métrica | Uso |
|---|---|
| Registro de implantações (quem, o quê, quando, aprovação e verificações) | Auditoria e investigação |
| SBOM e proveniência por versão | Rastreabilidade (pasta 19, arquivo 3) |
| Resultados das verificações por versão | Evidência de controles |
| Frequência de implantação, tempo de entrega, taxa de falhas e tempo de recuperação (métricas DORA) | Capacidade de entrega: a segurança não deve degradá-la |
| Mudanças emergenciais e reversões | Qualidade do processo |

## 8. Exemplo prático: modernização da entrega de uma plataforma de pagamentos

| Item | Antes | Depois |
|---|---|---|
| IaC | Parte da infraestrutura criada manualmente; módulos sem padrão | 100% por IaC; módulos seguros por padrão; verificação de políticas no pipeline |
| Estado | Arquivos locais e compartilhados por e-mail | Estado remoto criptografado, com bloqueio, versionamento e acesso restrito |
| Alterações manuais | Frequentes (deriva de 14%) | Política que impede alterações fora do pipeline; deriva abaixo de 3% |
| Promoção | Reconstrução por ambiente | Artefato único promovido por resumo, assinado e verificado |
| Produção | Implantação por qualquer equipe com acesso | Ambiente protegido, revisores obrigatórios e papel restrito ao ramo principal |
| Mudanças | Comitê semanal para todas as mudanças | 82% de mudanças padrão aprovadas por evidências automáticas; comitê focado em alto risco |
| Entrega | Implantação total de uma vez | Canário com monitoramento e reversão automática |
| Dados de teste | Cópias de produção em homologação | Dados sintéticos e mascarados |
| Resultado | Frequência de implantação de semanal para diária; taxa de falhas de mudanças reduzida em 45%; evidências de auditoria geradas automaticamente | |

## 9. Casos de uso corporativos

- Biblioteca de módulos de IaC seguros por padrão, com catálogo e versões aprovadas.
- Gestão de mudanças baseada em evidências automáticas e em classificação por risco.
- Entrega progressiva com monitoramento de segurança e reversão automática.

## 10. Normas e frameworks relevantes

- NIST SP 800-218 (PS.2 e PS.3, proteger e arquivar o software; PW.6 e PW.9, configurações seguras); NIST SP 800-53 Rev. 5 (CM-2, CM-3, CM-5, CM-6 e SA-10); NIST SP 800-204D
- ISO/IEC 27002:2022 (8.9 gestão de configuração; 8.31 separação de ambientes; 8.32 gestão de mudanças; 8.33 informações de teste); CIS Controls v8.1 (controles 4 e 16)
- SLSA; métricas DORA; documentação de Terraform, OpenTofu, CloudFormation e Bicep

## 11. Checklist operacional: entrega e IaC

- [ ] Toda a infraestrutura como código, em repositório, com revisão e verificações automáticas (estática e políticas sobre o plano)
- [ ] Módulos seguros por padrão, de registro aprovado e com versões fixas
- [ ] Alterações em produção apenas pelo pipeline; identidades humanas sem escrita; detecção de deriva
- [ ] Estado do IaC remoto, criptografado, com bloqueio, versionamento e acesso restrito
- [ ] Artefato único promovido entre ambientes, assinado e verificado; configuração separada do artefato
- [ ] Ambientes e identidades isolados por ambiente; dados de teste sintéticos ou mascarados
- [ ] Segregação de funções por proteção de ramos e ambientes com revisores; mudanças padrão por evidências automáticas
- [ ] Entrega progressiva, *feature flags* controladas e reversão testada
- [ ] Registro de implantações e evidências por versão; métricas de entrega acompanhadas
- [ ] Revisão trimestral do processo

## 12. Referências

- HashiCorp. Terraform: remote state, backends e sentinel/OPA; OpenTofu (documentação).
- Open Policy Agent e Conftest; Checkov (documentação).
- DORA. Research Program; Humble, J.; Farley, D. Continuous Delivery. Addison-Wesley, 2010.
- Pastas 05, 09, 12, 17 e 19 deste repositório.
