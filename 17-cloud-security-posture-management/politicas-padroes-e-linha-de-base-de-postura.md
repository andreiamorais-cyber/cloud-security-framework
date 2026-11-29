# Políticas, Padrões e Linha de Base de Postura

> **Objetivo pedagógico:** definir o que será avaliado e como: escolher padrões (CIS, benchmarks dos provedores, CSA CCM, NIST, ISO e normas setoriais), derivar a linha de base própria e mapeá-la aos controles das ferramentas, escrever políticas como código (Open Policy Agent e Rego, Cloud Custodian), atribuir severidade, gerir supressões com expiração, versionar e testar as regras antes de impô-las, e medir a conformidade por padrão com DuckDB.

## 1. Padrões e referências

| Padrão | Origem | Uso |
|---|---|---|
| CIS Foundations Benchmarks (AWS, Azure e Google Cloud) | Center for Internet Security | Linha de base técnica independente, com níveis de perfil |
| CIS Benchmarks de Kubernetes, Docker e Microsoft 365 | CIS | Postura de clusters, contêineres e SaaS |
| AWS Foundational Security Best Practices | AWS | Boas práticas por serviço |
| Microsoft Cloud Security Benchmark | Microsoft | Controles e orientações para Azure e multinuvem |
| Boas práticas e blueprints do Google Cloud | Google Cloud | Orientações por serviço |
| CSA Cloud Controls Matrix v4 | Cloud Security Alliance | Controles de nuvem mapeados a normas |
| NIST SP 800-53 Rev. 5 e NIST CSF 2.0 | NIST | Catálogo de controles e estrutura de gestão |
| ISO/IEC 27001:2022 e 27017 | ISO/IEC | Certificação e controles específicos de nuvem |
| PCI DSS v4.0.1 | PCI SSC | Dados de cartões |
| Normas e leis brasileiras | LGPD, Resolução CMN 4.893/2021, Resolução BCB 85/2021 e outras | Requisitos legais e setoriais |

## 2. Da linha de base à política da ferramenta

```mermaid
flowchart TD
    A["Padrões externos (CIS, CCM, NIST, ISO e normas setoriais)"] --> B["Linha de base própria (BSL-01 a BSL-30, pasta 12)"]
    B --> C["Mapeamento a controles verificáveis por provedor e por serviço"]
    C --> D["Políticas implementadas: ferramenta de postura, regras nativas e políticas como código"]
    D --> E["Avaliação contínua e relatórios por padrão"]
    E --> F["Revisão: falsos positivos, mudanças dos provedores e novas ameaças"]
    F --> B
```

| Passo | Prática |
|---|---|
| Linha de base própria | Defina os controles obrigatórios da organização; os padrões externos são insumos |
| Mapeamento | Cada controle da linha de base aponta para as verificações equivalentes em cada provedor e padrão |
| Rastreabilidade | Cada regra ativa tem ID, descrição, controle de origem, severidade, responsável e versão |
| Cobertura | Identifique controles sem verificação automatizada e trate-os por avaliação manual ou por novas regras |
| Perfis por ambiente | Rigor maior em produção; verificações educativas em desenvolvimento |

## 3. Severidade das regras

| Severidade | Critério (exemplo) | Resposta |
|---|---|---|
| Crítica | Exposição direta de dados restritos ou controle administrativo da conta | Alerta imediato; prazo de horas a poucos dias |
| Alta | Enfraquecimento relevante de controles ou exposição de dados confidenciais | Prazo de até 30 dias |
| Média | Desvio de boas práticas com impacto limitado | Prazo de até 90 dias |
| Baixa | Melhoria de endurecimento | Próximo ciclo |
| Informativa | Observação | Sem prazo |

A severidade da regra é o **ponto de partida**; a prioridade final considera o contexto do recurso (arquivo 4). Alinhe os prazos aos SLAs das pastas 15 e 16.

## 4. Políticas como código

**Política como código** descreve regras em linguagem declarativa, versionada, testável e aplicável em vários pontos: antes da implantação (pipeline), na admissão (clusters) e em execução (varredura contínua).

### 4.1 Open Policy Agent (Rego) e Conftest: verificação de plano do Terraform

```rego
# politicas/rede.rego — exemplo ilustrativo
package terraform.rede

import rego.v1

# Nega regras de entrada que abrem a porta 22 (SSH) para a internet
deny contains msg if {
	some rc in input.resource_changes
	rc.type == "aws_security_group_rule"
	rc.change.after.type == "ingress"
	"0.0.0.0/0" in rc.change.after.cidr_blocks
	rc.change.after.from_port <= 22
	rc.change.after.to_port >= 22
	msg := sprintf("Regra %s abre a porta 22 para a internet", [rc.address])
}
```

