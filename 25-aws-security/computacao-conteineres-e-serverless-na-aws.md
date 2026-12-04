# Computação, Contêineres e Serverless na AWS

> **Objetivo pedagógico:** proteger as cargas na AWS: **EC2** (IMDSv2, imagens endurecidas, Systems Manager, Inspector, Patch Manager e Nitro), **ECS e Fargate** (papéis de tarefa e isolamento), **EKS** (acesso, Pod Identity, endpoint privado e GuardDuty), **ECR** (imutabilidade, varredura e assinatura), **Lambda** (papéis de execução, URLs de função, assinatura de código e concorrência) e serviços relacionados; verificar as configurações com comandos de leitura.

> **Nota:** os detalhes gerais de cada tipo de carga estão nas pastas 18, 19 e 20; este arquivo trata do **que é específico da AWS**. Os comandos são de leitura, com identificadores fictícios.

## 1. Amazon EC2

| Controle | Prática na AWS |
|---|---|
| Imagens | AMIs endurecidas e aprovadas, construídas por pipeline (**EC2 Image Builder** ou Packer), com benchmark e assinatura; **bloqueio de acesso público a AMIs**; retirada de AMIs antigas (pasta 18, arquivo 2) |
| **IMDSv2** | Exigir **tokens de sessão** no serviço de metadados (`HttpTokens=required`) por modelo de lançamento e por **política declarativa** na organização; **limite de saltos** adequado (1 para contêineres que não devem acessar o metadados do nó); desabilitar o metadados se não for necessário |
| Papel da instância | **Perfil de instância** com privilégio mínimo; um papel por função de carga |
| Acesso administrativo | **Session Manager** (sem SSH aberto); EC2 Instance Connect Endpoint; MFA e registro de sessões |
| Gestão e patches | **Systems Manager** (inventário, Patch Manager e State Manager); preferir **reconstrução** de imagens (pasta 15, arquivo 5) |
| Vulnerabilidades | **Amazon Inspector** (varredura contínua de EC2, com agente via SSM e varredura sem agente, de imagens do ECR e de funções Lambda) |
| Detecção em execução | GuardDuty Runtime Monitoring para EC2 e Malware Protection para volumes (pasta 18, arquivo 3) |
| Criptografia | **EBS criptografado por padrão** com chaves do cliente quando exigido (arquivo 4) |
| Inicialização segura | Instâncias **Nitro** com UEFI Secure Boot e TPM virtual, quando suportados; **Nitro Enclaves** para isolamento de processamento de dados sensíveis |
| Metadados e dados do usuário | Evitar segredos em `user data` (legíveis por quem tem acesso à instância e a descrições) |
| Etiquetas | Dono, ambiente e criticidade (arquivo 3) |
| Backup | AWS Backup com cofres imutáveis (arquivo 4) |

```bash
# Instâncias que não exigem tokens de sessão no serviço de metadados (IMDSv1 permitido) — somente leitura
aws ec2 describe-instances \
  --query "Reservations[].Instances[?MetadataOptions.HttpTokens!='required'].[InstanceId,MetadataOptions.HttpTokens,MetadataOptions.HttpPutResponseHopLimit]" --output table

# Instâncias gerenciadas pelo Systems Manager (cobertura de agentes) — somente leitura
aws ssm describe-instance-information --query "InstanceInformationList[].[InstanceId,PingStatus,PlatformName,AgentVersion]" --output table

# Cobertura do Amazon Inspector — somente leitura
aws inspector2 list-coverage --query "coveredResources[].[resourceType,resourceId,scanStatus.statusCode]" --output table
```

## 2. Amazon ECS e AWS Fargate

| Controle | Prática |
|---|---|
| Papéis | **Papel de tarefa** (permissões da aplicação) separado do **papel de execução** (puxar imagens e enviar logs); um papel de tarefa por serviço |
| Isolamento | Fargate executa cada tarefa em ambiente isolado (microVM); no ECS com EC2, proteger os nós (arquivo 1 e pasta 19, arquivo 5) |
| Definição de tarefa | `privileged` falso, `readonlyRootFilesystem` verdadeiro, `user` sem privilégios, `linuxParameters` com capacidades removidas |
| Rede | Modo `awsvpc` (interface de rede por tarefa) com grupos de segurança por serviço; sub-redes privadas; saída controlada |
| Segredos | Referências ao Secrets Manager e ao Parameter Store nas definições de tarefa, em vez de variáveis em texto claro |
| Imagens | ECR privado, assinadas e por resumo (item 4) |
| Detecção | GuardDuty ECS Runtime Monitoring (Fargate e EC2) |
| ECS Exec | Acesso interativo a contêineres: restringir por IAM e **registrar as sessões** (KMS e logs); desabilitar quando não necessário |
| Registros | Driver `awslogs` ou Firelens para destinos centralizados |

