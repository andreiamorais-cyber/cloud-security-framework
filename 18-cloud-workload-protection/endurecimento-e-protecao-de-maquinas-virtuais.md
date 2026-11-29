# Endurecimento e Proteção de Máquinas Virtuais

> **Objetivo pedagógico:** endurecer e proteger máquinas virtuais em nuvem: construir **imagens padronizadas** a partir de benchmarks (CIS e STIG), reduzir a superfície (serviços e pacotes), proteger o acesso administrativo (sessões gerenciadas em vez de SSH aberto), exigir sessão no serviço de metadados, usar inicialização confiável e criptografia de discos, configurar auditoria e registros, verificar a conformidade com ferramentas de auditoria e conhecer as proteções nativas dos provedores.

> **Segurança:** os comandos abaixo são de leitura, com identificadores fictícios. Alterações de configuração devem ser testadas em laboratório e aplicadas pela infraestrutura como código.

## 1. Estratégia: imagens padronizadas e imutáveis

| Princípio | Prática |
|---|---|
| Construir uma vez, implantar muitas | Imagem endurecida, versionada e assinada, usada por todos os modelos de lançamento |
| Substituir em vez de corrigir | Atualizar a imagem e reimplantar; evitar alterações manuais (pasta 15, arquivo 5) |
| Mínima por desenho | Apenas o necessário para a função; sem compiladores, sem ferramentas de rede e sem serviços não usados |
| Baseada em benchmark | CIS Benchmarks (perfis de nível 1 e 2), DISA STIGs e guias do fornecedor do sistema operacional |
| Verificada na construção | Varredura de vulnerabilidades, verificação de benchmark e SBOM antes da publicação |
| Gerenciada como produto | Responsável, calendário de atualizações e política de retirada de imagens antigas |

```mermaid
flowchart LR
    A["Imagem-base do fornecedor"] --> B["Construção automatizada (Packer ou EC2 Image Builder): endurecimento e instalação de agentes"]
    B --> C["Verificação: benchmark CIS, varredura de vulnerabilidades e SBOM"]
    C --> D{"Aprovada?"}
    D -- "Não" --> E["Corrigir a receita e reconstruir"]
    D -- "Sim" --> F["Assinar e publicar no catálogo de imagens aprovadas"]
    F --> G["Modelos de lançamento e grupos de escalabilidade usam apenas imagens do catálogo"]
    G --> H["Reconstrução periódica e retirada das versões antigas"]
```

As organizações costumam usar também **imagens endurecidas fornecidas por terceiros** (por exemplo, imagens baseadas em CIS disponíveis nos marketplaces dos provedores). Avalie a procedência, a atualização e o suporte, e mantenha a verificação própria.

## 2. Endurecimento do sistema operacional

| Domínio | Controles (exemplos) |
|---|---|
| Serviços e pacotes | Remover serviços e pacotes não usados; desabilitar protocolos legados |
| Contas e autenticação | Sem senhas padrão; sem login de administrador direto; autenticação por chaves ou por identidade federada; bloqueio por tentativas |
| Acesso remoto | Acesso por sessão gerenciada ou por bastião, com registro; SSH/RDP fechados à internet (pasta 08) |
| Rede do host | Firewall local com negação por padrão; apenas as portas necessárias |
| Sistema de arquivos | Partições separadas e opções restritivas, quando aplicável; permissões mínimas |
| Registros e auditoria | Auditoria do sistema e envio centralizado dos registros (pasta 13) |
| Tempo | Sincronização confiável |
| Kernel e memória | Parâmetros de endurecimento do kernel; proteção de memória |
| Controle de acesso obrigatório | SELinux ou AppArmor habilitados em Linux |
| Atualizações | Patches de segurança regulares e reconstrução da imagem |
| Criptografia | Discos criptografados; TLS para comunicações; chaves gerenciadas (pasta 10) |
| Agentes | Agente de detecção, de inventário e de gestão instalados e protegidos contra remoção |

### Exemplo de configuração de endurecimento do SSH (Linux)

```
# /etc/ssh/sshd_config (trecho ilustrativo)
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
X11Forwarding no
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
AllowUsers deploy
```

Em nuvem, **prefira não abrir a porta de SSH à internet**: use sessões gerenciadas (veja o item 4) e mantenha o SSH apenas como alternativa controlada.