```bash
# Gerar o plano em JSON e avaliar com o Conftest (somente leitura; não aplica mudanças)
terraform plan -out=plano.tfplan
terraform show -json plano.tfplan > plano.json
conftest test plano.json --policy politicas/
```

O exemplo trata apenas de um tipo de recurso; políticas completas cobrem regras de grupos de segurança em linha, outros provedores e outras portas. Teste as regras com planos de exemplo (positivos e negativos).

### 4.2 Cloud Custodian: política de relato (sem ação)

```yaml
# Exemplo ilustrativo com Cloud Custodian: identifica buckets sem bloqueio de acesso público (modo de relato)
policies:
  - name: armazenamento-sem-bloqueio-de-acesso-publico
    resource: aws.s3
    description: Relata buckets em que o bloqueio de acesso público não está totalmente habilitado.
    filters:
      - type: check-public-block
        BlockPublicAcls: false
```

```bash
# Execução em modo de relato (a política acima não possui ações) — confirme as opções na documentação da versão instalada
custodian run --dryrun -s saida politica-armazenamento.yml
```

Prefira iniciar **sempre em modo de relato** (sem ação) e só depois habilitar ações de remediação (arquivo 5).

### 4.3 Políticas nativas

| Provedor | Mecanismo | Efeitos típicos |
|---|---|---|
| AWS | AWS Config (regras gerenciadas e personalizadas, pacotes de conformidade); SCPs | Avaliação e prevenção em nível de organização |
| Azure | Azure Policy (iniciativas e definições) | Audit, Deny, DeployIfNotExists, Modify, AuditIfNotExists |
| Google Cloud | Políticas organizacionais (restrições, como a prevenção de acesso público a armazenamento e a proibição de endereços externos em instâncias) | Prevenção por herança na hierarquia |

## 5. Supressões e exceções

| Tipo | Descrição | Requisitos |
|---|---|---|
| Falso positivo | A regra não se aplica ao recurso | Evidência; revisão por segundo avaliador; ajuste da regra, quando possível |
| Exceção justificada | O desvio é necessário (por exemplo, um armazenamento público intencional de arquivos públicos) | Justificativa, dono, controles compensatórios, **prazo de expiração** e alçada |
| Risco aceito | O desvio persiste temporariamente por impossibilidade de correção | Fluxo formal (pasta 04, arquivo 5), com revisão |
| Escopo excluído | Recurso fora do escopo da política (por exemplo, ambiente descartável) | Critérios objetivos e inventário das exclusões |

Regras: **supressões expiram**; toda supressão tem dono e justificativa; as supressões ativas são **auditadas periodicamente** e reportadas (indicador de exceções ativas e vencidas, arquivo 7).

## 6. Ciclo de vida das políticas

| Fase | Prática |
|---|---|
| Criação | A partir de um requisito da linha de base, com teste e documentação |
| Teste | Executar em modo de relato em um subconjunto; medir falsos positivos e impacto |
| Implantação gradual | Primeiro relato, depois alerta e, por fim, prevenção (negação), por ambiente |
| Versionamento | Repositório com revisão e histórico; liberação controlada |
| Comunicação | Aviso às equipes antes de impor novas regras, com prazo de adequação |
| Revisão periódica | Atualização diante de mudanças dos provedores, de novas ameaças e de falsos positivos recorrentes |
| Desativação | Regras obsoletas removidas com registro |

## 7. Conformidade por padrão com DuckDB

`avaliacoes_padrao.csv` (fictício, exportado da ferramenta):

```
padrao,controle,resultado,ativo,conta
CIS-AWS,1.5-mfa-raiz,PASS,conta-raiz,conta-prod-01
CIS-AWS,2.1.4-bloqueio-publico,FAIL,bucket-legado-01,conta-prod-01
CIS-AWS,3.1-trilha-multirregiao,PASS,trilha-org,conta-prod-01
CIS-AWS,5.2-sg-ssh-aberto,FAIL,sg-teste-09,conta-dev-03
PCI-DSS,1.2.1-segmentacao,PASS,vpc-pagamentos,conta-prod-01
PCI-DSS,3.5.1-criptografia-em-repouso,FAIL,volume-relatorios,conta-prod-02
```

