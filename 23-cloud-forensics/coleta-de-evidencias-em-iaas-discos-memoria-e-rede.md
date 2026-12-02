# Coleta de Evidências em IaaS: Discos, Memória e Rede

> **Objetivo pedagógico:** coletar evidências de **máquinas virtuais em nuvem** com método: decidir entre coleta **ao vivo** e **pós-morte**, respeitar a **ordem de volatilidade**, criar **instantâneos de discos** e transferi-los à conta forense (com atenção à criptografia), capturar **memória** com ferramentas confiáveis (documentando a alteração do estado), preservar **metadados, saída de console e dados de inicialização**, coletar **tráfego de rede**, e registrar cada passo com resumo e custódia.

> **Segurança e autorização:** execute estas ações **apenas em ativos próprios ou autorizados**, no contexto de uma investigação aprovada (pasta 22). Os comandos marcados **alteram o estado** (criam recursos, executam ferramentas em sistemas ativos). Use **laboratório** para treino. Os identificadores são fictícios.

## 1. Decisões iniciais

| Decisão | Considerações |
|---|---|
| Coleta ao vivo versus pós-morte | A coleta **ao vivo** (memória, processos e conexões) captura o que se perde ao desligar, mas **altera o estado**; a **pós-morte** (instantâneo de disco) é menos intrusiva, mas perde a volatilidade |
| Contenção antes ou depois | Isolar a rede **sem desligar** a máquina é geralmente preferível: preserva a memória e interrompe o dano (pasta 22, arquivo 4) |
| Prioridades | Dano em andamento exige contenção imediata; capture o que for possível sem atrasar |
| Autorização e privacidade | Verifique a autoridade para a coleta e o tratamento de dados pessoais |
| Impacto no serviço | Instantâneos normalmente não afetam a instância; ferramentas de memória consomem recursos |
| Recursos disponíveis | Acessos de forense, agentes e ferramentas pré-aprovadas (arquivo 2) |

```mermaid
flowchart TD
    A["Instância suspeita identificada"] --> B["Isolar a rede (sem desligar) e registrar o estado"]
    B --> C{"Memória e estado em execução são relevantes?"}
    C -- "Sim" --> D["Coleta ao vivo: memória, processos e conexões, com ferramentas confiáveis (item 3)"]
    C -- "Não" --> E["Seguir para a coleta de discos"]
    D --> E
    E --> F["Metadados, saída de console, dados de inicialização e configuração (item 4)"]
    F --> G["Instantâneos de todos os volumes (item 2)"]
    G --> H["Copiar à conta forense, recriptografar e calcular resumos"]
    H --> I["Registrar a custódia; só então decidir sobre desligar ou substituir a instância"]
```

## 2. Instantâneos de discos

O instantâneo captura o estado do volume em um ponto no tempo. É a **evidência de disco** mais comum em nuvem.

| Provedor | Recurso |
|---|---|
| AWS | Instantâneos de volumes EBS; imagens de máquina (AMI) |
| Azure | Instantâneos de discos gerenciados |
| Google Cloud | Instantâneos de discos persistentes |

```bash
# AWS — ALTERA o estado (cria recursos): instantâneo de um volume, com etiquetas de caso
aws ec2 create-snapshot --volume-id vol-0123456789abcdef0 \
  --description "Evidencia INC-2026-117 - instancia i-0123456789abcdef0" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=caso,Value=INC-2026-117},{Key=origem,Value=i-0123456789abcdef0}]'

# AWS — somente leitura: volumes anexados à instância e estado da instância
aws ec2 describe-instances --instance-ids i-0123456789abcdef0 \
  --query "Reservations[].Instances[].{estado:State.Name, volumes:BlockDeviceMappings[].Ebs.VolumeId, perfil:IamInstanceProfile.Arn, grupos:SecurityGroups[].GroupId}"

# AWS — ALTERA o estado: compartilhar o instantâneo com a conta forense (para instantâneos criptografados com chave gerenciada pelo cliente, a política da chave também deve permitir o uso pela conta forense)
aws ec2 modify-snapshot-attribute --snapshot-id snap-0123456789abcdef0 \
  --attribute createVolumePermission --operation-type add --user-ids 999988887777

# Azure — ALTERA o estado (cria recurso): instantâneo de um disco gerenciado
az snapshot create --resource-group rg-producao --name snap-evidencia-117 \
  --source /subscriptions/ID-DA-ASSINATURA/resourceGroups/rg-producao/providers/Microsoft.Compute/disks/disco-os-vm01

# Google Cloud — ALTERA o estado (cria recurso): instantâneo de um disco
gcloud compute disks snapshot disco-vm01 --zone=southamerica-east1-a --snapshot-names=snap-evidencia-117
```

