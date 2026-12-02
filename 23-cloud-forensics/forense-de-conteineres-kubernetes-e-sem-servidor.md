# Forense de Contêineres, Kubernetes e Cargas Sem Servidor

> **Objetivo pedagógico:** investigar cargas **efêmeras**: entender por que contêineres, pods e funções desaparecem e **o que preservar antes**; coletar evidências de **contêineres** (inspeção, registros, diferenças do sistema de arquivos e imagem por resumo), de **Kubernetes** (definições, registros, eventos, auditoria do cluster e artefatos do nó), de **funções sem servidor** (código, versões, configuração e registros) e de **serviços gerenciados**; usar contêineres de depuração com cautela; e documentar as limitações.

> **Segurança e autorização:** execute apenas em ativos próprios ou autorizados. Os comandos marcados **alteram o estado** (por exemplo, adicionar um contêiner efêmero de depuração a um pod). Os identificadores são fictícios.

## 1. O desafio da efemeridade

| Característica | Efeito na forense |
|---|---|
| Contêineres e pods são descartáveis | Ao reiniciar ou substituir, a camada gravável e a memória se perdem |
| Imagens são imutáveis, mas tags mudam | É preciso identificar a imagem **por resumo (digest)** |
| Funções existem durante a invocação | O estado em execução não é acessível; restam código, configuração e registros |
| Muitas instâncias e rotatividade | O escopo e o volume de dados são grandes |
| Registros espalhados | Contêiner, nó, cluster, plano de controle da nuvem e aplicação |
| Provedor gerencia o host | Menos acesso a evidências de baixo nível |

**Consequência:** a investigação depende de **registros centralizados, auditoria do cluster e preservação rápida** antes da substituição (pastas 18, 19, 20 e 22).

## 2. Contêineres (Docker e runtimes similares)

| Evidência | Valor | Comando (leitura, em host autorizado) |
|---|---|---|
| Configuração do contêiner | Imagem (resumo), usuário, privilégios, montagens, rede e variáveis (cuidado com segredos) | `docker inspect` |
| Registros | Saída padrão e de erro da aplicação | `docker logs --timestamps` |
| Diferenças do sistema de arquivos | Arquivos adicionados e alterados em relação à imagem | `docker diff` |
| Processos | Processos em execução no contêiner | `docker top` |
| Sistema de arquivos | Cópia do conteúdo do contêiner | `docker export` |
| Imagem | Camadas e histórico | `docker history` e exportação da imagem, identificada por resumo |
| Eventos do daemon | Criação, execução e parada | `docker events` (histórico limitado) e registros do host |

```bash
# Coleta de informações de um contêiner suspeito (cada comando em host autorizado; salvar como evidência, com resumos)
docker inspect contêiner-suspeito > inspecao.json
docker logs --timestamps contêiner-suspeito > registros.txt 2>&1
docker diff contêiner-suspeito > diferencas.txt
docker top contêiner-suspeito > processos.txt
docker export contêiner-suspeito -o sistema-de-arquivos.tar
sha256sum inspecao.json registros.txt diferencas.txt processos.txt sistema-de-arquivos.tar > resumos-contêiner-suspeito.sha256
```

Substitua `contêiner-suspeito` pelo nome ou identificador do contêiner (use nomes sem acento nos comandos, por compatibilidade). **Antes** de parar ou remover o contêiner, execute a coleta. Se for necessário isolar, desconecte a rede (pasta 19, arquivo 7) sem excluir o contêiner. Para obter a **imagem exata**, registre o **resumo** do contêiner (`docker inspect`) e preserve a imagem do registro.

## 3. Kubernetes

### 3.1 Evidências do cluster

| Evidência | Valor | Como obter |
|---|---|---|
| Definição do pod e do controlador | Imagem (resumo), conta de serviço, privilégios, volumes e rótulos | `kubectl get pod -o yaml` |
| Registros dos contêineres | Atual e **anterior** (de reinícios) | `kubectl logs --all-containers --previous --timestamps` |
| Eventos | Agendamentos, falhas, reinícios e admissões negadas | `kubectl get events` |
| Registros de auditoria do servidor de API | Quem criou, alterou e executou comandos em pods; acesso a Secrets e alterações de RBAC | Registros do plano de controle (pasta 20, arquivos 3 e 7) |
| RBAC e contas de serviço | Permissões efetivas no momento | Exportação das roles, bindings e contas (leitura) |
| Políticas de rede e de admissão | Controles vigentes | Exportação (leitura) |
| Estado do nó | Registros do kubelet e do runtime; sistema de arquivos dos contêineres; instantâneo do disco do nó | Coleta no nó (como em IaaS, arquivo 3) |
| Imagens e proveniência | Resumo, assinaturas e SBOM | Registro de imagens (pasta 19, arquivo 3) |
| Identidade da carga | Uso da identidade do pod na nuvem | Registros do plano de controle da nuvem |

