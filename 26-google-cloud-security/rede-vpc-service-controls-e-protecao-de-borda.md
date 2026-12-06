# Rede, VPC Service Controls e Proteção de Borda

> **Objetivo pedagógico:** projetar e proteger a rede no Google Cloud: **VPC** global e sub-redes, **Shared VPC**, **políticas de firewall** (hierárquicas, de rede e Cloud NGFW), acesso privado a serviços Google (**Private Google Access** e **Private Service Connect**), perímetros de dados com **VPC Service Controls**, proteção de aplicações com **Cloud Armor** e balanceadores, acesso administrativo com **IAP**, DNS seguro e **logs** de rede.

> **Segurança:** os comandos são de leitura, com identificadores fictícios. Perímetros e regras de firewall podem interromper serviços: use o **modo de teste (dry run)** e valide antes de impor.

## 1. Arquitetura de referência

```mermaid
flowchart TD
    A["Internet"] --> B["Balanceador global com Cloud Armor (WAF e DDoS)"]
    B --> C["Backends em sub-redes privadas (sem IP externo)"]
    C --> D["Dados: Cloud SQL (IP privado) e serviços gerenciados por Private Service Connect"]
    E["Shared VPC: projeto host de rede com sub-redes compartilhadas com projetos de serviço"] -.-> C
    F["Políticas de firewall hierárquicas e de rede (com tags)"] -.-> C
    G["VPC Service Controls: perímetro ao redor de projetos e serviços de dados"] -.-> D
    H["Cloud NAT e Cloud NGFW para saída e inspeção"] -.-> C
    I["Logs de fluxo da VPC, de firewall, de DNS e do balanceador centralizados"] -.-> C
```

| Elemento | Função de segurança |
|---|---|
| VPC global | A rede é global, com sub-redes regionais; evitar a **rede padrão** (`compute.skipDefaultNetworkCreation`) |
| **Shared VPC** | Projeto host de rede gerenciado pela equipe de rede; projetos de serviço usam sub-redes sem controlar a rede |
| Sub-redes privadas | Cargas sem IP externo; **Private Google Access** para chamar APIs Google sem a internet |
| **Cloud NAT** | Saída para a internet sem IP externo nas cargas |
| Hub e spokes | VPCs conectadas por peering, NCC ou VPN, com inspeção central quando necessário |
| Acesso híbrido | Cloud VPN e **Cloud Interconnect** (com **MACsec** para criptografia da camada 2, conforme o requisito) |

## 2. Firewall

| Controle | Descrição |
|---|---|
| **Políticas de firewall hierárquicas** | Aplicadas na organização ou em pastas, herdadas: regras de proteção globais (por exemplo, negar SSH e RDP da internet) |
| **Políticas de firewall de rede** | Regras por VPC, com suporte a **tags seguras** (tags de recursos), FQDN, geolocalização e grupos de endereços |
| Regras de VPC (legado) | Regras por tags de rede ou contas de serviço de origem e destino |
| Regra implícita | Entrada negada e saída permitida por padrão: **restringir a saída** em cargas críticas |
| **Cloud NGFW** (Enterprise) | Inspeção com sistema de prevenção de intrusões (IPS) e inspeção de TLS, quando necessário |
| Registro de regras | **Firewall Rules Logging** para as regras relevantes, com envio ao Logging |
| Firewall Insights | Regras não usadas, sobrepostas e permissivas demais |
| Portas de administração | **Nunca** abertas à internet; usar IAP |

```bash
# Regras de entrada abertas para a internet (0.0.0.0/0) e habilitadas — somente leitura
gcloud compute firewall-rules list \
  --filter="direction=INGRESS AND disabled=false AND sourceRanges:0.0.0.0/0" \
  --format="table(name, network.basename(), allowed[].map().firewall_rule().list(), targetTags.list())"

# Sub-redes: acesso privado a APIs Google e registros de fluxo — somente leitura
gcloud compute networks subnets list --format="table(name, region.basename(), ipCidrRange, privateIpGoogleAccess, logConfig.enable)"
```

## 3. Acesso privado a serviços Google

| Recurso | Descrição | Segurança |
|---|---|---|
| **Private Google Access** | Cargas sem IP externo acessam APIs Google por endereços internos | Reduz a exposição |
| **Private Service Connect** | Endpoints privados para APIs Google e para serviços publicados por terceiros ou por outros projetos | Tráfego privado e controle do consumidor |
| Acesso privado a serviços (peering) | Para serviços gerenciados como Cloud SQL com IP privado | Sem IP público |
| Domínios restritos | `restricted.googleapis.com` e `private.googleapis.com` com **VPC Service Controls** | Impedem acesso a serviços fora do perímetro |

## 4. VPC Service Controls

O **VPC Service Controls** cria **perímetros de serviço** ao redor de projetos e de APIs Google (por exemplo, Cloud Storage, BigQuery e KMS), para **reduzir o risco de exfiltração de dados** mesmo com credenciais válidas.

| Conceito | Descrição |
|---|---|
| Perímetro de serviço | Conjunto de projetos e de serviços protegidos; chamadas **entre** o interior e o exterior são bloqueadas, salvo regras |
| **Níveis de acesso** (Access Context Manager) | Condições de identidade, de rede e de dispositivo para permitir acesso a partir de fora do perímetro |
| **Regras de entrada e de saída** (*ingress e egress*) | Exceções controladas para identidades, projetos e serviços específicos |
| **Modo de teste (dry run)** | Registra as violações **sem bloquear**, para ajustar o perímetro antes de impor |
| Pontes entre perímetros | Compartilhamento controlado entre perímetros |
| Registros | Violações registradas nos logs de auditoria de política negada (`cloudaudit.googleapis.com/policy`) |
| Limitações | Nem todos os serviços e funções são suportados do mesmo modo: confirmar a cobertura e os efeitos em integrações (pipelines, ferramentas de terceiros e acesso de administradores) |