### Cuidados com instantâneos

| Cuidado | Descrição |
|---|---|
| Instantâneos **consistentes** | Um instantâneo de um sistema ativo é consistente em nível de falha (*crash-consistent*): pode haver dados em memória não gravados no disco; documente |
| Criptografia | Instantâneos criptografados com a chave de serviço padrão do provedor podem não ser compartilháveis; usar chaves gerenciadas pelo cliente **ou** recriptografar na cópia, conforme o provedor (pasta 10) |
| Cópia para a conta forense | Compartilhar ou copiar, **recriptografar com a chave forense** e, na conta forense, criar um **volume a partir do instantâneo** para análise; o instantâneo original permanece como evidência primária |
| Todos os volumes | Coletar volumes de sistema e de dados |
| Nunca analisar o original | Trabalhar sobre volumes criados a partir de cópias |
| Etiquetar e registrar | Etiquetas de caso e registro na lista de evidências (arquivo 2, item 9) |
| Custos e retenção | Instantâneos geram custos; definir retenção e descartar com procedimento formal |
| Em Azure e no Google Cloud | Para levar o instantâneo a outra assinatura ou projeto, usar acesso temporário (por exemplo, URLs de acesso de leitura para exportar a imagem) ou compartilhamento por permissões, conforme a documentação do provedor |

### Uso na conta forense (resumo do fluxo)

| Passo | Ação |
|---|---|
| 1 | Receber o instantâneo (compartilhado ou copiado) e **recriptografar** com a chave forense |
| 2 | Registrar a evidência, com origem e responsáveis |
| 3 | Criar um volume a partir do instantâneo e anexá-lo a uma instância de análise isolada |
| 4 | **Montar somente leitura** no sistema operacional (arquivo 5) |
| 5 | Opcionalmente, gerar uma imagem bruta do volume e calcular o resumo, para o registro da evidência |

## 3. Coleta ao vivo: memória, processos e conexões

A memória contém informações que **não estão no disco**: processos em execução, conexões de rede, chaves de criptografia, código injetado e artefatos de malware sem arquivo. Em nuvem, **não há captura de memória nativa** como instantâneo para instâncias comuns (há exceções, como instâncias com hibernação em condições específicas): é preciso usar **ferramentas de captura dentro do sistema**.

| Aspecto | Orientação |
|---|---|
| Ferramentas | Linux: **AVML** (Microsoft) e **LiME**; Windows: **WinPmem** e outras ferramentas de captura; use versões **verificadas** |
| Origem dos binários | Armazenar as ferramentas em local confiável, com resumo registrado; **nunca** usar binários do sistema suspeito |
| Execução remota | Por meio de ferramentas de gerenciamento autorizadas (por exemplo, execução remota de comandos), registrando quem executou |
| Destino da captura | Gravar a memória em um **volume ou destino externo** (por exemplo, enviando diretamente a um armazenamento de evidências), e não no disco da máquina suspeita, para não sobrescrever evidências |
| Alteração do estado | A ferramenta altera a memória e deixa rastros; **documente** a ferramenta, a versão, o comando e o horário |
| Tamanho | A captura tem o tamanho da memória: planejar espaço e transferência |
| Ordem | Capturar a memória **antes** de qualquer reinício ou desligamento |

```bash
# Linux — ALTERA o estado (executa uma ferramenta no sistema ativo): captura de memória com AVML, gravando em um destino externo montado
# Execute apenas com autorização, a partir de binário verificado; confirme as opções na documentação da versão
sha256sum ./avml                               # verificar o resumo do binário contra o registro da ferramenta aprovada
sudo ./avml /mnt/evidencias/memoria-i-0123.lime
sha256sum /mnt/evidencias/memoria-i-0123.lime > /mnt/evidencias/memoria-i-0123.lime.sha256

# Linux — informações voláteis adicionais (registradas em arquivo de evidência; cada comando altera minimamente o estado)
{ date -u; uname -a; uptime; ps auxwwf; ss -tunap; lsof -nP -i; who -a; last -F | head -50; } > /mnt/evidencias/estado-volatil-i-0123.txt
```