```sql
-- Percentual de conformidade por padrão e por conta
SELECT padrao, conta,
       count(*) AS verificacoes,
       count(*) FILTER (WHERE resultado = 'FAIL') AS falhas,
       round(100.0 * count(*) FILTER (WHERE resultado = 'PASS') / count(*), 1) AS pct_conforme
FROM read_csv_auto('avaliacoes_padrao.csv')
GROUP BY padrao, conta
ORDER BY pct_conforme, padrao;

-- Controles com mais falhas (indicam causas sistêmicas)
SELECT controle, count(*) AS falhas
FROM read_csv_auto('avaliacoes_padrao.csv')
WHERE resultado = 'FAIL'
GROUP BY controle
ORDER BY falhas DESC;
```

## 8. Mapa de controles equivalentes (exemplo)

| Controle da linha de base | AWS | Azure | Google Cloud |
|---|---|---|---|
| BSL: armazenamento sem acesso público | Bloqueio de acesso público do S3 (conta e bucket) | Desabilitar acesso público a blobs na conta de armazenamento | Prevenção de acesso público no armazenamento e acesso uniforme |
| BSL: portas de administração fechadas à internet | Grupos de segurança sem 0.0.0.0/0 em SSH e RDP | Grupos de segurança de rede sem origem "qualquer" em SSH e RDP | Regras de firewall sem origem 0.0.0.0/0 em SSH e RDP |
| BSL: trilhas de auditoria centralizadas e imutáveis | CloudTrail multirregião, com validação de integridade e conta de registros | Registro de atividades e configurações de diagnóstico enviados a um espaço central | Registros de auditoria agregados em um destino central protegido |
| BSL: MFA para identidades humanas | MFA para usuários e para a conta raiz | Autenticação multifator por acesso condicional | Verificação em duas etapas e chaves de segurança |
| BSL: criptografia em repouso com chaves gerenciadas | KMS com política mínima e rotação | Chaves gerenciadas pelo cliente em Key Vault | Chaves do Cloud KMS com rotação |

## 9. Exemplo prático: implantação gradual de uma política de acesso público

| Fase | Ação | Resultado |
|---|---|---|
| Semana 1 | Regra em modo de relato nas 48 contas | 311 armazenamentos sem bloqueio total; 52 intencionais (conteúdo público) |
| Semana 2 | Exceções documentadas dos 52, com donos, justificativa e expiração em 6 meses | Lista de exceções ativas publicada |
| Semana 3 | Alerta às equipes e prazo de 30 dias para os 259 restantes | 190 corrigidos pelas equipes; 69 pendentes |
| Semana 6 | Política organizacional que impede **novos** recursos públicos, exceto por exceção formal | Nenhum novo armazenamento público sem exceção |
| Semana 10 | Pendências residuais corrigidas por módulo de IaC e por ação do time de plataforma | Conformidade de 100% do controle, mantida por prevenção |

## 10. Casos de uso corporativos

- Catálogo de políticas rastreável, com mapeamento a padrões e aos controles da linha de base.
- Repositório de políticas como código com revisão, testes e liberação gradual.
- Relatórios de conformidade por padrão para auditorias e clientes.

## 11. Normas e frameworks relevantes

- CIS Foundations Benchmarks; CSA CCM v4; NIST SP 800-53 Rev. 5 (CM-2, CM-6 e CM-7); NIST SP 800-128 (gestão de configuração de segurança)
- ISO/IEC 27002:2022 (8.9, gestão de configuração); ISO/IEC 27017:2015
- Open Policy Agent e Conftest; Cloud Custodian; AWS Config; Azure Policy; políticas organizacionais do Google Cloud

## 12. Checklist operacional: políticas e padrões

- [ ] Padrões adotados definidos e linha de base própria mapeada a verificações por provedor
- [ ] Catálogo de regras com ID, descrição, controle de origem, severidade, dono e versão
- [ ] Políticas como código versionadas, revisadas e testadas (casos positivos e negativos)
- [ ] Implantação gradual: relato, alerta e prevenção, com comunicação prévia às equipes
- [ ] Supressões e exceções com justificativa, alçada, dono e expiração; revisão periódica
- [ ] Controles sem verificação automatizada identificados e tratados
- [ ] Relatórios de conformidade por padrão e por escopo
- [ ] Revisão semestral das regras diante de mudanças dos provedores e de falsos positivos

## 13. Referências

- CIS. CIS Foundations Benchmarks.
- Open Policy Agent (openpolicyagent.org) e Conftest (conftest.dev); Cloud Custodian (cloudcustodian.io) (documentação).
- Souppaya, M.; Scarfone, K. NIST SP 800-128: Guide for Security-Focused Configuration Management of Information Systems. 2011.
- Microsoft. Azure Policy; Amazon Web Services. AWS Config; Google Cloud. Organization Policy Service (documentação vigente).
- Pastas 11 e 12 deste repositório.
