# Configuração Segura de Execução e Isolamento

> **Objetivo pedagógico:** configurar a **execução** de contêineres com privilégio mínimo (usuário sem privilégios, capacidades removidas, seccomp, SELinux ou AppArmor, sistema de arquivos somente leitura e limites de recursos), usar o **modo sem raiz** e os **namespaces de usuário**, conhecer as **vias de escape** mais comuns (modo privilegiado, socket do daemon, montagens do host, capacidades perigosas e falhas do runtime) e suas mitigações, e escolher **runtimes com isolamento reforçado** (gVisor, Kata Containers e microVMs) para cargas não confiáveis.

> **Segurança:** os exemplos têm finalidade defensiva. Teste em laboratório; algumas opções (como o remapeamento de usuários) alteram permissões de volumes e podem afetar aplicações existentes.

## 1. Princípios de execução

| Princípio | Prática |
|---|---|
| Sem privilégios | Executar como usuário não administrador; nunca no modo privilegiado |
| Capacidades mínimas | Remover todas e adicionar somente as necessárias |
| Sem elevação | Impedir a obtenção de novos privilégios por binários especiais |
| Sistema de arquivos somente leitura | Diretórios temporários em memória, sem execução |
| Chamadas de sistema filtradas | Perfil seccomp padrão ou mais restritivo |
| Controle de acesso obrigatório | Perfis de SELinux ou de AppArmor |
| Sem acesso ao host | Sem namespaces do host (PID, rede e IPC) e sem montagens sensíveis |
| Recursos limitados | Memória, CPU e número de processos |
| Efemeridade | Sem alterações em execução; substituir em vez de corrigir |

## 2. Configuração de execução: opções essenciais

| Opção (Docker) | Efeito de segurança |
|---|---|
| `--user 10001:10001` | Executa como usuário sem privilégios (UID e GID numéricos) |
| `--read-only` e `--tmpfs /tmp:rw,noexec,nosuid` | Raiz somente leitura; diretório temporário sem execução |
| `--cap-drop=ALL` e `--cap-add=...` apenas se necessário | Remove os poderes do administrador |
| `--security-opt=no-new-privileges` | Impede a elevação de privilégios por *setuid* e similares |
| `--security-opt seccomp=perfil.json` | Perfil de chamadas de sistema (o padrão já bloqueia as mais perigosas; não o desative) |
| `--security-opt apparmor=perfil` ou rótulos de SELinux | Confinamento por política |
| `--pids-limit`, `--memory` e `--cpus` | Limita bombas de processos e abuso de recursos |
| **Evitar** `--privileged`, `--pid=host`, `--net=host`, `--ipc=host` e `--cap-add=SYS_ADMIN` | Estas opções eliminam ou reduzem drasticamente o isolamento |
| **Evitar** montar `/var/run/docker.sock` e caminhos do host | Dão controle do host ao contêiner |

### Exemplo: serviço no Compose com execução restritiva (ilustrativo)

```yaml
services:
  api-extratos:
    image: registro.exemplo.org/extratos/servico@sha256:RESUMO_DA_IMAGEM
    user: "10001:10001"
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 200
    mem_limit: 256m
    cpus: 0.5
    ports:
      - "127.0.0.1:8080:8080"
    restart: unless-stopped
```

O endereço de publicação `127.0.0.1` evita expor a porta a todas as interfaces; em produção, a exposição ocorre por balanceadores e regras de rede controladas. Em Kubernetes, os mesmos controles são expressos em `securityContext` (pasta 20).

## 3. Modo sem raiz e namespaces de usuário

| Recurso | Descrição | Observações |
|---|---|---|
| Namespace de usuário (`userns-remap`) | Mapeia o administrador do contêiner a um UID sem privilégios no host | Reduz o impacto de um escape; pode exigir ajustes de permissões em volumes |
| Modo sem raiz (*rootless*) do Docker e do Podman | O próprio daemon e os contêineres executam como usuário comum | Limita o dano de comprometimento do daemon; algumas funcionalidades de rede e de armazenamento têm restrições |
| Podman | Motor de contêineres sem daemon central, com suporte a modo sem raiz | Alternativa que reduz o risco do socket do daemon |

### Exemplo de configuração do daemon do Docker (ilustrativo)