O volume `/mnt/evidencias` deve ser um **destino de evidências** preparado antes (volume anexado dedicado, ou envio direto para armazenamento), com registro. A análise posterior da memória usa ferramentas como o **Volatility 3** (arquivo 5).

## 4. Metadados, console e dados de inicialização

| Evidência | Valor forense | Comando (leitura) |
|---|---|---|
| Descrição completa da instância | Tipo, imagem, rede, grupos de segurança, perfil de identidade, etiquetas e datas | `aws ec2 describe-instances` |
| Saída do console | Mensagens de inicialização e, às vezes, tentativas de acesso e erros | `aws ec2 get-console-output` |
| Dados de usuário (*user data*) | Scripts de inicialização, que podem conter comandos do atacante ou segredos | `aws ec2 describe-instance-attribute --attribute userData` |
| Perfil de identidade e papel | Permissões da instância | `aws iam get-instance-profile` |
| Imagem de origem | Detectar imagens maliciosas ou desatualizadas | `aws ec2 describe-images` |
| Rede e grupos de segurança | Exposição e regras vigentes | `aws ec2 describe-security-groups` |
| Etiquetas e histórico de alterações | Quem criou e alterou (com os registros do plano de controle) | `aws ec2 describe-tags` |

```bash
# AWS — somente leitura: coletar metadados e salvar como evidência (com resumo)
aws ec2 describe-instances --instance-ids i-0123456789abcdef0 > meta-instancia-i-0123.json
aws ec2 get-console-output --instance-id i-0123456789abcdef0 --latest --output text > console-i-0123.txt
aws ec2 describe-instance-attribute --instance-id i-0123456789abcdef0 --attribute userData > userdata-i-0123.json
sha256sum meta-instancia-i-0123.json console-i-0123.txt userdata-i-0123.json > resumos-metadados-i-0123.sha256
```

O conteúdo de `userData` vem codificado em base64 e **pode conter segredos**: trate o arquivo como evidência sensível, com acesso restrito.

### Imagem da instância (AMI)

Criar uma imagem da instância preserva a configuração e os discos em um artefato único. Prefira a opção **sem reinicialização** para não perder a memória e o estado, sabendo que o resultado é consistente em nível de falha.

```bash
# AWS — ALTERA o estado (cria recurso): imagem da instância sem reinicializar
aws ec2 create-image --instance-id i-0123456789abcdef0 --name "evidencia-INC-2026-117-i-0123" --no-reboot
```

## 5. Coleta de rede

| Fonte | Descrição | Observações |
|---|---|---|
| Logs de fluxo (VPC, NSG e firewall) | Metadados de conexões (origens, destinos, portas, bytes) | Exportar o período relevante; retenção (arquivo 4) |
| Registros de DNS | Consultas e respostas | Úteis para identificar comando e controle |
| Registros de balanceadores e de gateways | Requisições, agentes de usuário e códigos | Reconstrução de ataques de aplicação |
| Espelhamento de tráfego | Captura de pacotes (por exemplo, o espelhamento de tráfego da VPC na AWS) | Exige configuração **antes ou durante** o incidente; volume elevado; atenção à privacidade e ao conteúdo cifrado |
| Captura local de pacotes | Ferramentas como o `tcpdump` na própria instância | Altera o estado, consome recursos e pode registrar dados sensíveis; usar com autorização e escopo limitado |
| Conexões em memória | Obtidas na coleta ao vivo (item 3) | Complementam os registros |

```bash
# Linux — ALTERA o estado mínimo (executa captura limitada, com autorização): primeiros 10.000 pacotes para um destino de evidências
sudo tcpdump -i any -nn -c 10000 -w /mnt/evidencias/captura-i-0123.pcap
sha256sum /mnt/evidencias/captura-i-0123.pcap > /mnt/evidencias/captura-i-0123.pcap.sha256
```

Capturas de pacotes podem conter **dados pessoais e credenciais**: defina escopo, finalidade, retenção e acesso (arquivo 7).