### Exemplo de regras de auditoria do sistema (Linux, auditd)

```
# /etc/audit/rules.d/cargas.rules (trecho ilustrativo)
-w /etc/passwd -p wa -k identidade
-w /etc/shadow -p wa -k identidade
-w /etc/sudoers -p wa -k privilegios
-w /etc/ssh/sshd_config -p wa -k configuracao
-a always,exit -F arch=b64 -S execve -k execucao
```

A regra de `execve` gera volume alto de registros: aplique a cargas críticas, filtre por usuários e envie para um coletor com capacidade adequada.

## 3. Verificação de conformidade do host

| Ferramenta | Descrição | Uso |
|---|---|---|
| OpenSCAP | Avaliação com perfis SCAP (benchmarks e STIGs) | Verificação automatizada na construção da imagem e em execução |
| Lynis | Auditoria de endurecimento para Linux e Unix | Revisão rápida e geração de recomendações |
| CIS-CAT e ferramentas de fornecedores | Avaliação contra os benchmarks CIS | Evidências de conformidade |
| Serviços dos provedores | Avaliações de configuração de máquinas (por exemplo, políticas de configuração de convidado do Azure e VM Manager do Google Cloud) | Avaliação contínua |

```bash
# Auditoria de endurecimento com Lynis (somente leitura; execute no host autorizado)
sudo lynis audit system --quick

# Avaliação com OpenSCAP contra um perfil do guia de segurança (confirme o arquivo de conteúdo e o perfil da sua distribuição)
sudo oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_cis \
  --results resultado.xml --report relatorio.html /usr/share/xml/scap/ssg/content/ssg-ubuntu2204-ds.xml
```

## 4. Acesso administrativo seguro

| Provedor | Mecanismo recomendado | Observação |
|---|---|---|
| AWS | AWS Systems Manager Session Manager (sem porta de entrada aberta, com registro das sessões) | Registro em armazenamento e em logs; controle por IAM |
| Azure | Azure Bastion e acesso just-in-time a máquinas virtuais (Defender for Cloud) | Portas abertas somente por tempo limitado e com aprovação |
| Google Cloud | Identity-Aware Proxy (encaminhamento TCP) e OS Login | Acesso por identidade e por IAM, sem chaves compartilhadas |

Práticas: **MFA** para administradores, acesso temporário com aprovação e registro (pasta 06, arquivo 4), contas de emergência protegidas e **proibição de chaves SSH compartilhadas**.

## 5. Serviço de metadados e identidade da instância

| Risco | Controle |
|---|---|
| Roubo de credenciais da instância por SSRF ao serviço de metadados | **Exigir sessão** no serviço de metadados (AWS IMDSv2, com tokens); limitar o número de saltos de rede; validar entradas das aplicações |
| Papel da instância com permissões amplas | Privilégio mínimo; uma identidade por função de carga |
| Contêineres em instâncias acessando as credenciais do nó | Restringir o acesso ao serviço de metadados dos contêineres (limite de saltos e políticas de rede) e usar identidade por pod |

```bash
# AWS: instâncias que ainda NÃO exigem tokens de sessão no serviço de metadados (IMDSv1 permitido) — somente leitura
aws ec2 describe-instances \
  --query "Reservations[].Instances[?MetadataOptions.HttpTokens!='required'].[InstanceId,MetadataOptions.HttpTokens]" --output table

# AWS: criptografia de volumes por padrão na região e perfis de identidade associados às instâncias (somente leitura)
aws ec2 get-ebs-encryption-by-default
aws ec2 describe-instances --query "Reservations[].Instances[].[InstanceId,IamInstanceProfile.Arn]" --output table
```

## 6. Inicialização confiável e criptografia

| Provedor | Recurso | Função |
|---|---|---|
| AWS | Sistema Nitro, UEFI Secure Boot e TPM virtual em imagens compatíveis; criptografia de EBS | Integridade de inicialização e dados em repouso |
| Azure | Inicialização confiável (Trusted Launch: Secure Boot, vTPM e monitoramento de integridade); criptografia de discos | Proteção contra rootkits e adulteração de boot |
| Google Cloud | VMs protegidas (Shielded VM: Secure Boot, vTPM e monitoramento de integridade); VMs confidenciais (Confidential VMs) | Integridade de boot e proteção de dados em uso |

