# Análise Forense: Linha do Tempo e Artefatos

> **Objetivo pedagógico:** analisar as evidências coletadas com rigor: **verificar a integridade** antes de começar, **montar volumes em modo somente leitura**, usar ferramentas de análise de sistemas de arquivos (The Sleuth Kit, Autopsy e Plaso), construir **linhas do tempo** e correlacioná-las com os registros de nuvem, examinar **artefatos** típicos de Linux e de Windows (autenticação, execução, persistência e arquivos suspeitos), analisar **memória** (Volatility 3), triar **arquivos suspeitos** com segurança e usar DuckDB para filtrar linhas do tempo.

> **Segurança:** trabalhe em **ambiente de análise isolado** (arquivo 2), sobre **cópias verificadas**, com os volumes montados **somente leitura**. Trate arquivos suspeitos como **potencialmente maliciosos**: não os execute. Os comandos usam identificadores fictícios.

## 1. Preparação da análise

| Passo | Ação |
|---|---|
| 1 | Verificar o resumo do artefato contra o registro de coleta (`sha256sum -c`) |
| 2 | Registrar na custódia quem acessa, quando e para quê |
| 3 | Preparar o ambiente isolado, com ferramentas validadas e registradas |
| 4 | Criar cópias de trabalho (quando necessário) e preservar o original |
| 5 | Definir as perguntas da investigação (por exemplo, "houve persistência?", "que arquivos foram acessados?") e o **período de interesse** |
| 6 | Registrar o plano de análise e as ferramentas (com versões) |

```mermaid
flowchart TD
    A["Evidências preservadas (discos, memória, registros e metadados)"] --> B["Verificar integridade e registrar o acesso"]
    B --> C["Montar volumes SOMENTE LEITURA em ambiente isolado"]
    C --> D["Exame: extrair artefatos e gerar dados temporais"]
    D --> E["Linha do tempo (super timeline) de sistema, memória e registros de nuvem"]
    E --> F["Correlação e análise: perguntas, hipóteses e validação"]
    F --> G["Conclusões, limitações e relatório (arquivo 7)"]
```

## 2. Montagem somente leitura

Em nuvem, **não há bloqueadores de escrita físicos**: a proteção vem da **montagem somente leitura** no sistema operacional e das **permissões** de acesso aos volumes. Para sistemas de arquivos com registro de transações (*journal*), evite que o sistema reaplique o diário (o que altera o disco).

```bash
# Identificar o dispositivo do volume de evidência anexado à instância de análise (somente leitura)
lsblk -f

# Montar somente leitura, sem executar binários, sem dispositivos e sem reaplicar o journal (ext4)
sudo mkdir -p /mnt/evidencia
sudo mount -o ro,noexec,nodev,noload /dev/xvdf1 /mnt/evidencia

# Para sistemas de arquivos XFS, use a opção equivalente que evita a recuperação do journal
# sudo mount -o ro,noexec,nodev,norecovery /dev/xvdf1 /mnt/evidencia

# Alternativa: gerar uma imagem bruta do volume (leitura) e trabalhar sobre ela, registrando o resumo
sudo dd if=/dev/xvdf of=/mnt/trabalho/disco-i-0123.img bs=4M conv=noerror,sync status=progress
sha256sum /mnt/trabalho/disco-i-0123.img > /mnt/trabalho/disco-i-0123.img.sha256
```

Confirme as opções de montagem para o seu sistema de arquivos. Documente o comando e o resultado. Para volumes **criptografados** (por exemplo, com LUKS), a decifração exige as chaves de forma controlada.

## 3. Ferramentas de análise

| Ferramenta | Função |
|---|---|
| The Sleuth Kit (TSK) e Autopsy | Análise de sistemas de arquivos, recuperação de arquivos, linhas do tempo e interface gráfica (Autopsy) |
| Plaso (log2timeline e psort) | Geração de **super linhas do tempo** a partir de muitas fontes de artefatos |
| Timesketch | Plataforma colaborativa de análise de linhas do tempo |
| Volatility 3 | Análise de memória (processos, conexões, módulos e artefatos) |
| YARA | Regras para identificar arquivos e padrões conhecidos (pasta 18, arquivo 5) |
| Velociraptor, osquery e KAPE | Coleta e triagem de artefatos em hosts (KAPE para Windows) |
| Ferramentas de análise estática de binários | Triagem inicial de arquivos suspeitos em ambiente isolado |
| Consultas sobre registros (SIEM, Athena e KQL) | Correlação com a nuvem (pasta 22, arquivo 3) |