```bash
# Definição de tarefa do ECS: privilégios, raiz somente leitura e usuário de cada contêiner — somente leitura
aws ecs describe-task-definition --task-definition servico-extratos \
  --query "taskDefinition.{rede:networkMode, papelTarefa:taskRoleArn, papelExecucao:executionRoleArn, conteineres:containerDefinitions[].{nome:name, privilegiado:privileged, raizSomenteLeitura:readonlyRootFilesystem, usuario:user}}"
```

## 3. Amazon EKS

Os controles gerais estão na pasta 20. No EKS:

| Controle | Prática |
|---|---|
| Acesso ao cluster | **Entradas de acesso** (*access entries*) vinculadas a principais do IAM, com políticas de acesso; o mapa `aws-auth` é o mecanismo legado; sem o grupo `system:masters`; grupos do Identity Center |
| Endpoint do servidor de API | **Privado** ou público restrito a CIDRs; acesso por VPN e bastião |
| Identidade das cargas | **EKS Pod Identity** ou **IRSA**; evitar o papel do nó para cargas; limitar o acesso ao metadados do nó (IMDSv2 e limite de saltos) |
| Registros | Habilitar os **registros do plano de controle** (`api`, `audit`, `authenticator`, `controllerManager` e `scheduler`) |
| Criptografia de Secrets | **Criptografia de envelope** de Secrets com chave KMS do cliente |
| Rede | CNI com políticas de rede (Amazon VPC CNI com políticas de rede, Calico ou Cilium); grupos de segurança por pod, quando necessário |
| Nós | AMIs otimizadas e atualizadas (**Bottlerocket** ou Amazon Linux); grupos de nós gerenciados ou Fargate; substituição periódica |
| Detecção | **GuardDuty EKS Audit Log Monitoring** e **EKS Runtime Monitoring**; Inspector para imagens |
| Admissão | Pod Security, Kyverno ou Gatekeeper (pasta 20, arquivo 4) |
| Versões | Dentro do suporte (suporte padrão e estendido, com custo); calendário de atualizações |

```bash
# EKS: versão, endpoint, CIDRs permitidos, registros do plano de controle, criptografia de Secrets e modo de autenticação — somente leitura
aws eks describe-cluster --name cluster-exemplo --query "cluster.{versao:version, endpointPublico:resourcesVpcConfig.endpointPublicAccess, endpointPrivado:resourcesVpcConfig.endpointPrivateAccess, cidrsPublicos:resourcesVpcConfig.publicAccessCidrs, registros:logging.clusterLogging, criptografia:encryptionConfig, acesso:accessConfig.authenticationMode}"
```

## 4. Amazon ECR

| Controle | Prática |
|---|---|
| Acesso | Políticas de repositório e de IAM mínimas; quem **publica** (pipeline) difere de quem **puxa** (cargas); sem acesso público, exceto para imagens públicas intencionais (ECR Public) |
| Rede | **Endpoints de VPC** do ECR (API e Docker) e do S3 para acesso privado |
| **Imutabilidade de etiquetas** | `imageTagMutability = IMMUTABLE` |
| Varredura | **Varredura aprimorada** (Inspector): ao publicar e **continuamente** |
| Assinatura | **AWS Signer** com **Notation** (ou cosign) e verificação na admissão (pasta 19, arquivo 3) |
| Criptografia | Chave KMS do cliente, quando exigido |
| Ciclo de vida | Políticas de ciclo de vida para remover imagens antigas |
| Replicação | Entre regiões e contas, conforme a residência |
| Cache de imagens públicas | Regras de *pull-through cache* com varredura e aprovação |
| Registros | Eventos do ECR no CloudTrail e no EventBridge |

```bash
# Repositórios do ECR: imutabilidade, varredura ao publicar e criptografia — somente leitura
aws ecr describe-repositories \
  --query "repositories[].[repositoryName,imageTagMutability,imageScanningConfiguration.scanOnPush,encryptionConfiguration.encryptionType]" --output table
```

## 5. AWS Lambda e serverless

Os controles gerais estão na pasta 18, arquivo 4. Na AWS:

| Controle | Prática |
|---|---|
| Papel de execução | **Um por função**, com permissões mínimas por recurso; sem `*` |
| Políticas de invocação (baseadas em recurso) | Restringir quem pode invocar (`aws:SourceArn` e `aws:SourceAccount`); sem invocação pública |
| **URLs de função** | `AuthType = AWS_IAM` (evitar `NONE`, que torna a função invocável publicamente); se pública, com WAF e validação |
| API Gateway | Autorizadores (IAM, Cognito ou Lambda), limitação de taxa e WAF |
| Rede | Funções em VPC apenas quando acessam recursos privados; endpoints de VPC; controle de saída |
| Código e dependências | **Assinatura de código** (AWS Signer) para impedir código não aprovado; varredura de funções e de camadas pelo **Inspector**; SCA no pipeline |
| Segredos | Secrets Manager e Parameter Store, recuperados em tempo de execução; evitar variáveis de ambiente com segredos |
| Concorrência | **Concorrência reservada** e limites, contra abuso e custos |
| Runtimes | Versões suportadas; alertas de descontinuação (pasta 15, arquivo 5) |
| Detecção | GuardDuty Lambda Protection; registros e rastreamento (X-Ray) |
| Camadas | Inventário e controle de quem publica |
| Dados de eventos | Validação de esquema em todos os gatilhos (pasta 18, arquivo 4) |