```bash
# Azure: tipo de segurança das máquinas virtuais (Trusted Launch ou padrão) — somente leitura
az vm list --query "[].{nome:name, seguranca:securityProfile.securityType}" --output table

# Google Cloud: configuração de VM protegida das instâncias — somente leitura
gcloud compute instances list \
  --format="table(name,shieldedInstanceConfig.enableSecureBoot,shieldedInstanceConfig.enableVtpm,shieldedInstanceConfig.enableIntegrityMonitoring)"
```

## 7. Proteção contra malware e detecção no host

| Capacidade | Descrição |
|---|---|
| Agente de detecção e resposta em endpoints e servidores | Detecção por comportamento, isolamento e coleta de evidências (arquivo 3) |
| Varredura de malware sem agentes | Análise de volumes por instantâneos (por exemplo, a proteção contra malware do GuardDuty para volumes de instâncias e recursos equivalentes) |
| Monitoramento de integridade de arquivos | Alteração de arquivos críticos (arquivo 5) |
| Proteção contra execução não autorizada | Lista de permissão de aplicações (arquivo 5) |

## 8. Exemplo prático: padronização de imagens de uma organização

| Etapa | Ação | Resultado |
|---|---|---|
| Situação inicial | 21 imagens diferentes em uso; 40% das instâncias com SSH aberto à internet; IMDSv1 em 58% das instâncias |
| Imagem padrão | Duas imagens endurecidas (Linux e Windows), construídas por pipeline, com benchmark CIS nível 1, agentes e auditoria | Pontuação média de benchmark de 71% para 96% |
| Acesso | Sessões gerenciadas; regras de SSH e RDP à internet removidas por política | 0% com porta de administração aberta |
| Metadados | Sessão obrigatória por padrão no modelo de lançamento; migração das aplicações que dependiam de IMDSv1 | 99% com IMDSv2; exceções documentadas |
| Ciclo de vida | Reconstrução mensal, assinatura e retirada de imagens com mais de 60 dias | Idade mediana de imagens de 140 para 18 dias |
| Resultado | Redução de 74% nas vulnerabilidades por instância e eliminação das portas de administração expostas | |

## 9. Casos de uso corporativos

- Catálogo de imagens aprovadas, com benchmark, varredura, SBOM e assinatura.
- Política que impede o lançamento de instâncias com imagens fora do catálogo.
- Acesso administrativo exclusivo por sessões gerenciadas, com registro e aprovação.

## 10. Normas e frameworks relevantes

- CIS Benchmarks (Linux, Windows e provedores); DISA STIGs; NIST SP 800-123; NIST SP 800-70 (National Checklist Program); NIST SP 800-53 Rev. 5 (CM-6, CM-7, AC-17 e SI-7)
- ISO/IEC 27002:2022 (8.9, 8.18 e 8.19, uso de programas utilitários e instalação de software); CIS Controls v8.1 (controles 4 e 5)
- CSA CCM v4 (IVS); documentação de Nitro, Trusted Launch e Shielded VM

## 11. Checklist operacional: máquinas virtuais

- [ ] Catálogo de imagens endurecidas, baseadas em benchmark, versionadas, assinadas e atualizadas regularmente
- [ ] Lançamento restrito a imagens aprovadas; imagens antigas retiradas
- [ ] Serviços e pacotes desnecessários removidos; firewall local com negação por padrão
- [ ] Acesso administrativo por sessão gerenciada ou bastião, com MFA, aprovação e registro; sem SSH ou RDP expostos à internet
- [ ] Sessão obrigatória no serviço de metadados e papéis de instância com privilégio mínimo
- [ ] Inicialização confiável e criptografia de discos habilitadas
- [ ] Auditoria do sistema e registros enviados a um destino central
- [ ] Agente de detecção instalado, protegido e com cobertura medida
- [ ] Verificação de conformidade do host (OpenSCAP, Lynis ou equivalente) na construção e em execução
- [ ] Revisão trimestral da imagem padrão

## 12. Referências

- CIS. CIS Benchmarks e CIS Hardened Images.
- DISA. Security Technical Implementation Guides (STIGs).
- OpenSCAP (open-scap.org) e Lynis (cisofy.com/lynis) (documentação).
- Documentação de AWS Systems Manager Session Manager, Azure Bastion e Google Cloud Identity-Aware Proxy (versões vigentes).
- Pastas 06, 08, 10 e 15 deste repositório.