## 4. Linha do tempo do sistema de arquivos

```bash
# Sleuth Kit: tabela de partições e listagem de arquivos em formato "bodyfile" (leitura sobre a imagem)
mmls disco-i-0123.img
fls -r -m "/" -o 2048 disco-i-0123.img > bodyfile.txt     # ajuste o deslocamento (-o) conforme a saída do mmls

# Converter o bodyfile em uma linha do tempo em CSV, com datas em UTC, a partir de uma data inicial
mactime -b bodyfile.txt -d -z UTC 2026-11-24 > linha-do-tempo-fs.csv
```

| Registro temporal (MACB) | Significado |
|---|---|
| M (modificação) | Última alteração do conteúdo |
| A (acesso) | Último acesso (nem sempre atualizado: depende das opções de montagem) |
| C (mudança de metadados) | Última alteração de metadados do inode |
| B (criação/nascimento) | Momento da criação (nem todos os sistemas de arquivos registram) |

**Atenção:** os horários dos arquivos podem ser **alterados pelo atacante** (*timestomping*); por isso, a linha do tempo deve ser **correlacionada com outras fontes** (registros de nuvem, de aplicação e de memória).

## 5. Super linha do tempo com Plaso

```bash
# Gerar o arquivo de armazenamento do Plaso a partir de um diretório montado somente leitura (leitura sobre a evidência)
log2timeline.py --storage-file plaso.dump /mnt/evidencia

# Exportar a linha do tempo filtrada por período, em CSV
psort.py -o l2tcsv -w super-linha-do-tempo.csv plaso.dump "date > '2026-11-24 00:00:00' AND date < '2026-11-26 00:00:00'"
```

A super linha do tempo reúne registros do sistema, navegação, execução, arquivos e outros artefatos. Combine-a com os eventos do plano de controle da nuvem (arquivo 4) em uma **linha do tempo integrada**, normalizada em UTC.

## 6. Artefatos típicos

### 6.1 Linux

| Artefato | Local (típico) | O que mostra |
|---|---|---|
| Autenticação | `/var/log/auth.log` ou `/var/log/secure` | Logins, falhas, uso de `sudo` e SSH |
| Histórico de comandos | `.bash_history` e arquivos de histórico dos usuários | Comandos digitados (podem ser apagados ou desabilitados) |
| Contas e chaves | `/etc/passwd`, `/etc/shadow`, `~/.ssh/authorized_keys` | Contas criadas e chaves SSH adicionadas (persistência) |
| Tarefas agendadas | `/etc/cron*`, `crontab` dos usuários, *timers* do systemd | Persistência e execução periódica |
| Serviços e unidades | `/etc/systemd/system/` e `/lib/systemd/system/` | Serviços criados pelo atacante |
| Diretórios temporários e de dados | `/tmp`, `/var/tmp`, `/dev/shm` | Ferramentas e arquivos do atacante |
| Servidores web | Raiz do servidor e registros de acesso e de erro | *Web shells*, uploads e requisições maliciosas |
| Scripts de inicialização na nuvem | Dados de usuário (*cloud-init*), `/var/lib/cloud/` | Comandos executados na inicialização |
| Pacotes | Registros do gerenciador de pacotes | Instalações de ferramentas |
| Registros do sistema | `/var/log/syslog`, `journalctl` | Eventos do sistema e de serviços |

### 6.2 Windows

| Artefato | O que mostra |
|---|---|
| Registros de eventos (EVTX) | Logins, serviços, tarefas agendadas e execução de scripts |
| Prefetch, Amcache e ShimCache | Evidências de execução de programas |
| Registro do Windows | Persistência (chaves de execução automática), contas e configurações |
| MFT e diário USN | Criação, alteração e exclusão de arquivos |
| Tarefas agendadas e serviços | Persistência |
| Arquivos recentes e listas de atalhos | Atividade do usuário |
| Histórico de PowerShell e de navegadores | Comandos e downloads |

## 7. Análise de memória (Volatility 3)