```json
{
  "icc": false,
  "no-new-privileges": true,
  "userns-remap": "default",
  "live-restore": true,
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

O arquivo costuma ficar em `/etc/docker/daemon.json`. O `icc: false` desabilita a comunicação irrestrita entre contêineres na rede padrão; o `userns-remap` altera a propriedade de arquivos e volumes: **teste em homologação**. As opções variam por versão: confirme na documentação.

## 4. Vias de escape e mitigações

| Via de escape | Por que é perigosa | Mitigação |
|---|---|---|
| Modo privilegiado (`--privileged`) | Concede quase todas as capacidades e acesso a dispositivos do host | Proibir por política; usar capacidades específicas apenas quando indispensável |
| Socket do daemon montado (`/var/run/docker.sock`) | Permite criar contêineres privilegiados e controlar o host: **equivale a acesso de administrador** | Nunca montar; usar alternativas (por exemplo, construção sem daemon e APIs com permissões limitadas) |
| Montagens do host (diretórios sensíveis, `/`, `/etc` e `/proc`) | Leitura e escrita de arquivos do host | Montagens mínimas, somente leitura e em caminhos específicos |
| Capacidades perigosas (`SYS_ADMIN`, `SYS_PTRACE`, `NET_ADMIN` e outras) | Permitem operações que quebram o isolamento | Remover todas as capacidades; justificar e revisar exceções |
| Namespaces do host (PID, rede e IPC) | Visibilidade e interação com processos e rede do host | Proibir; usar namespaces próprios |
| Acesso a dispositivos | Controle de hardware e de memória do host | Não expor dispositivos; usar `--device` apenas quando indispensável |
| Falhas no kernel | Exploração de vulnerabilidades do kernel compartilhado | Atualizar o kernel; reduzir a superfície por seccomp; usar isolamento reforçado |
| Falhas no runtime de contêineres | Vulnerabilidades no runc e no containerd já permitiram escapes (por exemplo, CVE-2019-5736 e CVE-2024-21626) | Manter o runtime e o daemon atualizados; assinar o monitoramento de avisos |
| Imagens maliciosas executadas com privilégios | O atacante já está dentro com privilégios amplos | Imagens verificadas, assinadas e execução restritiva |

```mermaid
flowchart TD
    A["Comprometimento da aplicação no contêiner"] --> B{"Contêiner privilegiado, com socket do daemon ou com montagens perigosas?"}
    B -- "Sim" --> C["Escape trivial: acesso ao host e a outros contêineres"]
    B -- "Não" --> D{"Capacidades perigosas ou usuário administrador?"}
    D -- "Sim" --> E["Escape possível com ajuda de falhas de kernel ou de runtime"]
    D -- "Não" --> F["Impacto limitado ao contêiner: sem privilégios, somente leitura e seccomp"]
    G["Mitigações em camadas: execução restritiva, namespaces de usuário, atualização do kernel e do runtime e detecção em execução"] -. "reduzem" .-> C
    G -. "reduzem" .-> E
```

## 5. Runtimes e isolamento reforçado

| Tecnologia | Como isola | Quando usar | Observações |
|---|---|---|---|
| runc (padrão) | Namespaces, cgroups, capacidades e seccomp sobre o kernel do host | Cargas confiáveis, com execução restritiva | Menor sobrecarga |
| gVisor (`runsc`) | Kernel de espaço de usuário que intercepta as chamadas de sistema, reduzindo a exposição do kernel do host | Cargas de menor confiança e multi-inquilino | Algum custo de desempenho e incompatibilidades |
| Kata Containers | Cada pod ou contêiner executa em uma **microVM** leve, com kernel próprio | Cargas não confiáveis com isolamento próximo ao de VMs | Maior consumo e requisitos de virtualização |
| Firecracker e microVMs | Virtualização mínima, usada por serviços gerenciados (por exemplo, como base de contêineres sem servidor) | Plataformas multi-inquilino | Normalmente consumido como serviço |
| Serviços gerenciados com isolamento por hipervisor | Fargate, Azure Container Instances e Cloud Run isolam cargas com tecnologias de virtualização ou de sandbox | Reduzir a responsabilidade pelo isolamento do host | Confirme o modelo do serviço e as garantias |

**Critério:** quanto **menos confiável** a carga (código de terceiros, execução de código de clientes ou ambientes multi-inquilino), maior o isolamento necessário.

## 6. Verificação da configuração em execução

```bash
# Contêineres em execução com opções de risco: privilegiado, usuário administrador e rede do host (somente leitura; execute no host do Docker, com autorização)
docker ps -q | xargs -r docker inspect --format \
  '{{.Name}} privilegiado={{.HostConfig.Privileged}} usuario="{{.Config.User}}" redeHost={{eq .HostConfig.NetworkMode "host"}} somenteLeitura={{.HostConfig.ReadonlyRootfs}}'

