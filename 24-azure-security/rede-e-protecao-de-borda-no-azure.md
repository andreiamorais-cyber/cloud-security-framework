# Rede e Proteção de Borda no Azure

> **Objetivo pedagógico:** projetar e proteger a rede no Azure: arquiteturas **hub e spokes** (ou rede de área ampla virtual), **segmentação** com NSG e grupos de segurança de aplicativos, **Azure Firewall** (inclusive filtragem por FQDN e inspeção), **Private Link e pontos de extremidade privados** para PaaS, acesso administrativo com **Azure Bastion**, proteção de aplicações com **WAF** (Application Gateway e Front Door), **proteção contra DDoS**, DNS privado e **logs de fluxo**; e verificar a configuração com comandos de leitura e consultas.

> **Nota:** o Azure está substituindo os **logs de fluxo de NSG** pelos **logs de fluxo de rede virtual**: confirme o calendário e a recomendação vigentes na documentação. Os comandos são de leitura, com identificadores fictícios.

## 1. Arquitetura de referência

```mermaid
flowchart TD
    A["Internet"] --> B["Front Door com WAF ou Application Gateway com WAF (camada 7)"]
    B --> C["Rede de hub: Azure Firewall, Bastion, gateways VPN e ExpressRoute, DNS"]
    C --> D["Spoke Corp: cargas internas (acesso privado)"]
    C --> E["Spoke Online: cargas de aplicação"]
    C --> F["Spoke de dados: PaaS por pontos de extremidade privados"]
    G["Rotas definidas pelo usuário: tráfego dos spokes passa pelo firewall do hub"] -.-> C
    H["NSG e grupos de segurança de aplicativos em cada sub-rede"] -.-> D
    H -.-> E
    I["DDoS Protection nas redes com IPs públicos"] -.-> B
    J["Logs de fluxo, DNS e firewall enviados ao Log Analytics"] -.-> C
```

| Elemento | Função de segurança |
|---|---|
| Hub | Concentra firewall, conectividade híbrida, DNS e inspeção; ponto central de controle de saída |
| Spokes | Redes das cargas, isoladas entre si; peering com o hub |
| Rede de área ampla virtual (Virtual WAN) | Alternativa gerenciada para topologias maiores e multirregião |
| Rotas definidas pelo usuário | Forçam o tráfego a passar pelo firewall |
| Separação por sensibilidade | Spokes e assinaturas distintos para cargas de sensibilidades diferentes |

## 2. NSG e segmentação

| Controle | Prática |
|---|---|
| NSG por sub-rede | Regras explícitas; **negar por padrão** o que não é necessário (as regras padrão permitem tráfego dentro da VNet e saída para a internet) |
| Grupos de segurança de aplicativos (ASG) | Regras baseadas em **funções de carga**, e não em endereços IP |
| Portas de administração | **Nunca** abertas à internet (SSH 22 e RDP 3389); usar Bastion ou acesso privado |
| Rótulos de serviço | Usar *service tags* (por exemplo, `Storage` e `AzureActiveDirectory`) em vez de faixas de IP |
| Regras de entrada amplas (`*`, `Internet` e `0.0.0.0/0`) | Detectar e corrigir por política e por consultas (arquivo 3) |
| Regras de saída | Restringir a saída de cargas críticas; usar o firewall do hub |
| Prioridades e documentação | Regras documentadas, com dono e justificativa; revisão periódica |
| Administradores de rede de rede com PIM | Alterações de NSG com permissões elevadas sob demanda |

```bash
# Regras de entrada permitidas a partir de qualquer origem/internet em um NSG — somente leitura
az network nsg rule list --resource-group rg-rede --nsg-name nsg-web --query \
  "[?access=='Allow' && direction=='Inbound' && (sourceAddressPrefix=='*' || sourceAddressPrefix=='Internet')].{regra:name, porta:destinationPortRange, prioridade:priority}" \
  --output table

# Endereços IP públicos existentes (superfície exposta) — somente leitura
az network public-ip list --query "[].{nome:name, grupo:resourceGroup, endereco:ipAddress, associadoA:ipConfiguration.id}" --output table
```

## 3. Azure Firewall e inspeção

| Recurso | Descrição |
|---|---|
| Azure Firewall (Standard e Premium) | Firewall gerenciado com estado; regras de rede, de aplicação (FQDN) e de DNAT |
| Premium | Inspeção de TLS, sistema de detecção e prevenção de intrusões (IDPS), filtragem por URL e por categorias da web |
| Firewall Manager e políticas | Políticas centralizadas e herdáveis para vários firewalls e hubs |
| Controle de saída | Permitir apenas FQDNs e categorias aprovadas; bloquear o restante (pasta 08, arquivo 6) |
| Registros | Registros de regras de rede e de aplicação, e de IDPS, enviados ao Log Analytics e ao Sentinel |
| Alta disponibilidade e zonas | Implantação em zonas de disponibilidade |
| Inteligência de ameaças | Filtragem baseada em inteligência da Microsoft (alertar ou negar) |

