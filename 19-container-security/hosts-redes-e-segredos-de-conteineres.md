# Hosts, Redes e Segredos de Contêineres

> **Objetivo pedagógico:** proteger o ambiente em que os contêineres executam: escolher e endurecer **sistemas operacionais de host otimizados para contêineres**, proteger o **daemon e seu socket**, projetar a **rede** (redes definidas pelo usuário, portas mínimas, comunicação entre contêineres, controle de saída), entregar **segredos** sem expô-los, proteger **volumes e dados**, centralizar **registros** e entender quais controles se deslocam para o provedor em serviços gerenciados (ECS, Fargate, ACI e Cloud Run).

> **Segurança:** os comandos são de leitura, com identificadores fictícios. Confirme a sintaxe e as permissões na documentação.

## 1. Host de contêineres

| Aspecto | Orientação |
|---|---|
| Sistema operacional otimizado para contêineres | Distribuições mínimas e imutáveis, projetadas para executar contêineres: por exemplo, **Bottlerocket**, **Flatcar Container Linux**, **Container-Optimized OS** (Google) e imagens de nós de serviços gerenciados (como o Azure Linux em nós do AKS) |
| Superfície mínima | Sem gerenciador de pacotes interativo, sem serviços desnecessários e, preferencialmente, sem SSH |
| Atualização | Atualizações automáticas e atômicas, ou substituição de nós por imagens novas (pasta 15, arquivo 5) |
| Endurecimento | Parâmetros de kernel, auditoria do sistema e benchmarks (arquivo 6) |
| Acesso administrativo | Sessões gerenciadas, com MFA e registro; sem chaves compartilhadas (pasta 18, arquivo 2) |
| Isolamento por sensibilidade | Hosts ou pools de nós distintos para cargas de sensibilidades diferentes (por exemplo, cargas de pagamentos separadas de cargas gerais) |
| Disco e dados | Criptografia de volumes; discos de dados separados |
| Inicialização confiável | Secure Boot e vTPM, quando disponíveis (pasta 18, arquivo 2) |
| Monitoramento | Agentes de detecção em execução e registros do host (pasta 18, arquivo 3) |

## 2. Proteção do daemon e do socket

| Risco | Controle |
|---|---|
| Socket local do daemon acessível a usuários ou contêineres | Permissões restritivas; nunca montar em contêineres (arquivo 4) |
| Daemon exposto por TCP sem TLS (porta 2375) | **Nunca** expor sem autenticação e criptografia; preferir acesso local ou por canais seguros |
| API remota com TLS mútuo (porta 2376) | Quando necessária, usar TLS mútuo com certificados e restrição de rede |
| Pertencimento ao grupo `docker` | Equivale a acesso de administrador no host: restringir e auditar |
| Daemon desatualizado | Atualizar e acompanhar avisos |
| Modo sem raiz | Reduz o impacto de comprometimento do daemon (arquivo 4) |

```bash
# Verificar se o daemon está escutando em portas TCP não protegidas (somente leitura; execute no host, com autorização)
ss -tlnp | grep -E ':(2375|2376)\b' || echo "Nenhuma escuta TCP nas portas padrão do daemon"

# Membros do grupo docker (equivalem a administradores do host)
getent group docker
```

## 3. Rede de contêineres

| Controle | Descrição |
|---|---|
| Redes definidas pelo usuário | Segmentar aplicações por rede; evitar a rede padrão compartilhada por todos os contêineres |
| Comunicação entre contêineres restrita | Desabilitar a comunicação irrestrita na rede padrão (`icc`) e permitir apenas as redes necessárias |
| Portas mínimas | Publicar apenas as portas necessárias; vincular a interfaces específicas; não publicar bancos e serviços internos |
| Sem rede do host | Não usar a rede do host (`--net=host`) |
| Controle de saída | Restringir os destinos externos permitidos (proxies, filtros de DNS e regras de firewall); bloquear o serviço de metadados para contêineres (pasta 18, arquivo 6) |
| Criptografia e autenticação entre serviços | mTLS e malha de serviços para cargas críticas (pasta 07) |
| Registros de fluxos | Captura de fluxos de rede e detecção de anomalias (pasta 13) |
| Orquestradores | Políticas de rede por espaço de nomes e por carga, com negação por padrão (pasta 20) |