```bash
# Funções: papel, runtime e VPC — somente leitura
aws lambda list-functions --query "Functions[].[FunctionName,Runtime,Role,VpcConfig.VpcId]" --output table

# URLs de função e tipo de autenticação (NONE = invocável sem autenticação) — somente leitura
aws lambda list-function-url-configs --function-name fn-pdf-gerador --query "FunctionUrlConfigs[].[FunctionUrl,AuthType]" --output table

# Configuração de uma função (papel, assinatura de código e concorrência) — somente leitura
aws lambda get-function-configuration --function-name fn-pdf-gerador \
  --query "{papel:Role, assinatura:CodeSigningConfigArn, concorrenciaReservada:ReservedConcurrentExecutions}" --output table
```

## 6. Outras cargas

| Serviço | Pontos de atenção |
|---|---|
| AWS App Runner e Elastic Beanstalk | Papéis, redes privadas, imagens e segredos; versões da plataforma suportadas |
| AWS Batch e Step Functions | Papéis por tarefa; redes; registros |
| Amazon SageMaker e Bedrock | Redes privadas (VPC), papéis mínimos, criptografia, registros e controle de dados de treinamento e de inferência (pasta 17, arquivo 6) |
| AWS Systems Manager Automation | Documentos e papéis de automação com privilégio mínimo; ações de remediação controladas (pasta 22, arquivo 6) |
| Amazon WorkSpaces e AppStream | Isolamento, MFA e proteção de dados |

## 7. Exemplo prático: padrão de cargas de uma plataforma de pagamentos

| Carga | Controles aplicados |
|---|---|
| Instâncias EC2 legadas | AMI endurecida e assinada, **IMDSv2 obrigatório por política declarativa**, Session Manager sem SSH, Patch Manager e Inspector, GuardDuty Runtime Monitoring, EBS criptografado |
| ECS Fargate (APIs) | Papel de tarefa por serviço, `readonlyRootFilesystem`, usuário sem privilégios, `awsvpc` em sub-redes privadas, segredos do Secrets Manager, GuardDuty ECS Runtime |
| EKS | Endpoint privado, entradas de acesso por grupos do Identity Center, Pod Identity, registros do plano de controle, criptografia de Secrets com KMS, nós Bottlerocket, Kyverno, GuardDuty EKS |
| ECR | Etiquetas imutáveis, varredura aprimorada, assinatura com Notation e verificação na admissão, endpoints de VPC |
| Lambda | Um papel por função, URLs com `AWS_IAM`, assinatura de código, concorrência reservada, Inspector |
| Resultado | 100% das cargas críticas com detecção em execução; 0 instâncias com IMDSv1; 0 funções invocáveis publicamente sem autenticação; pontuação de controles de computação (FSBP) de 58% para 93% | |

## 8. Casos de uso corporativos

- Padrão de segurança por tipo de carga (EC2, ECS, EKS e Lambda), implantado por módulos e construtos seguros por padrão.
- Políticas declarativas e SCPs para IMDSv2, AMIs e instantâneos.
- Integração de GuardDuty, Inspector e Security Hub às cargas, com roteamento aos donos.

## 9. Normas e frameworks relevantes

- AWS FSBP (EC2, ECS, EKS, ECR e Lambda); CIS AWS Foundations Benchmark; CIS Kubernetes Benchmark (EKS)
- NIST SP 800-190; NIST SP 800-53 Rev. 5 (CM, SI e SC); ISO/IEC 27002:2022 (8.7, 8.9 e 8.19)
- Pastas 15, 18, 19 e 20 deste repositório

## 10. Checklist operacional: computação, contêineres e serverless na AWS

- [ ] EC2: AMIs aprovadas, IMDSv2 obrigatório, Session Manager, Patch Manager, Inspector, GuardDuty Runtime e EBS criptografado
- [ ] ECS e Fargate: papéis de tarefa e de execução separados e mínimos, definições de tarefa endurecidas, `awsvpc`, segredos em cofre e ECS Exec controlado
- [ ] EKS: entradas de acesso, endpoint privado, Pod Identity, registros do plano de controle, criptografia de Secrets, nós atualizados e detecção
- [ ] ECR: acesso privado e mínimo, etiquetas imutáveis, varredura contínua, assinatura e verificação na admissão
- [ ] Lambda: papel por função, URLs com `AWS_IAM`, assinatura de código, concorrência reservada, runtimes suportados e Inspector
- [ ] Políticas declarativas e SCPs que impõem os padrões; verificações periódicas de configuração
- [ ] Revisão trimestral dos padrões de cargas

## 11. Referências

- AWS. Amazon EC2 security; Amazon ECS e AWS Fargate security; Amazon EKS Best Practices Guide (Security); Amazon ECR; AWS Lambda security (documentação vigente).
- AWS. Amazon Inspector; AWS Systems Manager.
- Pastas 15, 18, 19, 20 e 21 deste repositório.