## 4. Private Link e acesso privado a PaaS

| Recurso | Descrição | Segurança |
|---|---|---|
| **Pontos de extremidade privados** (*private endpoints*) | Interface de rede privada na sua VNet para um serviço PaaS (armazenamento, SQL, Key Vault, Cosmos DB e outros) | O tráfego não passa pela internet pública; permite **desabilitar o acesso público** do serviço |
| Zonas de DNS privado | Resolução do nome do serviço para o endereço privado | Configurar corretamente, integradas ao hub (evita falhas de resolução) |
| **Pontos de extremidade de serviço** (*service endpoints*) | Estendem a identidade da VNet ao serviço, mas o serviço mantém endereço público | Menos isolamento que o Private Link; avaliar |
| Private Link para serviços próprios | Expor serviços a outros locatários e redes sem exposição pública | Controle por aprovação de conexões |
| Políticas | `Deny` para criação de serviços PaaS com acesso público; `DeployIfNotExists` para zonas de DNS privado | Governança (arquivo 3) |

```bash
# Pontos de extremidade privados e serviços de destino — somente leitura
az network private-endpoint list --query "[].{nome:name, grupo:resourceGroup, subrede:subnet.id, destino:privateLinkServiceConnections[0].privateLinkServiceId}" --output table
```

## 5. Proteção de aplicações: WAF

| Serviço | Camada | Observações |
|---|---|---|
| **Azure Front Door** com WAF | Borda global, camada 7 | Entrega global, aceleração e proteção; restringir a origem para aceitar tráfego **somente do Front Door** (por identificador e por faixas de serviço) |
| **Application Gateway** com WAF | Regional, camada 7 | Terminação de TLS, balanceamento e proteção por região |
| Conjuntos de regras | Conjuntos gerenciados (baseados no OWASP Core Rule Set e inteligência da Microsoft) e regras personalizadas | Começar em modo de **detecção**, ajustar exclusões e passar para **prevenção** |
| Regras personalizadas | Limitação de taxa, bloqueio geográfico, listas de IP e regras para APIs | Mitigações rápidas para vulnerabilidades (proteção virtual, pasta 15, arquivo 5) |
| Proteção contra bots | Conjuntos de regras de bots | Abuso e raspagem |
| Registros | Registros de WAF no Log Analytics e no Sentinel | Detecção e ajuste |
| Origem protegida | A aplicação não deve aceitar tráfego direto, contornando o WAF | Restrições de acesso e NSG |

## 6. Proteção contra DDoS

| Recurso | Descrição |
|---|---|
| Proteção básica da plataforma | Incluída na infraestrutura do Azure, para a rede do Azure |
| **Azure DDoS Protection** (para redes ou para IPs) | Mitigação adaptativa, métricas, alertas, relatórios e suporte de resposta rápida (conforme o plano); aplicada a IPs públicos |
| Arquitetura resiliente | Escalabilidade, distribuição e WAF na camada 7 (pasta 08, arquivo 4) |
| Planejamento | Testes de simulação autorizados com parceiros homologados; planos de resposta |

## 7. Acesso administrativo: Azure Bastion e acesso just-in-time

| Recurso | Descrição | Segurança |
|---|---|---|
| **Azure Bastion** | Acesso RDP e SSH a máquinas virtuais pelo portal e por cliente nativo, por TLS, **sem IP público** nas VMs | Elimina portas de administração expostas; registros de sessões (conforme o SKU) |
| **Acesso just-in-time a VMs** (Defender for Cloud) | Abre as portas de administração apenas por tempo limitado, mediante solicitação e aprovação | Reduz a janela de exposição |
| Acesso pelo Entra ID | Login em VMs com credenciais do Entra, MFA e acesso condicional (extensões de login) | Elimina contas locais compartilhadas |
| Redes privadas e VPN | Administração por VPN ou ExpressRoute | Sem exposição pública |

## 8. Logs de fluxo, DNS e visibilidade