```bash
# Coleta de evidências de um pod (somente leitura; salvar como evidência, com resumos)
kubectl get pod pod-suspeito -n extratos -o yaml > pod-suspeito.yaml
kubectl describe pod pod-suspeito -n extratos > pod-suspeito-descricao.txt
kubectl logs pod-suspeito -n extratos --all-containers --timestamps > pod-suspeito-registros.txt
kubectl logs pod-suspeito -n extratos --all-containers --previous --timestamps > pod-suspeito-registros-anteriores.txt 2>&1
kubectl get events -n extratos --sort-by=.lastTimestamp > eventos-extratos.txt

# Estado do RBAC e das políticas do espaço de nomes (somente leitura)
kubectl get roles,rolebindings,serviceaccounts,networkpolicies -n extratos -o yaml > rbac-e-redes-extratos.yaml

sha256sum pod-suspeito*.txt pod-suspeito.yaml eventos-extratos.txt rbac-e-redes-extratos.yaml > resumos-pod-suspeito.sha256
```

### 3.2 Contêineres efêmeros de depuração

O Kubernetes permite acrescentar um **contêiner efêmero** a um pod em execução, para inspecioná-lo com ferramentas que a imagem original não contém. É útil, mas **altera o pod** (e deixa rastros).

```bash
# ALTERA o estado do pod (acrescenta um contêiner efêmero): somente com autorização, registrando a imagem usada e o horário
# A imagem de depuração deve ser de origem confiável; o parâmetro --target compartilha os processos do contêiner alvo
kubectl debug -it pod-suspeito -n extratos --image=registro.exemplo.org/ferramentas/depuracao:1.0 --target=api
```

Prefira, quando possível, **preservar primeiro** (registros, definição e instantâneo do nó) e **isolar** o pod com uma política de rede de quarentena (pasta 22, arquivo 4; pasta 20, arquivo 7) antes de qualquer interação. Alguns ambientes oferecem **captura de pontos de verificação** (*checkpoint*) de contêineres, que preserva o estado do processo; o suporte depende da versão do Kubernetes, do runtime e da configuração: **confirme na documentação** e teste em laboratório.

### 3.3 Nós

| Evidência | Descrição |
|---|---|
| Instantâneo do disco do nó | Preserva as camadas de imagens, os registros e os sistemas de arquivos dos contêineres do nó |
| Registros do kubelet e do runtime | Criação e parada de contêineres, falhas de imagem e uso de recursos |
| Memória do nó | Para suspeita de escape de contêiner ou de comprometimento do nó (coleta como em IaaS, arquivo 3) |
| Isolamento do nó | `cordon` e remoção das cargas após a preservação (pasta 20, arquivo 7) |

## 4. Funções sem servidor

| Evidência | Valor | Como obter (AWS, leitura) |
|---|---|---|
| Código implantado | O que realmente executava, inclusive alterações maliciosas | `aws lambda get-function` (fornece uma URL temporária para baixar o pacote e o resumo do código) |
| Resumo do código e versões | Comparar com o repositório e com o pipeline; detectar alteração fora do processo | Campos `CodeSha256` e listagem de versões |
| Configuração | Papel, variáveis de ambiente (cuidado com segredos), camadas, rede e gatilhos | `aws lambda get-function-configuration` |
| Políticas de invocação | Quem podia invocar | `aws lambda get-policy` |
| Registros de execução | Saída das invocações, erros e duração | Registros da função (CloudWatch Logs) |
| Rastreamento | Cadeia de chamadas entre serviços | Serviços de rastreamento |
| Eventos de entrada | Cargas de eventos (por exemplo, em filas de mensagens mortas) | Filas e armazenamento de eventos |
| Uso do papel | Ações realizadas pela identidade da função | Registros do plano de controle (CloudTrail) |
| Alterações da função | Quem alterou código, configuração e gatilhos e quando | Registros do plano de controle |

```bash
# AWS — somente leitura: informações da função e baixar o pacote de código para análise (evidência)
aws lambda get-function --function-name fn-pdf-gerador --output json > lambda-funcao.json
aws lambda list-versions-by-function --function-name fn-pdf-gerador --output json > lambda-versoes.json
aws lambda get-function-configuration --function-name fn-pdf-gerador --output json > lambda-configuracao.json
# A URL temporária do pacote está em Code.Location (campo do arquivo lambda-funcao.json); baixe-a e registre o resumo
sha256sum fn-pdf-gerador.zip > fn-pdf-gerador.zip.sha256
```

O resumo do código (`CodeSha256`) permite verificar se o pacote implantado **corresponde ao artefato assinado e construído pelo pipeline** (pasta 21, arquivo 4). As variáveis de ambiente podem conter **segredos**: trate os arquivos de configuração como evidência sensível.

## 5. Serviços gerenciados e bancos de dados

