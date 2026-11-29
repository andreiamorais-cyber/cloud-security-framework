# Identidade, Segredos e Rede das Cargas de Trabalho

> **Objetivo pedagógico:** dar a cada carga uma **identidade própria e temporária**, entregar **segredos** sem expô-los, restringir a **rede** com microssegmentação e controle de saída, proteger o **serviço de metadados** e autenticar a comunicação entre serviços (mTLS e identidades de carga como o SPIFFE): conhecer os mecanismos de identidade por plataforma (papéis de instância, identidade por pod e federação de identidades de carga), as práticas de gestão de segredos, as políticas de rede e a verificação com comandos de leitura.

## 1. Identidade da carga: o novo perímetro

| Princípio | Prática |
|---|---|
| Uma identidade por carga | Evitar identidades compartilhadas entre cargas diferentes |
| Credenciais temporárias | Emitidas pela plataforma e renovadas automaticamente; sem chaves de longa duração |
| Privilégio mínimo | Permissões apenas para o necessário, com condições (pasta 06, arquivo 3) |
| Federação de identidades de carga | Cargas fora do provedor (CI/CD, outros ambientes) usam federação, e não chaves estáticas |
| Revisão por uso real | Reduzir permissões não usadas (pasta 17, arquivo 6) |
| Registro e detecção | Uso da identidade fora do contexto esperado gera alerta (pasta 13, arquivo 4) |

| Plataforma | Mecanismo de identidade de carga |
|---|---|
| Máquinas virtuais | AWS: perfil de instância com papel; Azure: identidade gerenciada; Google Cloud: conta de serviço associada à instância |
| Contêineres em Kubernetes | AWS: IAM Roles for Service Accounts (IRSA) ou EKS Pod Identity; Azure: Workload Identity para AKS; Google Cloud: Workload Identity Federation para GKE |
| Funções sem servidor | Papel (AWS), identidade gerenciada (Azure) e conta de serviço (Google Cloud), por função |
| Cargas externas (pipelines e ambientes locais) | Federação OIDC e identidades de carga (pasta 06, arquivo 5; pasta 21) |

```mermaid
flowchart LR
    A["Carga em execução (pod, função ou VM)"] --> B["Apresenta um token da plataforma (identidade da carga)"]
    B --> C["Serviço de identidade do provedor valida a origem e as condições"]
    C --> D["Emite credenciais temporárias com permissões mínimas"]
    D --> E["Carga acessa apenas os recursos permitidos"]
    E --> F["Registros de acesso: quem, o quê e quando"]
    G["Sem chaves fixas no código, em imagens ou em variáveis"] -. "elimina" .-> B
```

## 2. Gestão de segredos

| Prática | Descrição |
|---|---|
| Cofre de segredos | AWS Secrets Manager, Azure Key Vault, Google Secret Manager ou HashiCorp Vault |
| Recuperação em tempo de execução | A carga busca o segredo com sua identidade; não é incorporado à imagem nem ao repositório |
| Evitar variáveis de ambiente em texto claro | Quando inevitável, usar montagem segura e limitar o acesso ao ambiente do processo |
| Rotação automática | Rotacionar periodicamente e após incidentes; credenciais de banco dinâmicas, quando possível |
| Menor privilégio nos segredos | Cada carga lê apenas os seus segredos |
| Segredos dinâmicos e de curta duração | Credenciais geradas sob demanda, com validade curta |
| Varredura de segredos | No código, nas imagens e nos registros (pasta 21) |
| Auditoria | Registro de acessos ao cofre; alerta de acessos anômalos |
| Proteção do cofre | Chaves do cliente, acesso privado e controles de exclusão (pasta 10) |

**Regra:** um segredo em uma imagem, em um repositório ou em um registro deve ser tratado como **comprometido**: rotacionar imediatamente.

## 3. Proteção do serviço de metadados

| Plataforma | Controle |
|---|---|
| AWS (instâncias) | Exigir sessão com tokens (IMDSv2); limitar o número de saltos de rede; desabilitar o serviço quando não for necessário |
| AWS (contêineres em instâncias) | Limitar os saltos para impedir o acesso dos contêineres ao serviço de metadados do nó e usar identidade por pod |
| Azure e Google Cloud | Exigir cabeçalhos específicos nas consultas ao serviço de metadados; restringir o acesso de contêineres e de cargas |
| Kubernetes | Política de rede que impede os pods de alcançar o endereço do serviço de metadados |

### Exemplo de política de rede do Kubernetes: impedir o acesso dos pods ao serviço de metadados

```yaml
# Exemplo ilustrativo: permite a saída dos pods do espaço de nomes, exceto para o endereço do serviço de metadados
# Requer um plugin de rede (CNI) que suporte políticas de rede; teste em homologação
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: negar-acesso-ao-servico-de-metadados
  namespace: extratos
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 169.254.169.254/32
```

Esta política **não restringe** os demais destinos: ela é apenas a proteção específica do serviço de metadados. A segmentação completa usa políticas de **negação por padrão** com permissões explícitas (pasta 20).

## 4. Rede da carga: microssegmentação e controle de saída

| Controle | Descrição |
|---|---|
| Negação por padrão | Sem comunicação, exceto a explicitamente permitida |
| Segmentação por função | Camadas separadas (borda, aplicação e dados) e contas ou redes distintas para ambientes diferentes |
| Regras por identidade | Referenciar grupos de segurança, etiquetas ou contas de serviço em vez de endereços IP |
| Acesso privado a serviços | Pontos de extremidade privados para armazenamento, bancos e APIs de serviços |
| Controle de saída | Restringir os destinos externos permitidos por carga; filtros de DNS e proxies (pasta 08, arquivo 6) |
| Segmentação em clusters | Políticas de rede por espaço de nomes e por carga |
| Inspeção e registros | Registros de fluxos e detecção de anomalias (pasta 13) |
| Portas de administração | Fechadas à internet; acesso por sessões gerenciadas |