| Fonte | Uso |
|---|---|
| Logs de fluxo de rede virtual (e de NSG, em transição) | Metadados de tráfego para detecção e forense; envio a conta de armazenamento ou Log Analytics com análise de tráfego |
| Network Watcher | Diagnóstico, captura de pacotes sob demanda, verificação de conectividade e topologia |
| Registros do Azure Firewall e do WAF | Tráfego permitido e negado, inspeção e ataques |
| DNS (Azure DNS e resolvedor privado) | Consultas e resolução; detecção de domínios suspeitos (pasta 08, arquivo 6) |
| Atividade de rede no Defender for Cloud | Recomendações e alertas |

```bash
# Logs de fluxo configurados em uma região (confirme o tipo: NSG ou rede virtual) — somente leitura
az network watcher flow-log list --location brazilsouth --output table
```

## 9. Consultas KQL úteis (Log Analytics e Sentinel)

```
// Alterações em regras de NSG (criação ou atualização) com o chamador e o endereço de origem
AzureActivity
| where OperationNameValue in~ ("MICROSOFT.NETWORK/NETWORKSECURITYGROUPS/SECURITYRULES/WRITE", "MICROSOFT.NETWORK/NETWORKSECURITYGROUPS/WRITE")
| where ActivityStatusValue =~ "Success"
| project TimeGenerated, Caller, CallerIpAddress, ResourceGroup, Resource=tostring(split(_ResourceId, "/")[-1])
| order by TimeGenerated desc
```

Os nomes de operações e de tabelas dependem da configuração dos registros: confirme os esquemas no seu espaço de trabalho.

## 10. Exemplo prático: reestruturação da rede de uma plataforma

| Item | Antes | Depois |
|---|---|---|
| Topologia | VNets isoladas, sem inspeção central | Hub e spokes com Azure Firewall Premium, rotas forçadas e DNS privado centralizado |
| Portas de administração | SSH e RDP abertos a faixas amplas em 17 VMs | Fechadas; Bastion e acesso just-in-time |
| PaaS | 58 contas de armazenamento e 14 bancos com acesso por rede pública | Pontos de extremidade privados e acesso público desabilitado; política `Deny` para novos recursos públicos |
| Aplicações públicas | Expostas diretamente por IPs públicos | Front Door com WAF em prevenção; origens aceitam apenas tráfego do Front Door |
| Saída | Livre | Firewall com lista de FQDNs aprovados; IDPS em modo de alerta e depois de negação |
| DDoS | Proteção básica | Proteção para IPs críticos e planos de resposta |
| Visibilidade | Logs de fluxo em 30% das redes | 100% das redes críticas, com análise e alertas |
| Resultado | Superfície de exposição de rede reduzida em 85%; em um teste de intrusão, nenhum serviço de dados foi alcançado a partir da internet | |

## 11. Casos de uso corporativos

- Arquitetura de rede de referência (hub e spokes) implantada por IaC, com políticas de rede por grupo de gerenciamento.
- Padrão de acesso privado a PaaS e de acesso administrativo por Bastion e just-in-time.
- Política de WAF e de proteção de borda por criticidade.

## 12. Normas e frameworks relevantes

- Microsoft Cloud Security Benchmark (Segurança de rede); CIS Microsoft Azure Foundations Benchmark (rede); NIST SP 800-53 Rev. 5 (SC-7, SC-8 e AC-4)
- NIST SP 800-207 (Zero Trust); ISO/IEC 27002:2022 (8.20 a 8.22); PCI DSS v4.0.1 (requisitos 1 e 6.4)
- Pasta 08 deste repositório (segurança de rede em nuvem)

## 13. Checklist operacional: rede no Azure

- [ ] Arquitetura hub e spokes (ou rede de área ampla virtual) com rotas forçadas ao firewall e segmentação por sensibilidade
- [ ] NSG e ASG com negação por padrão; nenhuma porta de administração aberta à internet; regras amplas detectadas e corrigidas
- [ ] Azure Firewall com controle de saída por FQDN e, para cargas críticas, inspeção e IDPS
- [ ] Pontos de extremidade privados e DNS privado para PaaS; acesso público desabilitado e imposto por política
- [ ] WAF em prevenção para aplicações públicas; origens aceitando apenas tráfego do WAF
- [ ] Proteção contra DDoS para IPs críticos; planos de resposta
- [ ] Administração por Bastion, acesso just-in-time e login pelo Entra ID
- [ ] Logs de fluxo, de firewall, de WAF e de DNS centralizados, com alertas
- [ ] Revisão trimestral das regras e da topologia

## 14. Referências

- Microsoft. Azure Firewall, Azure Private Link, Azure Bastion, Azure Front Door e Application Gateway WAF, Azure DDoS Protection e Virtual Network flow logs (documentação vigente).
- Microsoft. Hub-spoke network topology in Azure (arquitetura de referência).
- Pastas 07, 08 e 17 deste repositório.