| Evidência | Descrição |
|---|---|
| Registros de auditoria do serviço | Conexões, consultas e alterações de esquema e de permissões (quando habilitados) |
| Instantâneos e backups | Estado dos dados em pontos no tempo; preservar antes de restaurar |
| Configuração e identidades | Usuários, funções, regras de rede e chaves |
| Registros do plano de controle | Alterações de configuração e de acesso |
| Dados do provedor | Pedidos formais para registros internos (arquivo 4, item 6) |

## 6. Limitações a documentar

| Limitação | Exemplo |
|---|---|
| Memória indisponível | Funções sem servidor e serviços gerenciados não permitem captura de memória |
| Estado perdido | Contêiner substituído antes da preservação |
| Registros ausentes ou curtos | Auditoria do cluster não habilitada; retenção insuficiente |
| Dependência do provedor | Registros internos só obtidos por pedido |
| Segredos em evidências | Variáveis e configurações contêm credenciais: limitar o acesso |
| Alteração do estado pela coleta | Contêiner de depuração, captura em execução |

```mermaid
flowchart TD
    A["Carga efêmera suspeita (contêiner, pod ou função)"] --> B["Isolar sem excluir (rede de quarentena; desabilitar gatilhos)"]
    B --> C{"Tipo de carga"}
    C -- "Contêiner" --> D["inspect, logs, diff, top, export e resumo da imagem"]
    C -- "Pod no Kubernetes" --> E["Definição, registros atuais e anteriores, eventos, RBAC, auditoria do cluster e artefatos do nó"]
    C -- "Função sem servidor" --> F["Pacote de código, versões, configuração, política, registros e uso do papel"]
    D --> G["Resumos, custódia e armazenamento imutável"]
    E --> G
    F --> G
    G --> H["Só então substituir a carga por versão confiável"]
```

## 7. Exemplo prático: pod comprometido por uma biblioteca vulnerável

| Etapa | Resultado |
|---|---|
| Detecção | Alerta de execução de shell e conexão de saída incomum em um pod de relatórios |
| Isolamento | Política de rede de quarentena e retirada do tráfego, mantendo o pod |
| Coleta | Definição do pod, registros atuais e anteriores, eventos, RBAC e políticas; registros de auditoria do cluster do período; instantâneo do disco do nó; resumo da imagem em uso |
| Análise | A auditoria mostrou `exec` no pod por uma conta de serviço da própria aplicação, 40 segundos após requisições anômalas nos registros de ingresso; os registros do contêiner revelaram o uso de uma biblioteca com execução remota de código; a conta de serviço tinha permissão de leitura de Secrets, e a auditoria mostrou a listagem de Secrets no espaço de nomes |
| Escopo | Segredos do espaço de nomes considerados expostos; o atacante não alcançou outros espaços de nomes (políticas de rede) |
| Ações | Rotação dos Secrets; atualização da biblioteca e reconstrução da imagem; RBAC mínimo e remoção do token montado |
| Limitação | A memória do contêiner não pôde ser capturada (já reiniciado) |

## 8. Casos de uso corporativos

- Procedimentos de coleta para contêineres, pods e funções, com comandos testados em laboratório.
- Integração da auditoria do cluster e dos registros de aplicação à retenção forense.
- Automação da preservação de pods e de funções ao detectar atividade maliciosa.

## 9. Normas e frameworks relevantes

- NIST SP 800-190 (contêineres); NIST SP 800-86; ISO/IEC 27037 e 27042; NIST SP 800-53 Rev. 5 (IR-4 e AU-12)
- MITRE ATT&CK for Containers; CIS Kubernetes Benchmark (auditoria); ISO/IEC 27002:2022 (5.28)
- Documentação de Docker, Kubernetes (`kubectl debug` e auditoria), AWS Lambda, Azure Functions e Google Cloud Functions

## 10. Checklist operacional: contêineres, Kubernetes e sem servidor

- [ ] Registros centralizados e auditoria do cluster habilitada antes do incidente
- [ ] Isolamento sem exclusão; preservação antes da substituição
- [ ] Coleta de inspeção, registros (atuais e anteriores), diferenças, processos e imagem por resumo em contêineres
- [ ] Coleta de definições, registros, eventos, RBAC, políticas, auditoria do cluster e artefatos do nó em Kubernetes
- [ ] Coleta de código, resumo, versões, configuração, política e registros em funções; comparação com o artefato do pipeline
- [ ] Contêineres de depuração e capturas em execução somente com autorização, ferramentas confiáveis e registro
- [ ] Segredos em evidências tratados com acesso restrito
- [ ] Limitações documentadas
- [ ] Revisão semestral dos procedimentos

## 11. Referências

- Kubernetes. Debug Running Pods (kubectl debug) e Auditing (kubernetes.io/docs).
- Docker. docker inspect, logs, diff, export e top (documentação).
- Amazon Web Services. AWS Lambda (get-function e versões) (documentação).
- Pastas 18, 19, 20, 21 e 22 deste repositório.