```bash
# Volatility 3 — leitura sobre a captura de memória (os plugins e os requisitos de símbolos variam por versão e por sistema operacional)
vol -f memoria-i-0123.lime linux.pslist.PsList        # processos
vol -f memoria-i-0123.lime linux.pstree.PsTree        # árvore de processos
vol -f memoria-i-0123.lime linux.sockstat.Sockstat    # conexões e soquetes
vol -f memoria-i-0123.lime linux.lsof.Lsof            # arquivos abertos
```

| O que procurar na memória | Exemplos |
|---|---|
| Processos incomuns ou ocultos | Processos sem arquivo em disco, com nomes enganosos ou com relações pai e filho suspeitas |
| Conexões de rede | Destinos externos, *pools* de mineração, comando e controle |
| Código injetado ou módulos suspeitos | Regiões de memória executáveis anômalas |
| Credenciais e chaves | Tokens e chaves em memória (tratar como sensíveis) |
| Linha de comando e variáveis de ambiente dos processos | Parâmetros usados pelo atacante |

A análise de Linux depende de **símbolos do kernel** correspondentes ao sistema capturado: prepare-os conforme a documentação.

## 8. Triagem segura de arquivos suspeitos

| Prática | Descrição |
|---|---|
| Nunca executar | Analisar sem executar, em ambiente isolado e descartável |
| Resumos e identificação | Calcular SHA-256, identificar o tipo e consultar bases de reputação por resumo (sem enviar arquivos sensíveis a serviços externos) |
| Análise estática inicial | Cadeias de texto, metadados e estrutura |
| Regras YARA | Identificar famílias e padrões conhecidos |
| Extração de indicadores | Endereços, domínios, caminhos e chaves de persistência, para busca em todo o ambiente |
| Análise dinâmica (se necessária) | Somente em laboratório isolado, com especialistas e sem conectividade com a produção |
| Preservação do original | O arquivo original permanece como evidência; trabalhar com cópias |
| Inteligência de ameaças | Contextualizar e mapear ao ATT&CK (pasta 13, arquivo 6) |

## 9. Filtragem de linhas do tempo com DuckDB

`linha-do-tempo-fs.csv` (fictício, formato do `mactime`):

```
Date,Size,Type,Mode,UID,GID,Meta,File Name
2026-11-25T02:03:11Z,2048,m.c.,-rw-r--r--,33,33,512044,/var/www/html/uploads/img.php
2026-11-25T02:05:40Z,812345,.a..,-rwxr-xr-x,0,0,498811,/tmp/.cache/minerd
2026-11-25T02:12:03Z,311,m.c.,-rw-r--r--,0,0,100231,/etc/cron.d/atualizador
2026-11-25T02:14:50Z,570,m.c.,-rw-------,1001,1001,130442,/home/deploy/.ssh/authorized_keys
2026-11-24T13:00:00Z,4096,m.c.,drwxr-xr-x,0,0,2,/var/log/apt/history.log
```

```sql
-- Arquivos criados ou alterados na janela do incidente em locais sensíveis (execução, persistência e acesso)
SELECT "Date" AS momento, "Type" AS tipo_mactime, "Size" AS tamanho, "Mode" AS modo, "UID" AS uid, "File Name" AS arquivo,
       CASE
         WHEN "File Name" LIKE '/tmp/%' OR "File Name" LIKE '/dev/shm/%' OR "File Name" LIKE '/var/tmp/%' THEN 'diretorio temporario'
         WHEN "File Name" LIKE '/etc/cron%' OR "File Name" LIKE '%/systemd/system/%' THEN 'persistencia (agendamento ou servico)'
         WHEN "File Name" LIKE '%/.ssh/authorized_keys' THEN 'persistencia (chave SSH)'
         WHEN "File Name" LIKE '/var/www/%' AND "File Name" LIKE '%.php' THEN 'possivel web shell'
       END AS indicio
FROM read_csv_auto('linha-do-tempo-fs.csv')
WHERE CAST("Date" AS TIMESTAMP) BETWEEN TIMESTAMP '2026-11-25 00:00:00' AND TIMESTAMP '2026-11-25 06:00:00'
  AND ("File Name" LIKE '/tmp/%' OR "File Name" LIKE '/dev/shm/%' OR "File Name" LIKE '/var/tmp/%'
       OR "File Name" LIKE '/etc/cron%' OR "File Name" LIKE '%/systemd/system/%'
       OR "File Name" LIKE '%/.ssh/authorized_keys'
       OR ("File Name" LIKE '/var/www/%' AND "File Name" LIKE '%.php'))
ORDER BY momento;
```

