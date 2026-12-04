# Rede e Proteção de Borda na AWS

> **Objetivo pedagógico:** projetar e proteger a rede na AWS: **VPCs** e sub-redes (públicas, privadas e isoladas), **grupos de segurança** (com estado) e **NACLs** (sem estado), **endpoints de VPC e PrivateLink**, conectividade central com **Transit Gateway** e inspeção com **AWS Network Firewall**, controle de DNS com **Route 53 Resolver DNS Firewall**, proteção de aplicações com **WAF**, **CloudFront** e **Shield**, acesso administrativo com **Systems Manager Session Manager**, **logs de fluxo** e visibilidade; e verificar a configuração com comandos de leitura.

> **Nota:** a AWS vem acrescentando controles de rede (por exemplo, o bloqueio de acesso público em VPCs): **confirme na documentação vigente**. Os comandos são de leitura, com identificadores fictícios.

## 1. Arquitetura de referência

```mermaid
flowchart TD
    A["Internet"] --> B["CloudFront com WAF e Shield"]
    B --> C["Application Load Balancer (sub-redes públicas)"]
    C --> D["Cargas em sub-redes privadas (sem IP público)"]
    D --> E["Dados em sub-redes isoladas (sem rota para a internet)"]
    D --> F["Saída: NAT Gateway ou inspeção central com Network Firewall"]
    G["Endpoints de VPC (gateway para S3 e DynamoDB; interface via PrivateLink para outros serviços)"] -.-> D
    H["Transit Gateway: hub de conectividade com tabelas de rotas segmentadas"] -.-> D
    I["Logs de fluxo da VPC, do firewall e do WAF centralizados"] -.-> D
```

| Elemento | Função de segurança |
|---|---|
| VPC por conta e por ambiente | Isolamento de rede; sem sobreposição de CIDRs para permitir conectividade |
| Sub-redes **públicas** | Apenas recursos que precisam de entrada pública (balanceadores e NAT) |
| Sub-redes **privadas** | Cargas de aplicação, sem IP público, com saída controlada |
| Sub-redes **isoladas** | Dados (bancos), sem rota para a internet |
| NAT Gateway | Saída de cargas privadas; combinar com controle de saída |
| **Transit Gateway** | Hub entre VPCs e redes locais; **tabelas de rotas separadas** por domínio de segurança (produção, não produção e inspeção) |
| Conta de rede e de inspeção | Firewall e inspeção centralizados (inspeção de entrada, de saída e leste-oeste) |
| Acesso híbrido | VPN e Direct Connect (com criptografia MACsec ou VPN sobre Direct Connect, conforme o requisito) |

## 2. Grupos de segurança e NACLs

| Controle | Grupos de segurança | NACLs |
|---|---|---|
| Natureza | **Com estado**, aplicados a interfaces de rede | **Sem estado**, aplicados a sub-redes |
| Regras | Somente **permissões** | Permissões e **negações**, avaliadas por ordem |
| Uso recomendado | Principal controle de segmentação | Camada adicional (por exemplo, bloquear faixas conhecidas) |
| Referência a outros grupos | Regras que referenciam **grupos de segurança** (por função), em vez de endereços IP | Não |

Práticas:

| Prática | Descrição |
|---|---|
| Mínimo necessário | Regras específicas por porta e origem; sem `0.0.0.0/0` em portas de administração |
| Grupos por função | Cargas, balanceadores e bancos em grupos distintos, com regras por referência |
| Portas de administração | SSH (22) e RDP (3389) **nunca** abertos à internet; usar Session Manager |
| Regras de saída | Restringir a saída de cargas críticas (grupos de segurança e firewall) |
| Grupos padrão da VPC | Remover regras do grupo padrão e não utilizá-lo |
| Documentação e revisão | Dono, justificativa e revisão periódica; detecção de regras abertas (arquivo 7) |
| Gestão central | **AWS Firewall Manager** para impor grupos de segurança, WAF e firewalls em toda a organização |

```bash
# Grupos de segurança com regras de entrada abertas para a internet (IPv4) — somente leitura
aws ec2 describe-security-groups --filters Name=ip-permission.cidr,Values=0.0.0.0/0 \
  --query "SecurityGroups[].[GroupId,GroupName,VpcId]" --output table

# Instâncias com endereço IP público (superfície exposta) — somente leitura
aws ec2 describe-instances --query "Reservations[].Instances[?PublicIpAddress!=null].[InstanceId,PublicIpAddress,Tags[?Key=='Name']|[0].Value]" --output table
```

## 3. Endpoints de VPC e PrivateLink

