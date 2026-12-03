# Computação, Contêineres e PaaS no Azure

> **Objetivo pedagógico:** proteger as cargas no Azure: **máquinas virtuais** (Trusted Launch, criptografia no host, atualização gerenciada, acesso pelo Entra ID, Defender for Servers e extensões), **AKS** (integração com o Entra ID, cluster privado, Azure Policy, Defender for Containers e identidades de carga), **Azure Container Registry** (acesso privado, assinatura e varredura), **App Service e Functions** (identidade gerenciada, restrições de acesso, HTTPS e desabilitação de autenticação básica) e **Container Apps**; e verificar as configurações com comandos de leitura.

> **Nota:** os detalhes gerais de cada tipo de carga estão nas pastas 18, 19 e 20; este arquivo trata do **que é específico do Azure**. Os comandos são de leitura, com identificadores fictícios.

## 1. Máquinas virtuais

| Controle | Prática no Azure |
|---|---|
| Imagens | Imagens endurecidas e aprovadas (Azure Compute Gallery), construídas por pipeline (Azure Image Builder ou Packer), com benchmark (pasta 18, arquivo 2) |
| **Trusted Launch** | Inicialização segura (Secure Boot), vTPM e monitoramento de integridade; **padrão recomendado** para novas VMs compatíveis |
| Máquinas virtuais confidenciais | Computação confidencial para dados em uso, quando exigido |
| Criptografia | Criptografia do lado do servidor (padrão); **criptografia no host** para incluir discos temporários e caches; chaves do cliente quando exigido (arquivo 4) |
| Acesso administrativo | **Azure Bastion**, acesso just-in-time e **login pelo Entra ID** com MFA e RBAC (funções *Virtual Machine Administrator Login* e *User Login*); sem IP público e sem senhas locais compartilhadas |
| Identidade | **Identidade gerenciada** para acesso a Key Vault, armazenamento e outros serviços, com privilégio mínimo |
| Metadados | O serviço de metadados de instância (IMDS) exige o cabeçalho `Metadata:true` e não aceita redirecionamentos, mas continua sendo um alvo de SSRF: validar entradas e restringir o acesso de contêineres (pasta 18, arquivo 6) |
| Atualizações | **Azure Update Manager** (avaliação e implantação periódicas de atualizações de VMs e de servidores com Azure Arc); preferência por **reconstrução** da imagem (pasta 15, arquivo 5) |
| Proteção em execução | **Defender for Servers** (Plano 1 ou 2): detecção de ameaças, integração com o Defender para Endpoint, gestão de vulnerabilidades, acesso just-in-time e monitoramento de integridade de arquivos (confirme o que cada plano inclui) |
| Configuração de convidado | Políticas de **configuração de convidado** (Azure Policy) para verificar configurações do sistema operacional |
| Extensões | Controle de quais extensões podem ser instaladas (política); extensões de agentes de monitoramento (Azure Monitor Agent) |
| Servidores fora do Azure | **Azure Arc** estende governança e segurança a servidores locais e de outras nuvens |
| Instantâneos e backups | Azure Backup; instantâneos protegidos (pasta 23, arquivo 3) |

```bash
# Tipo de segurança (Trusted Launch), identidade e IPs públicos das VMs — somente leitura
az vm list --query "[].{nome:name, grupo:resourceGroup, seguranca:securityProfile.securityType, identidade:identity.type, secureBoot:securityProfile.uefiSettings.secureBootEnabled, vtpm:securityProfile.uefiSettings.vTpmEnabled}" --output table

# Extensões instaladas em uma VM — somente leitura
az vm extension list --resource-group rg-pagamentos --vm-name vm-api-01 --query "[].{nome:name, publicador:publisher, versao:typeHandlerVersion}" --output table

# Criptografia no host e tipo de disco — somente leitura
az vm show --resource-group rg-pagamentos --name vm-api-01 --query "{criptografiaNoHost:securityProfile.encryptionAtHost, discoOS:storageProfile.osDisk.managedDisk.securityProfile}"
```

## 2. Azure Kubernetes Service (AKS)

Os controles gerais de Kubernetes estão na pasta 20. No AKS:

| Controle | Prática |
|---|---|
| Identidade e acesso | **Integração gerenciada com o Microsoft Entra ID** e **Azure RBAC para Kubernetes** (ou RBAC do Kubernetes), com grupos do Entra; desabilitar contas locais |
| Cluster privado | Servidor de API com endpoint privado, ou intervalos de IP autorizados; acesso por VPN e bastião |
| Identidade das cargas | **Microsoft Entra Workload ID** (federação com contas de serviço do Kubernetes), sem segredos; evitar a identidade do nó para cargas |
| Rede | Plugin de rede com suporte a políticas (Azure CNI com Network Policy, Calico ou Cilium); NSG nas sub-redes; saída pelo firewall do hub |
| Admissão e políticas | **Azure Policy para Kubernetes** (baseado no Gatekeeper) com a iniciativa de padrões de pods; Pod Security (pasta 20, arquivo 4) |
| Proteção de cargas | **Defender for Containers** (varredura de imagens, avaliação de vulnerabilidades no cluster, detecção de ameaças em tempo de execução e recomendações de configuração) |
| Nós | Imagens de nós gerenciadas e atualizadas; atualização automática de nós e de versões do cluster; **Azure Linux** ou outros sistemas otimizados; sem SSH direto |
| Segredos | Provedor do **Key Vault para o driver CSI de segredos**, com identidade de carga; criptografia de Secrets com chaves do cliente (KMS) |
| Registros | Registros de auditoria do plano de controle (`kube-audit` e `kube-audit-admin`) enviados ao Log Analytics; Container Insights (pasta 20, arquivo 7) |
| Versões | Manter dentro do suporte; canais de atualização; acompanhar o calendário |

```bash
# AKS: cluster privado, RBAC, integração com o Entra, rede, identidade de carga e versão — somente leitura
az aks show --resource-group rg-plataforma --name aks-prod --query "{versao:kubernetesVersion, privado:apiServerAccessProfile.enablePrivateCluster, intervalos:apiServerAccessProfile.authorizedIpRanges, rbac:enableRbac, entra:aadProfile.managed, azureRbac:aadProfile.enableAzureRbac, contasLocaisDesabilitadas:disableLocalAccounts, plugin:networkProfile.networkPlugin, politicaRede:networkProfile.networkPolicy, workloadId:securityProfile.workloadIdentity.enabled, oidc:oidcIssuerProfile.enabled}"
```

## 3. Azure Container Registry (ACR)

| Controle | Prática |
|---|---|
| Autenticação | Identidades do Entra (identidades gerenciadas dos clusters e entidades de serviço federadas); **usuário administrador desabilitado** |
| Rede | **Ponto de extremidade privado** e desabilitação do acesso público (SKU Premium); regras de firewall |
| Imutabilidade e retenção | Bloqueio de etiquetas (atributos `write-enabled` e `delete-enabled` por imagem), políticas de retenção e de limpeza |
| Varredura | Defender for Containers (varredura de vulnerabilidades ao publicar e continuamente) |
| Assinatura | Assinatura de imagens com Notation ou cosign e verificação na admissão (pasta 19, arquivo 3); a confiança de conteúdo do Docker (*content trust*) está em descontinuação: prefira as soluções atuais |
| Replicação geográfica | Conforme a residência de dados |
| Registros | Configurações de diagnóstico para eventos de login e de repositório |
| Cache e espelhamento | Regras de cache para imagens públicas, com aprovação e varredura |

```bash
# Registros de contêineres: usuário admin, acesso à rede pública e SKU — somente leitura
az acr list --query "[].{nome:name, grupo:resourceGroup, sku:sku.name, adminHabilitado:adminUserEnabled, redePublica:publicNetworkAccess}" --output table
```

## 4. App Service e Azure Functions

| Controle | Prática |
|---|---|
| HTTPS e TLS | `httpsOnly = true`; TLS mínimo 1.2 ou superior; certificados gerenciados |
| Identidade gerenciada | Acesso a Key Vault, armazenamento e bancos sem segredos; referências ao Key Vault nas configurações do aplicativo |
| Autenticação integrada | Autenticação do App Service (Easy Auth) com o Entra ID, para exigir login antes de qualquer acesso |
| Restrições de acesso | Restringir a origem de tráfego (por exemplo, apenas Front Door, Application Gateway ou redes privadas) |
| Acesso privado | **Pontos de extremidade privados** para entrada e **integração com a rede virtual** para saída; desabilitar acesso público quando possível |
| Credenciais de publicação | **Desabilitar a autenticação básica** (FTP e SCM) e usar implantação por pipeline com identidade federada |
| FTPS e depuração remota | FTP desabilitado ou somente FTPS; depuração remota desabilitada em produção |
| Funções (Azure Functions) | Chaves de função não devem ser o único controle: use autenticação do Entra e restrições; um papel mínimo por função (pasta 18, arquivo 4) |
| Slots de implantação | Ambientes de preparação isolados, com configurações separadas |
| Proteção | Defender for App Service (detecção de ameaças e de configurações) |
| Registros | Registros de aplicação, de HTTP e de auditoria em Log Analytics |
| Versões de runtime | Versões suportadas; migrar antes do fim do suporte (pasta 15, arquivo 5) |

```bash
# App Services: HTTPS, TLS mínimo, FTPS, identidade e acesso público — somente leitura
az webapp list --query "[].{nome:name, grupo:resourceGroup, httpsApenas:httpsOnly, tlsMinimo:siteConfig.minTlsVersion, ftps:siteConfig.ftpsState, identidade:identity.type, redePublica:publicNetworkAccess}" --output table

# Aplicativos de função: identidade e HTTPS — somente leitura
az functionapp list --query "[].{nome:name, grupo:resourceGroup, httpsApenas:httpsOnly, identidade:identity.type}" --output table
```