```mermaid
flowchart LR
    A["Internet"] --> B["Balanceador e WAF na borda"]
    B --> C["Rede de aplicação: contêineres de API"]
    C --> D["Rede de dados: banco e cache (sem porta publicada)"]
    C --> E["Saída controlada: proxy com lista de destinos aprovados"]
    F["Serviço de metadados: bloqueado para contêineres"] -.-> C
    G["Rede de administração e de monitoramento: separada"] -.-> C
```

## 4. Segredos em contêineres

| Prática | Descrição |
|---|---|
| Nunca em imagens | Sem segredos em camadas, em `ENV`, em `ARG` ou em arquivos copiados (arquivo 2) |
| Cofre de segredos | AWS Secrets Manager, Azure Key Vault, Google Secret Manager ou HashiCorp Vault; recuperados em tempo de execução com a **identidade da carga** (pasta 18, arquivo 6) |
| Entrega por arquivos temporários | Segredos montados em memória (`tmpfs`) e somente leitura, em vez de variáveis de ambiente, que podem vazar em registros, em depuração e em processos filhos |
| Segredos do orquestrador | Segredos do Kubernetes com criptografia em repouso, ou, melhor, integração com cofres externos (pasta 20) |
| Segredos de curta duração e dinâmicos | Credenciais geradas sob demanda e rotacionadas |
| Privilégio mínimo | Cada carga acessa apenas os seus segredos |
| Varredura | De imagens, de repositórios e de registros (pasta 21) |
| Resposta a exposição | Rotação imediata e investigação de uso indevido |

**Exemplo ilustrativo (Compose, segredos como arquivos):**

```yaml
services:
  api-extratos:
    image: registro.exemplo.org/extratos/servico@sha256:RESUMO_DA_IMAGEM
    secrets:
      - credencial_banco
    environment:
      CAMINHO_CREDENCIAL_BANCO: /run/secrets/credencial_banco
secrets:
  credencial_banco:
    file: ./segredos/credencial_banco.txt
```

O arquivo de segredo local é adequado apenas para **desenvolvimento e laboratório**; em produção, os segredos vêm de cofres e do orquestrador, com identidade da carga.

## 5. Volumes e dados

| Risco | Controle |
|---|---|
| Montagens de diretórios do host | Evitar; quando necessário, caminhos específicos, somente leitura e sem diretórios sensíveis |
| Dados sensíveis em volumes | Criptografia em repouso (pasta 10); permissões mínimas; separação por carga |
| Dados na camada gravável efêmera | Perda de dados e exposição: usar volumes e serviços de dados adequados |
| Permissões de arquivos | Propriedade e permissões alinhadas ao usuário do contêiner (UID numérico) |
| Backups e retenção | Políticas por classificação (pasta 09) |
| Limpeza | Remoção segura de volumes e de instantâneos ao descomissionar |

## 6. Registros e observabilidade

| Prática | Descrição |
|---|---|
| Saída padrão e de erro | A aplicação escreve em `stdout` e `stderr`; a plataforma coleta |
| Centralização | Envio dos registros dos contêineres e do host a um destino central, com retenção e integridade (pasta 13) |
| Sem dados sensíveis | Mascaramento de segredos e de dados pessoais nos registros |
| Eventos do daemon e do orquestrador | Criação, parada e execução de comandos em contêineres (por exemplo, eventos do Docker e registros de auditoria do cluster) alimentam a detecção |
| Limites de registros | Rotação e tamanho máximo para evitar esgotamento de disco |
| Métricas | Consumo de recursos e saúde, para detectar anomalias (mineração e vazamentos) |
| Correlação | Identificadores de imagem, de contêiner e de carga nos eventos |

## 7. Serviços gerenciados: o que muda

| Aspecto | Docker em VMs | ECS ou Fargate | Azure Container Instances e Container Apps | Cloud Run |
|---|---|---|---|---|
| Host e daemon | Cliente | Cliente (EC2) ou provedor (Fargate) | Provedor | Provedor |
| Isolamento entre cargas | Kernel compartilhado | Em Fargate, isolamento por microVM | Isolamento por hipervisor ou sandbox | Sandbox |
| Imagem, usuário e privilégios | Cliente | Cliente | Cliente | Cliente |
| Rede e exposição | Cliente | Cliente | Cliente | Cliente (ingresso e autenticação) |
| Identidade e segredos | Cliente | Cliente (papéis de tarefa) | Cliente (identidade gerenciada) | Cliente (conta de serviço) |
| Detecção em execução | Cliente | Serviços do provedor | Serviços do provedor | Serviços do provedor |