**Boas práticas:** começar com os projetos de dados críticos; usar o **modo de teste** por semanas; documentar e revisar as regras de entrada e de saída; incluir os projetos de registros e de segurança com cuidado; e considerar o acesso dos pipelines e das contas de resposta.

```bash
# Perímetros e seu estado (aplicado ou em modo de teste) — somente leitura
gcloud access-context-manager perimeters list --policy=POLICY_ID \
  --format="table(name, title, status.resources.len(), status.restrictedServices.len(), useExplicitDryRunSpec)"
```

## 5. Aplicações públicas: balanceadores, Cloud Armor e IAP

| Serviço | Função | Boas práticas |
|---|---|---|
| Balanceadores de carga globais e regionais | Terminação de TLS, distribuição e integração com Cloud Armor | Certificados gerenciados, TLS moderno, backends privados; restringir origens |
| **Cloud Armor** | WAF e proteção contra DDoS na borda | Regras predefinidas (OWASP), regras personalizadas, **limitação de taxa**, **Adaptive Protection** (detecção de DDoS por aprendizado), listas de IP e geolocalização; começar em modo de **prévia** e passar para bloqueio |
| **Identity-Aware Proxy (IAP)** | Acesso a aplicações web e a VMs por identidade e contexto, **sem VPN e sem IP externo** | Exigir IAP para aplicações internas; **encaminhamento TCP do IAP** para SSH e RDP sem portas abertas |
| Cloud CDN | Entrega global | Origem protegida; cabeçalhos de segurança |
| Cloud Run e funções | Entrada configurável (interna, via balanceador ou pública) | Preferir entrada **interna e via balanceador** com Cloud Armor (arquivo 6) |
| Registros | Logs do balanceador e do Cloud Armor | Detecção e ajuste |

## 6. DNS e visibilidade

| Fonte | Uso |
|---|---|
| **Logs de fluxo da VPC** | Metadados de tráfego por sub-rede; habilitar nas redes críticas, com amostragem adequada |
| **Cloud DNS** | Zonas privadas, **DNSSEC**, **registros de consultas** e **políticas de resposta** (bloqueio de domínios) |
| Logs de firewall, de NAT, de balanceador e de Cloud Armor | Detecção, ajuste e investigação |
| **Packet Mirroring** | Captura de tráfego para inspeção e forense (pasta 23, arquivo 3) |
| **Network Intelligence Center** | Testes de conectividade, topologia, análise de firewall e de desempenho |
| Security Command Center | Achados de rede (por exemplo, portas abertas e sub-redes sem logs) |

## 7. Exemplo prático: reestruturação da rede de uma plataforma

| Item | Antes | Depois |
|---|---|---|
| Topologia | Redes padrão por projeto, com regras amplas | Shared VPC com sub-redes por ambiente e políticas de firewall hierárquicas |
| Administração | SSH e RDP abertos a faixas amplas | Fechados; IAP com encaminhamento TCP, OS Login e MFA |
| Dados | 14 bancos com IP público; tráfego a APIs pela internet | IP privado; Private Google Access e Private Service Connect |
| Exfiltração | Sem controles contra uso indevido de credenciais | VPC Service Controls (em modo de teste por 6 semanas, depois impostos) nos projetos de dados |
| Aplicações públicas | Expostas diretamente | Balanceador com Cloud Armor (regras OWASP e limitação de taxa); backends privados |
| Saída | Livre | Cloud NAT e política de FQDN; Cloud NGFW nas cargas críticas |
| Visibilidade | Logs de fluxo parciais | 100% das redes críticas com logs e alertas |
| Resultado | Superfície de exposição reduzida em 88%; em um teste de intrusão, credenciais comprometidas não permitiram copiar dados para fora do perímetro | |

## 8. Casos de uso corporativos

- Arquitetura de rede de referência (Shared VPC e inspeção) implantada por IaC.
- Estratégia de perímetros com VPC Service Controls por classificação de dados.
- Padrão de acesso administrativo por IAP e OS Login.

## 9. Normas e frameworks relevantes

- CIS Google Cloud Platform Foundation Benchmark (rede); Architecture Framework (Segurança de rede)
- NIST SP 800-53 Rev. 5 (SC-7, SC-8 e AC-4); NIST SP 800-207; ISO/IEC 27002:2022 (8.20 a 8.22); PCI DSS v4.0.1 (requisitos 1 e 6.4)
- Pasta 08 deste repositório (segurança de rede em nuvem)

## 10. Checklist operacional: rede no Google Cloud

- [ ] Sem rede padrão; Shared VPC com sub-redes por ambiente; políticas de firewall hierárquicas e de rede
- [ ] Nenhuma porta de administração aberta à internet; regras amplas detectadas e corrigidas; acesso por IAP e OS Login
- [ ] Cargas sem IP externo, com Private Google Access, Cloud NAT e controle de saída
- [ ] Private Service Connect e IP privado para serviços gerenciados
- [ ] VPC Service Controls nos projetos de dados críticos, com modo de teste, regras documentadas e revisão
- [ ] Cloud Armor em aplicações públicas, com backends protegidos
- [ ] Logs de fluxo, de firewall, de DNS e de balanceador centralizados, com alertas
- [ ] Revisão trimestral de regras, perímetros e topologia

## 11. Referências

- Google Cloud. VPC; Firewall policies; VPC Service Controls; Private Service Connect; Cloud Armor; Identity-Aware Proxy (documentação vigente).
- Pastas 07, 08 e 17 deste repositório.