| Tipo | Descrição | Segurança |
|---|---|---|
| **Endpoint de gateway** (S3 e DynamoDB) | Rota na tabela da sub-rede para o serviço, sem custo de processamento | Tráfego privado; **política de endpoint** restringe quais buckets, ações e principais podem ser usados |
| **Endpoint de interface** (PrivateLink) | Interface de rede privada para muitos serviços da AWS e para serviços de terceiros | Tráfego privado; grupo de segurança no endpoint; política de endpoint |
| PrivateLink para serviços próprios | Exposição privada de serviços entre VPCs e contas | Sem exposição pública; aprovação de conexões |
| Condições nas políticas | `aws:SourceVpce` e `aws:SourceVpc` em políticas de bucket e de chave | Garante que o acesso ocorra **somente pela rede privada** |
| DNS privado | Resolução do nome do serviço para o endereço privado do endpoint | Configurar corretamente |

```bash
# Endpoints de VPC (tipo e serviço) — somente leitura
aws ec2 describe-vpc-endpoints --query "VpcEndpoints[].[VpcEndpointId,ServiceName,VpcEndpointType,State]" --output table
```

## 4. AWS Network Firewall e controle de saída

| Recurso | Descrição |
|---|---|
| **AWS Network Firewall** | Firewall gerenciado com estado, com regras compatíveis com **Suricata**, filtragem por domínio e inspeção de tráfego |
| Arquitetura de inspeção | Implantação em uma VPC de inspeção atrás do Transit Gateway (entrada, saída e leste-oeste) |
| Listas de domínios permitidos | Controle de saída por FQDN (pasta 08, arquivo 6) |
| Registros | Alertas e fluxos enviados ao S3, CloudWatch ou Firehose, e ao SIEM |
| Firewall Manager | Políticas centralizadas para firewalls em várias contas |
| **Route 53 Resolver DNS Firewall** | Bloqueio ou alerta de consultas DNS a domínios maliciosos ou não aprovados (listas gerenciadas e personalizadas) |
| Registros de consultas DNS | Registros do Resolver para detecção e forense |

```bash
# Network Firewall e políticas — somente leitura
aws network-firewall list-firewalls --query "Firewalls[].[FirewallName,FirewallArn]" --output table

# Regras e grupos do DNS Firewall — somente leitura
aws route53resolver list-firewall-rule-groups --query "FirewallRuleGroups[].[Name,Id,OwnerId]" --output table
```

## 5. Proteção de aplicações: WAF, CloudFront e Shield

| Serviço | Função | Boas práticas |
|---|---|---|
| **AWS WAF** | Firewall de aplicações (camada 7) para CloudFront, ALB, API Gateway, AppSync e outros | Grupos de regras **gerenciadas** (OWASP, reputação de IP e específicas de aplicações), regras personalizadas, **limitação de taxa**, controle de bots e prevenção de fraude de contas; começar em **modo de contagem** e passar para bloqueio |
| **CloudFront** | CDN global | **OAC** (controle de acesso à origem) para S3; restringir a origem (ALB) para aceitar tráfego **somente do CloudFront** (cabeçalho secreto ou lista de prefixos gerenciada); TLS moderno; cabeçalhos de segurança |
| **AWS Shield Standard e Advanced** | Proteção contra DDoS (camadas 3, 4 e 7 com WAF) | Standard é incluso; **Advanced** adiciona detecção avançada, mitigação automática de camada 7 com WAF, proteção de custos e acesso à equipe de resposta |
| API Gateway | Limitação, autorizadores, WAF e chaves | Autenticação (IAM, Cognito e autorizadores Lambda); sem endpoints públicos desnecessários |
| Registros | Registros do WAF no S3, CloudWatch ou Firehose | Detecção e ajuste |
| Firewall Manager | Impor WAF e Shield Advanced em toda a organização | Padronização |

```bash
# Web ACLs do WAF (regionais) e proteções do Shield — somente leitura
aws wafv2 list-web-acls --scope REGIONAL --query "WebACLs[].[Name,Id]" --output table
aws shield describe-subscription 2>/dev/null
```

## 6. Acesso administrativo: Session Manager

| Recurso | Descrição | Segurança |
|---|---|---|
| **Systems Manager Session Manager** | Sessões de shell e de portas em instâncias gerenciadas **sem abrir portas de entrada**, sem bastiões e sem chaves SSH | Controle por IAM; **registro das sessões** (S3 e CloudWatch); MFA e condições; restrição por etiquetas |
| Encaminhamento de portas | Acesso a bancos e a serviços privados pelo Session Manager | Sem exposição pública |
| **EC2 Instance Connect Endpoint** | Acesso SSH e RDP a instâncias privadas sem IP público e sem bastião | Registro e controle por IAM |
| Verified Access | Acesso a aplicações corporativas sem VPN, com avaliação de identidade e de dispositivo | Zero Trust (pasta 07) |
| VPN cliente | Acesso à VPC por VPN, com autenticação do provedor de identidade | Alternativa |