```bash
# AWS: definição de tarefa do ECS: privilégio, raiz somente leitura e usuário de cada contêiner (somente leitura)
aws ecs describe-task-definition --task-definition servico-extratos \
  --query "taskDefinition.{rede:networkMode, papelTarefa:taskRoleArn, contêineres:containerDefinitions[].{nome:name, privilegiado:privileged, raizSomenteLeitura:readonlyRootFilesystem, usuario:user}}"
```

Mesmo em serviços gerenciados, **imagem, usuário, privilégios, rede, identidade e segredos continuam sendo do cliente**.

## 8. Exemplo prático: endurecimento de hosts e de rede

| Item | Antes | Depois |
|---|---|---|
| Hosts | VMs de uso geral com SSH aberto e atualização manual | Sistema operacional otimizado para contêineres, imutável e com substituição periódica de nós; sem SSH |
| Daemon | 3 hosts com o daemon escutando em TCP sem TLS | Escuta local apenas; acesso remoto por sessões gerenciadas |
| Rede | Rede padrão compartilhada por todos os contêineres | Redes por aplicação, comunicação entre contêineres restrita e portas publicadas mínimas |
| Saída | Livre para a internet | Proxy com lista de destinos aprovados; metadados bloqueados para contêineres |
| Segredos | Variáveis de ambiente em texto claro | Cofre de segredos e entrega por arquivo temporário; rotação |
| Registros | Locais, sem retenção | Centralizados com retenção, mascaramento e integridade |
| Resultado | Superfície de ataque do host reduzida em 70%; nenhum daemon exposto; segredos eliminados de variáveis | |

## 9. Casos de uso corporativos

- Padrão de host de contêineres imutável, com substituição regular e sem acesso interativo.
- Política de rede e de saída por aplicação para contêineres.
- Plataforma de segredos integrada à identidade das cargas.

## 10. Normas e frameworks relevantes

- NIST SP 800-190 (riscos de host e de rede de contêineres); CIS Docker Benchmark (configuração do host, do daemon e de redes); NIST SP 800-53 Rev. 5 (SC-7, SC-8, SC-12, SC-28 e CM-6)
- ISO/IEC 27002:2022 (8.20 a 8.22, 8.24 e 8.15); CIS Controls v8.1 (controles 3, 4, 12 e 13); OWASP Docker Security Cheat Sheet
- Documentação de Bottlerocket, Flatcar, Container-Optimized OS e dos serviços gerenciados de contêineres

## 11. Checklist operacional: hosts, redes e segredos

- [ ] Hosts otimizados para contêineres, mínimos e imutáveis, atualizados por substituição e sem SSH
- [ ] Daemon sem escuta TCP desprotegida; socket com permissões restritas; grupo `docker` controlado
- [ ] Redes definidas pelo usuário, comunicação entre contêineres restrita e portas publicadas mínimas
- [ ] Controle de saída por destinos aprovados; serviço de metadados bloqueado para contêineres
- [ ] Segredos em cofre, entregues em tempo de execução por identidade da carga; nada em imagens ou em variáveis expostas
- [ ] Volumes sem montagens de caminhos sensíveis do host; dados sensíveis criptografados
- [ ] Registros dos contêineres e do host centralizados, com mascaramento, retenção e integridade
- [ ] Responsabilidades em serviços gerenciados mapeadas (imagem, identidade, rede e segredos permanecem com o cliente)
- [ ] Revisão trimestral de hosts, de redes e de segredos

## 12. Referências

- CIS. CIS Docker Benchmark.
- Documentação de Bottlerocket (bottlerocket.dev), Flatcar (flatcar.org) e Container-Optimized OS (Google Cloud).
- OWASP. Docker Security Cheat Sheet.
- Documentação de Amazon ECS e AWS Fargate, Azure Container Apps e Google Cloud Run (versões vigentes).
- Pastas 07, 08, 09, 10, 13 e 18 deste repositório.