## 6. Resumo da ordem de coleta (ordem de volatilidade em IaaS)

| Ordem | Evidência | Motivo |
|---|---|---|
| 1 | Estado do plano de controle e metadados da instância | Podem ser alterados pela resposta e pelo atacante |
| 2 | Memória, processos e conexões | Perdem-se ao desligar |
| 3 | Tráfego de rede relevante | Efêmero |
| 4 | Instantâneos de discos | Estáveis, mas devem ser capturados antes de reconstruir |
| 5 | Registros (aplicação, sistema e plano de controle) | Retidos por tempo limitado: exportar |
| 6 | Imagens, configurações e IaC | Estáveis |

## 7. Registro de cada coleta

Para cada artefato, registre: **caso e evidência**, **origem** (conta, região, instância e volume), **método e ferramenta** (com versão e comando), **data e hora em UTC**, **responsável**, **resumo criptográfico**, **destino de armazenamento**, **alterações no sistema causadas pela coleta** e **observações** (por exemplo, "instantâneo consistente em nível de falha"). O modelo está no arquivo 7.

## 8. Exemplo prático: coleta de uma instância com mineração

| Hora | Ação |
|---|---|
| T+0 | Detecção de mineração em uma instância; decisão de isolar sem desligar |
| T+5 min | Grupo de segurança substituído por quarentena; metadados e saída de console coletados e com resumo |
| T+12 min | Captura de memória com AVML (binário verificado), gravada em destino externo; estado volátil registrado |
| T+20 min | Instantâneos dos 2 volumes criados e etiquetados; compartilhados com a conta forense e recriptografados |
| T+35 min | Volumes criados na conta forense, resumos calculados e registro de evidências preenchido |
| T+1 h | Decisão de encerrar a instância comprometida e reconstruí-la a partir de imagem confiável (a evidência já estava preservada) |
| Resultado | Evidências de memória, disco, metadados e registros preservadas em 35 minutos, com cadeia de custódia completa; a análise identificou o vetor (uma credencial exposta) e um mecanismo de persistência | |

## 9. Casos de uso corporativos

- Procedimentos de coleta por provedor, com comandos revisados e testados em laboratório.
- Kit de ferramentas de coleta verificado e armazenado de forma segura.
- Exercícios técnicos periódicos de coleta de instantâneos, memória e metadados.

## 10. Normas e frameworks relevantes

- ISO/IEC 27037 (identificação, coleta, aquisição e preservação); NIST SP 800-86 (coleta de dados); NIST SP 800-53 Rev. 5 (IR-4 e AU-9)
- ISO/IEC 27002:2022 (5.28); RFC 3227 (diretrizes para coleta e arquivamento de evidências, com a ordem de volatilidade)
- Documentação de snapshots e imagens dos provedores; AVML, LiME e WinPmem

## 11. Checklist operacional: coleta em IaaS

- [ ] Decisão documentada entre coleta ao vivo e pós-morte; isolamento da rede sem desligar quando possível
- [ ] Ordem de volatilidade respeitada: metadados, memória, rede, discos e registros
- [ ] Instantâneos de todos os volumes, etiquetados, copiados à conta forense e recriptografados; trabalho somente sobre cópias
- [ ] Captura de memória com ferramentas confiáveis, binários verificados e destino externo; alteração do estado documentada
- [ ] Metadados, saída de console, dados de inicialização, grupos de segurança e perfis coletados
- [ ] Coleta de rede (fluxos, DNS, balanceadores e, quando autorizado, pacotes) com escopo e privacidade considerados
- [ ] Resumo criptográfico de cada artefato e registro completo da coleta e da custódia
- [ ] Decisão de desligar ou reconstruir apenas após a preservação
- [ ] Revisão semestral dos procedimentos e das ferramentas

## 12. Referências

- Brezinski, D.; Killalea, T. RFC 3227: Guidelines for Evidence Collection and Archiving. 2002.
- Kent, K. et al. NIST SP 800-86. 2006.
- Microsoft. AVML (Acquire Volatile Memory for Linux); LiME (Linux Memory Extractor); WinPmem (documentação).
- Documentação de instantâneos de EBS, de discos gerenciados do Azure e de discos persistentes do Google Cloud (versões vigentes).
- Pastas 10, 22 e 18 deste repositório.