# Contêineres com o socket do daemon montado (somente leitura)
docker ps -q | xargs -r docker inspect --format '{{.Name}}: {{range .Mounts}}{{.Source}} {{end}}' | grep -i "docker.sock"

# Opções de segurança ativas no daemon (somente leitura)
docker info --format '{{.SecurityOptions}}'
```

Um `usuario=""` indica que o contêiner executa como administrador. Para Kubernetes, a verificação equivalente usa o `securityContext` e as políticas de admissão (pasta 20).

## 7. Exemplo prático: endurecimento da execução em uma plataforma

| Etapa | Achado inicial | Ação | Resultado |
|---|---|---|---|
| Privilégios | 11 contêineres privilegiados | Eliminados; 3 casos justificados migrados para capacidades específicas | 0 privilegiados |
| Socket do daemon | 4 contêineres com o socket montado (ferramentas de monitoramento e de CI) | Substituídos por agentes com APIs restritas e construções sem daemon | 0 montagens |
| Usuário | 63% como administrador | Imagens ajustadas (usuário numérico); política de admissão | 0% como administrador |
| Execução restritiva | Sistema de arquivos gravável; capacidades padrão | Raiz somente leitura, `cap-drop=ALL` e `no-new-privileges` como padrão por modelo | 94% das cargas conformes; exceções documentadas |
| Cargas não confiáveis | Execução de código de clientes em contêineres comuns | Migração para um runtime de sandbox com isolamento reforçado | Isolamento reforçado |
| Runtime e kernel | Daemon e runtime desatualizados | Atualizações regulares e monitoramento de avisos | Versões dentro do suporte |
| Resultado | Em um teste de intrusão, o comprometimento de uma aplicação não permitiu o escape para o host | | |

## 8. Casos de uso corporativos

- Perfil padrão de execução restritiva por tipo de carga, aplicado por política de admissão.
- Runtime de sandbox para execução de código de clientes e para ambientes multi-inquilino.
- Proibição técnica de contêineres privilegiados e de montagem do socket do daemon.

## 9. Normas e frameworks relevantes

- NIST SP 800-190 (riscos de contêineres e do host); CIS Docker Benchmark (seções de execução e de configuração do daemon); NIST SP 800-53 Rev. 5 (AC-6, CM-7 e SC-39)
- Documentação de seccomp, SELinux, AppArmor, namespaces de usuário, gVisor e Kata Containers; MITRE ATT&CK for Containers (T1611, T1610 e T1609)
- ISO/IEC 27002:2022 (8.2, 8.9 e 8.27)

## 10. Checklist operacional: execução e isolamento

- [ ] Nenhum contêiner privilegiado; nenhuma montagem do socket do daemon nem de caminhos sensíveis do host
- [ ] Usuário sem privilégios (UID numérico), sistema de arquivos somente leitura e diretórios temporários sem execução
- [ ] Todas as capacidades removidas; apenas as justificadas adicionadas, com revisão
- [ ] `no-new-privileges`, perfil seccomp padrão (ou mais restritivo) e SELinux ou AppArmor ativos
- [ ] Limites de memória, CPU e processos definidos
- [ ] Namespaces do host proibidos; acesso a dispositivos justificado
- [ ] Modo sem raiz ou namespaces de usuário avaliados e adotados quando viável
- [ ] Runtime, daemon e kernel atualizados; monitoramento de avisos de segurança
- [ ] Isolamento reforçado (sandbox ou microVM) para cargas não confiáveis
- [ ] Verificação contínua da configuração em execução e política de admissão que impõe o padrão

## 11. Referências

- Docker. Docker security, rootless mode e seccomp (documentação).
- Podman (podman.io); gVisor (gvisor.dev); Kata Containers (katacontainers.io); Firecracker (firecracker-microvm.github.io).
- CIS. CIS Docker Benchmark.
- Souppaya, M. et al. NIST SP 800-190. 2017.
- Pastas 18 e 20 deste repositório.