Os resultados do exemplo (um arquivo PHP em diretório de envio, um binário em diretório oculto de `/tmp`, um agendamento e uma chave SSH) compõem **hipóteses a validar** com outras fontes (registros de acesso web, de autenticação e de nuvem). A filtragem é um **apoio à análise**: o julgamento do analista é indispensável.

## 10. Validação e rigor

| Prática | Descrição |
|---|---|
| Hipóteses explícitas | Cada conclusão apoiada por evidências e testada contra alternativas |
| Correlação entre fontes independentes | Disco, memória, rede e registros de nuvem devem convergir |
| Registro de achados negativos | O que se procurou e **não** se encontrou também é informação |
| Reprodutibilidade | Comandos, versões e parâmetros documentados |
| Validação de ferramentas | Ferramentas testadas e com versões registradas; limitações conhecidas |
| Revisão por pares | Segunda pessoa revisa conclusões críticas |
| Limitações declaradas | Falta de registros, criptografia, alterações de horários e dependência de terceiros |

## 11. Exemplo prático: análise de uma instância com mineração

| Etapa | Resultado |
|---|---|
| Integridade e montagem | Resumos verificados; volume montado somente leitura em instância de análise isolada |
| Linha do tempo do sistema de arquivos | Atividade concentrada entre 02:03 e 02:15 (UTC) de 25/11 |
| Artefatos | Arquivo PHP em diretório de envio (porta de entrada), binário de mineração em diretório temporário oculto, agendamento criado e chave SSH adicionada ao usuário de implantação |
| Memória | Processo do minerador com conexões a um *pool* externo; processo pai ligado ao servidor web |
| Correlação com a nuvem | O endereço de origem dos acessos web coincide com o endereço que usou a chave de acesso comprometida; criação das instâncias de mineração 7 minutos depois |
| Conclusão | O vetor foi um *upload* de arquivo sem validação na aplicação, seguido de execução, persistência e abuso da credencial da instância para criar recursos; limitações: registros de aplicação com retenção de 7 dias, que cobriu apenas parte do período |
| Resultado | Relatório com linha do tempo integrada, indicadores de comprometimento e recomendações: validação de uploads, registros com retenção maior e papel da instância com privilégio mínimo | |

## 12. Casos de uso corporativos

- Ambiente de análise padronizado, com ferramentas, procedimentos e modelos de linha do tempo.
- Biblioteca de consultas e de regras de triagem por tipo de sistema (Linux, Windows e contêineres).
- Revisão por pares das conclusões em casos relevantes.

## 13. Normas e frameworks relevantes

- ISO/IEC 27042 (análise e interpretação de evidências digitais); ISO/IEC 27041; NIST SP 800-86 (exame e análise); NIST SP 800-53 Rev. 5 (IR-4)
- ISO/IEC 27002:2022 (5.28); MITRE ATT&CK (táticas e técnicas de persistência, execução e evasão)
- Documentação do The Sleuth Kit, Autopsy, Plaso, Timesketch, Volatility 3, YARA, Velociraptor e KAPE

## 14. Checklist operacional: análise forense

- [ ] Integridade verificada e acesso registrado antes de cada análise; trabalho sobre cópias
- [ ] Volumes montados somente leitura, sem execução, e em ambiente isolado
- [ ] Linha do tempo do sistema de arquivos e super linha do tempo geradas, normalizadas em UTC e correlacionadas com os registros de nuvem
- [ ] Artefatos de autenticação, execução, persistência e arquivos suspeitos examinados (Linux e Windows)
- [ ] Memória analisada, quando coletada: processos, conexões e módulos
- [ ] Arquivos suspeitos triados sem execução; indicadores extraídos e buscados no ambiente
- [ ] Hipóteses, achados negativos, métodos e limitações documentados; revisão por pares
- [ ] Ferramentas e versões registradas e validadas
- [ ] Revisão semestral dos procedimentos de análise

## 15. Referências

- Carrier, B. File System Forensic Analysis. Addison-Wesley, 2005.
- Ligh, M. et al. The Art of Memory Forensics. Wiley, 2014.
- Plaso (plaso.readthedocs.io); Timesketch (timesketch.org); Volatility Foundation (volatilityfoundation.org) (documentação).
- Pastas 13, 18 e 22 deste repositório.