## 7. Logs de fluxo e visibilidade

| Fonte | Uso |
|---|---|
| **Logs de fluxo da VPC** | Metadados de tráfego (origem, destino, portas, ação) enviados ao S3 ou ao CloudWatch; habilitar para VPCs críticas, em formato estendido |
| Espelhamento de tráfego (*Traffic Mirroring*) | Captura de pacotes para inspeção e forense (pasta 23, arquivo 3) |
| Registros do Network Firewall, do WAF, do DNS Firewall e do ALB | Detecção, ajuste e investigação |
| VPC Reachability Analyzer e Network Access Analyzer | Análise de **alcançabilidade** e de caminhos não intencionais |
| GuardDuty | Detecção baseada em fluxos de VPC, DNS e eventos |

```bash
# Logs de fluxo habilitados — somente leitura
aws ec2 describe-flow-logs --query "FlowLogs[].[FlowLogId,ResourceId,TrafficType,LogDestinationType,FlowLogStatus]" --output table
```

```
# CloudWatch Logs Insights (grupo de logs dos fluxos da VPC): conexões rejeitadas a portas de administração, por origem
fields @timestamp, srcAddr, dstAddr, dstPort, action
| filter action = "REJECT" and dstPort in [22, 3389]
| stats count(*) as tentativas by srcAddr
| sort tentativas desc
| limit 20
```

## 8. Exemplo prático: reestruturação da rede de uma plataforma

| Item | Antes | Depois |
|---|---|---|
| Topologia | VPCs isoladas por conta, sem inspeção central | Transit Gateway com tabelas segmentadas e VPC de inspeção com Network Firewall |
| Portas de administração | SSH e RDP abertos a faixas amplas em 17 grupos de segurança | Fechados; Session Manager com registro de sessões |
| Dados e PaaS | 6 bancos publicamente acessíveis; tráfego ao S3 pela internet | Sub-redes isoladas; endpoints de gateway e de interface com políticas; condições `aws:SourceVpce` |
| Aplicações públicas | ALBs expostos diretamente | CloudFront com WAF (regras gerenciadas e limitação de taxa) e origem aceitando apenas o CloudFront; Shield Advanced para as aplicações críticas |
| Saída | Livre por NAT | Network Firewall com lista de domínios aprovados; DNS Firewall |
| Gestão | Regras por conta | Firewall Manager impondo grupos de segurança e WAF |
| Visibilidade | Logs de fluxo em 30% das VPCs | 100% das VPCs críticas, com alertas |
| Resultado | Superfície de exposição de rede reduzida em 87%; em um teste de intrusão, nenhum serviço de dados foi alcançado a partir da internet | |

## 9. Casos de uso corporativos

- Arquitetura de rede de referência (VPC, Transit Gateway e inspeção) implantada por IaC.
- Padrão de acesso privado por endpoints e de acesso administrativo por Session Manager.
- Políticas de WAF e de Shield por criticidade, impostas pelo Firewall Manager.

## 10. Normas e frameworks relevantes

- AWS FSBP (EC2, VPC, ELB e CloudFront); CIS AWS Foundations Benchmark (rede); Well-Architected (Proteção da infraestrutura)
- NIST SP 800-53 Rev. 5 (SC-7, SC-8 e AC-4); NIST SP 800-207; ISO/IEC 27002:2022 (8.20 a 8.22); PCI DSS v4.0.1 (requisitos 1 e 6.4)
- Pasta 08 deste repositório (segurança de rede em nuvem)

## 11. Checklist operacional: rede na AWS

- [ ] VPCs por conta e ambiente; sub-redes públicas, privadas e isoladas; Transit Gateway com tabelas segmentadas e inspeção central
- [ ] Grupos de segurança por função e com regras mínimas; nenhuma porta de administração aberta à internet; regras amplas detectadas e corrigidas
- [ ] Endpoints de VPC com políticas; condições `aws:SourceVpce` em S3 e KMS para dados críticos
- [ ] Network Firewall e DNS Firewall com controle de saída; Firewall Manager para padronização
- [ ] WAF em modo de bloqueio para aplicações públicas, CloudFront com origem protegida e Shield Advanced para as críticas
- [ ] Administração por Session Manager (ou Instance Connect Endpoint), com registro e MFA
- [ ] Logs de fluxo, de WAF, de firewall e de DNS centralizados, com alertas; análise de alcançabilidade
- [ ] Revisão trimestral das regras e da topologia

## 12. Referências

- AWS. Amazon VPC; AWS PrivateLink; AWS Network Firewall; AWS WAF; AWS Shield; AWS Systems Manager Session Manager; Amazon CloudFront (documentação vigente).
- AWS. Security Reference Architecture (rede).
- Pastas 07, 08 e 17 deste repositório.