## 5. Azure Container Apps e Container Instances

| Controle | Prática |
|---|---|
| Ambientes | Ambientes de Container Apps em **VNet** com entrada interna quando adequado; ponto de extremidade privado |
| Identidade | Identidades gerenciadas; segredos referenciando o Key Vault |
| Entrada e autenticação | Autenticação integrada com o Entra ID; restrições de IP; HTTPS |
| Imagens | Registros privados com identidade gerenciada; imagens mínimas e assinadas |
| Isolamento | Isolamento por hipervisor para Container Instances; consumo gerenciado do plano de controle |
| Registros | Envio ao Log Analytics |
| Execução | Usuário sem privilégios e sistema de arquivos somente leitura, nas imagens (pasta 19) |

## 6. Outras cargas

| Serviço | Pontos de atenção |
|---|---|
| Azure Virtual Desktop | Acesso condicional, MFA, dispositivos em conformidade, isolamento de redes e proteção de dados |
| Azure Batch e HPC | Identidades gerenciadas, redes privadas, imagens aprovadas |
| Azure Machine Learning e serviços de IA | Redes privadas, identidades gerenciadas, acesso a dados com privilégio mínimo e registros (pasta 17, arquivo 6) |
| Azure Logic Apps e Power Platform | Conectores e identidades: governança de conexões, DLP de conectores, segredos em cofre |

## 7. Exemplo prático: padrão de cargas de uma plataforma de pagamentos

| Carga | Controles aplicados |
|---|---|
| VMs legadas de conciliação | Trusted Launch (onde suportado), criptografia no host, Bastion, login pelo Entra ID, Update Manager, Defender for Servers Plano 2, configuração de convidado |
| AKS de produção | Cluster privado, Entra ID com Azure RBAC, Workload ID, Azure Policy (Pod Security restrito e registros aprovados), Defender for Containers, nós otimizados com atualização automática, Key Vault CSI |
| ACR | Ponto de extremidade privado, administrador desabilitado, assinatura e verificação na admissão, varredura contínua |
| App Service de portal | Entrada por Front Door com WAF, restrição de acesso à origem, identidade gerenciada, autenticação básica desabilitada, TLS 1.2 |
| Functions de geração de PDF | Identidade por função com acesso ao prefixo de armazenamento; ponto de extremidade privado; sem chaves de função expostas |
| Resultado | 100% das cargas críticas com detecção em execução; nenhuma carga de produção com IP público de administração; pontuação segura de cargas de 61% para 91% | |

## 8. Casos de uso corporativos

- Padrão de segurança por tipo de carga (VM, AKS, PaaS e contêineres sem servidor), implantado por módulos de IaC.
- Políticas de Azure Policy para VMs, AKS e App Service, com iniciativas por criticidade.
- Integração do Defender for Cloud às cargas, com roteamento de recomendações aos donos.

## 9. Normas e frameworks relevantes

- Microsoft Cloud Security Benchmark (Segurança de postura e vulnerabilidades, Segurança de endpoints, Segurança de DevOps); CIS Microsoft Azure Foundations Benchmark; CIS Kubernetes Benchmark (AKS)
- NIST SP 800-190; NIST SP 800-53 Rev. 5 (CM, SI e SC); ISO/IEC 27002:2022 (8.7, 8.9 e 8.19)
- Pastas 15, 18, 19 e 20 deste repositório

## 10. Checklist operacional: computação, contêineres e PaaS no Azure

- [ ] VMs: imagens aprovadas, Trusted Launch, criptografia no host, Bastion e login pelo Entra ID, identidade gerenciada, Update Manager e Defender for Servers
- [ ] AKS: Entra ID com Azure RBAC, cluster privado, Workload ID, Azure Policy, Defender for Containers, nós atualizados e Key Vault CSI
- [ ] ACR: acesso privado, administrador desabilitado, assinatura e varredura, retenção e imutabilidade
- [ ] App Service e Functions: HTTPS e TLS 1.2, identidade gerenciada, autenticação do Entra, restrições de acesso, acesso privado, autenticação básica desabilitada e runtimes suportados
- [ ] Container Apps e demais cargas com identidades gerenciadas, redes privadas e imagens verificadas
- [ ] Políticas de Azure Policy que impõem os padrões; verificações de configuração periódicas
- [ ] Revisão trimestral dos padrões de cargas

## 11. Referências

- Microsoft. Azure Virtual Machines security; Azure Kubernetes Service security; Azure Container Registry; Azure App Service e Functions security; Azure Container Apps (documentação vigente).
- Microsoft. Defender for Servers e Defender for Containers (documentação).
- Pastas 15, 18, 19, 20 e 21 deste repositório.