## 5. Autenticação entre serviços

| Mecanismo | Descrição |
|---|---|
| TLS mútuo (mTLS) | Ambos os lados se autenticam com certificados; criptografa o tráfego (pasta 10, arquivo 4) |
| Malha de serviços | Aplica mTLS e políticas de autorização entre serviços de forma transparente |
| SPIFFE e SPIRE | Padrões e implementação de **identidades de carga** verificáveis, com certificados de curta duração por carga |
| Tokens de serviço de curta duração | Tokens assinados e com escopo mínimo, emitidos pela plataforma |
| Políticas de autorização por serviço | Permitir "o serviço A pode chamar a operação X do serviço B", e não "qualquer serviço interno" |

## 6. Verificações de leitura

```bash
# AWS: instâncias, perfis de identidade e exigência de sessão no serviço de metadados (somente leitura)
aws ec2 describe-instances --query "Reservations[].Instances[].[InstanceId,IamInstanceProfile.Arn,MetadataOptions.HttpTokens,MetadataOptions.HttpPutResponseHopLimit]" --output table

# AWS: segredos no Secrets Manager com rotação habilitada ou não (somente leitura; não exibe os valores)
aws secretsmanager list-secrets --query "SecretList[].[Name,RotationEnabled,LastRotatedDate]" --output table

# Azure: identidades gerenciadas atribuídas às máquinas virtuais (somente leitura)
az vm list --query "[].{nome:name, identidade:identity.type}" --output table

# Google Cloud: contas de serviço do projeto e chaves criadas pelo usuário (chaves de longa duração) — somente leitura
gcloud iam service-accounts list --format="table(email,disabled)"
gcloud iam service-accounts keys list --iam-account=sa-exemplo@ID-DO-PROJETO.iam.gserviceaccount.com --managed-by=user
```

O comando de segredos **não** revela valores. Chaves "gerenciadas pelo usuário" em contas de serviço são credenciais de longa duração: elimine-as sempre que possível em favor da federação.

## 7. Exemplo prático: eliminação de chaves estáticas em uma plataforma de pagamentos

| Item | Antes | Depois |
|---|---|---|
| Identidade das cargas | Chaves de acesso em variáveis de ambiente de 38 serviços | Identidade por serviço (pod e função), sem chaves fixas |
| Pipelines | 14 chaves de longa duração de CI/CD | Federação OIDC com papéis por ambiente e por ramo |
| Segredos | Senhas de bancos em arquivos de configuração | Cofre de segredos com credenciais dinâmicas e rotação de 30 dias |
| Metadados | IMDSv1 habilitado em 58% das instâncias; pods alcançando o serviço de metadados do nó | IMDSv2 obrigatório; política de rede de negação para pods |
| Rede | Rede interna plana entre camadas | Microssegmentação por identidade; saída por destinos aprovados |
| Entre serviços | HTTP interno sem autenticação | mTLS com malha de serviços e autorização por serviço |
| Resultado | 52 credenciais estáticas eliminadas; superfície de roubo de credenciais reduzida em 90%; um teste de intrusão posterior não conseguiu obter credenciais a partir de uma falha de aplicação simulada | |

## 8. Casos de uso corporativos

- Padrão de identidade de carga por plataforma, com proibição de chaves de longa duração.
- Plataforma de segredos com rotação, auditoria e entrega em tempo de execução.
- Microssegmentação por identidade e controle de saída para cargas críticas.

## 9. Normas e frameworks relevantes

- NIST SP 800-207 (Zero Trust); NIST SP 800-204B (autenticação e autorização entre serviços em microsserviços); NIST SP 800-53 Rev. 5 (IA-2, IA-5, AC-6, SC-7 e SC-12)
- ISO/IEC 27002:2022 (5.15 a 5.18, 8.2, 8.5, 8.20 a 8.22 e 8.24); CIS Controls v8.1 (controles 3, 5, 6 e 12)
- SPIFFE e SPIRE (CNCF); OWASP Secrets Management Cheat Sheet; CSA CCM v4 (IAM, CEK e IVS)

## 10. Checklist operacional: identidade, segredos e rede

- [ ] Uma identidade por carga, com credenciais temporárias e privilégio mínimo; sem chaves de longa duração
- [ ] Federação de identidades de carga para pipelines e cargas externas
- [ ] Segredos em cofre, recuperados em tempo de execução, rotacionados e auditados
- [ ] Varredura de segredos em código, imagens e registros; resposta de rotação imediata em caso de exposição
- [ ] Serviço de metadados protegido (sessão obrigatória, limite de saltos e política de rede para pods)
- [ ] Negação por padrão e microssegmentação por função e por identidade
- [ ] Controle de saída por destinos aprovados; acesso privado a serviços
- [ ] mTLS e autorização por serviço entre cargas críticas
- [ ] Alertas de uso de identidades de carga fora do contexto esperado
- [ ] Revisão trimestral de permissões, de segredos e de regras de rede

## 11. Referências

- Rose, S. et al. NIST SP 800-207: Zero Trust Architecture. 2020.
- Chandramouli, R. NIST SP 800-204B. 2021.
- SPIFFE (spiffe.io); OWASP. Secrets Management Cheat Sheet.
- Documentação de IAM Roles for Service Accounts e EKS Pod Identity, Azure Workload Identity e Google Workload Identity Federation (versões vigentes).
- Pastas 06, 07, 08, 10, 13 e 21 deste repositório.
