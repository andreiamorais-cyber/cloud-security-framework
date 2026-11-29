# Funções Sem Servidor e Serviços Gerenciados

> **Objetivo pedagógico:** proteger cargas **sem servidor** e **gerenciadas**, em que não há host para o cliente administrar: entender o novo modelo de responsabilidade, identificar as ameaças específicas (injeção por eventos, permissões excessivas, dependências, segredos e exposição), aplicar controles de identidade, de entrada, de saída, de código e de registros, usar os recursos de detecção dos provedores, tratar contêineres sem servidor, plataformas de aplicações e bancos gerenciados, e verificar a configuração com comandos de leitura.

> **Segurança:** os comandos são de leitura, com identificadores fictícios. Confirme a sintaxe e as permissões na documentação vigente.

## 1. O modelo sem servidor

| Aspecto | Efeito na segurança |
|---|---|
| Sem servidor para administrar | O provedor corrige o sistema operacional e o ambiente de execução; **o cliente mantém o código, as dependências, a identidade, a configuração e a rede** |
| Execução efêmera e escalável | Sem agentes tradicionais; detecção por registros, rastreamento e serviços do provedor |
| Orientado a eventos | Cada gatilho é uma **entrada** a ser validada e autenticada |
| Muitas funções pequenas | Grande número de identidades e de permissões a gerenciar |
| Integração profunda com serviços | A segurança depende das permissões entre serviços |
| Cobrança por uso | Abuso e ataques de volume impactam custos (negação de carteira) |

## 2. Ameaças específicas

| Ameaça | Descrição | Mitigação principal |
|---|---|---|
| Injeção por eventos | Entradas maliciosas em eventos de API, de filas, de armazenamento ou de notificações exploram falhas de validação | Validação de esquema e de tipos; sanitização; bibliotecas atualizadas |
| Permissões excessivas | Papel da função com acesso amplo a dados e a serviços | Um papel por função, com privilégio mínimo (item 3) |
| Dependências vulneráveis ou maliciosas | Pacotes e camadas comprometidos | SCA, fixação, repositório interno e SBOM (pasta 15, arquivo 6) |
| Segredos expostos | Chaves em código, em variáveis de ambiente em texto claro ou em registros | Cofre de segredos; recuperação em tempo de execução (arquivo 6) |
| Exposição indevida | Função invocável publicamente sem autenticação | Autenticação no gateway ou na função; políticas de recurso |
| Negação de serviço e de carteira | Invocações em massa que esgotam cotas e elevam custos | Limites de concorrência, de taxa e alertas de custos |
| Persistência e abuso de camadas | Camadas ou funções alteradas para execução maliciosa | Assinatura de código; controle de alterações; monitoramento |
| Dados em registros e em variáveis | Informações sensíveis em logs e em contexto | Mascaramento; retenção; acesso restrito |
| Ambientes de execução em fim de vida | Sem correções de segurança | Inventário e migração (pasta 15, arquivo 5) |

## 3. Identidade e permissões: um papel por função

| Prática | Descrição |
|---|---|
| Papel dedicado por função | Evitar papéis compartilhados e amplos |
| Ações e recursos mínimos | Permitir apenas as ações necessárias nos recursos específicos (por exemplo, um prefixo de armazenamento) |
| Condições | Restringir por contexto (origem, etiqueta e conta) |
| Políticas de recurso | Controlar quem pode **invocar** a função e de onde |
| Revisão por uso real | Reduzir permissões com base nos registros de acesso (pasta 17, arquivo 6) |
| Sem chaves de longa duração | Credenciais temporárias fornecidas pela plataforma |

### Exemplo de política de privilégio mínimo para uma função (AWS)

A função gera PDFs: lê objetos de um prefixo de entrada e grava em um prefixo de saída; não acessa mais nada.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LerEntrada",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::bucket-extratos-exemplo/entrada/*"
    },
    {
      "Sid": "GravarSaida",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::bucket-extratos-exemplo/saida/*"
    },
    {
      "Sid": "RegistrosDaFuncao",
      "Effect": "Allow",
      "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:*:111122223333:log-group:/aws/lambda/fn-pdf-gerador:*"
    }
  ]
}
```

Os nomes de bucket, o número da conta e o grupo de registros são **fictícios**. Se a função usar chaves gerenciadas pelo cliente, acrescente apenas as permissões necessárias à chave específica.

## 4. Validação de entradas

```python
# Exemplo ilustrativo de validação de entrada em uma função (Python): valida o formato antes de processar
import json
import re

PADRAO_ID_EXTRATO = re.compile(r"^[A-Za-z0-9\-]{8,36}$")

def resposta(codigo: int, mensagem: str) -> dict:
    return {"statusCode": codigo, "body": json.dumps({"mensagem": mensagem})}

def handler(event, context):
    try:
        corpo = json.loads(event.get("body") or "{}")
    except json.JSONDecodeError:
        return resposta(400, "Corpo inválido")

    id_extrato = corpo.get("id_extrato")
    if not isinstance(id_extrato, str) or not PADRAO_ID_EXTRATO.fullmatch(id_extrato):
        return resposta(400, "Identificador inválido")

    # A autorização por objeto (o titular autenticado é dono do extrato) deve ser verificada aqui,
    # com a identidade vinda do autorizador do gateway, e nunca com dados enviados pelo cliente.
    return resposta(202, "Solicitação aceita")
```

Valide **todos os gatilhos** (API, filas, armazenamento e notificações), e não apenas as requisições HTTP: eventos internos também podem conter dados controlados por atacantes. Use esquemas formais (por exemplo, JSON Schema) e limites de tamanho.

## 5. Exposição, entrada e saída

| Tema | Controles |
|---|---|
| Entrada | Autenticação e autorização no gateway ou no próprio serviço; WAF para APIs públicas; limites de taxa e de corpo; funções internas sem exposição pública |
| Políticas de invocação | Restringir quem invoca (identidades específicas ou serviços); evitar invocação pública sem autenticação |
| Saída | Restrição de saída da função para destinos necessários (rede privada com controle de saída, quando aplicável) |
| Acesso a recursos privados | Integração com redes privadas e pontos de extremidade privados para bancos e serviços internos |
| Limites | Concorrência reservada, tempo máximo de execução e memória adequados, para limitar abuso e custos |
| Alertas de custos | Alerta de picos de invocações e de custo (pasta 13) |

```bash
# AWS: configuração de uma função (papel, ambiente de execução, variáveis, VPC e assinatura de código) e política de invocação — somente leitura
aws lambda get-function-configuration --function-name fn-pdf-gerador \
  --query "{papel:Role, runtime:Runtime, vpc:VpcConfig.VpcId, assinatura:CodeSigningConfigArn, concorrenciaReservada:ReservedConcurrentExecutions}" --output table
aws lambda get-policy --function-name fn-pdf-gerador --query Policy --output text

# AWS: URLs de função e tipo de autenticação (NONE indica invocação pública sem autenticação) — somente leitura
aws lambda list-function-url-configs --function-name fn-pdf-gerador --query "FunctionUrlConfigs[].[FunctionUrl,AuthType]" --output table

# Google Cloud: configuração de entrada e autenticação de um serviço do Cloud Run — somente leitura
gcloud run services describe servico-extratos --region=REGIAO \
  --format="value(spec.template.spec.serviceAccountName, metadata.annotations['run.googleapis.com/ingress'])"
gcloud run services get-iam-policy servico-extratos --region=REGIAO
```

Se a política de invocação do Cloud Run listar `allUsers`, o serviço é publicamente invocável: confirme se é intencional.

## 6. Código, dependências e segredos

| Tema | Controles |
|---|---|
| Código assinado | Assinatura de código das funções (por exemplo, AWS Signer com configuração de assinatura de código) e verificação na implantação |
| Dependências | SCA, fixação de versões, atualização automática e repositório interno (pasta 15, arquivo 6) |
| Camadas | Inventário das camadas compartilhadas; controle de quem pode publicar versões |
| Segredos | Cofre de segredos recuperado em tempo de execução com a identidade da função; evitar variáveis de ambiente em texto claro; **rotação** (pasta 10) |
| Registros | Sem dados sensíveis; retenção definida; acesso restrito |
| Versões e aliases | Implantação por versões imutáveis e aliases controlados; revisão e aprovação de mudanças |

## 7. Contêineres sem servidor, PaaS e serviços gerenciados

| Tipo | Foco da proteção |
|---|---|
| Contêineres sem servidor (Fargate, Container Apps e Cloud Run) | Imagem mínima e assinada; identidade por tarefa ou serviço; rede privada; sem privilégios; limites de recursos; detecção por serviços do provedor |
| Plataformas de aplicações (App Service, Beanstalk e App Engine) | Versões de runtime suportadas; HTTPS obrigatório; autenticação integrada; restrições de acesso por origem; identidade gerenciada; segredos em cofre |
| Bancos de dados gerenciados | Acesso privado (sem endereço público); autenticação por identidade quando disponível; criptografia com chaves do cliente; auditoria de consultas; versões suportadas e janelas de manutenção |
| Filas, tópicos e fluxos | Políticas de acesso mínimas; criptografia; validação das mensagens; filas de mensagens mortas protegidas |
| Armazenamento de objetos | Bloqueio de acesso público; políticas por prefixo; registros de acesso (pasta 09) |
| Serviços de IA e de análise | Acessos mínimos; dados de entrada e saída protegidos; registros |

## 8. Detecção em cargas sem servidor

| Fonte | Uso |
|---|---|
| Registros e métricas da função | Erros, tempos e padrões de invocação anômalos |
| Rastreamento distribuído | Sequência de chamadas entre serviços |
| Registros do plano de controle | Alterações de código, de permissões e de gatilhos (pasta 13) |
| Serviços de detecção dos provedores | Por exemplo, a proteção de Lambda do GuardDuty (monitoramento de atividade de rede das funções), Defender for App Service e Security Command Center |
| Alertas de custo e de uso | Picos que podem indicar abuso |
| Registros do gateway de API | Padrões de abuso, de varredura e de força bruta |

Detecções úteis: **alteração de código ou de camadas de função em produção fora do pipeline**; **adição de gatilhos públicos**; **mudança de papéis**; **picos de invocações**; **conexões de saída para destinos incomuns**.

## 9. Exemplo prático: endurecimento de funções de um sistema de extratos

| Item | Antes | Depois |
|---|---|---|
| Papéis | Papel compartilhado com acesso a todo o armazenamento | Um papel por função, limitado a prefixos |
| Entrada | Função com URL pública sem autenticação | Invocação somente por gateway com autorizador; função sem URL pública |
| Validação | Sem validação de esquema em eventos de filas | Esquema formal em todos os gatilhos |
| Segredos | Chaves de integração em variáveis de ambiente em texto claro | Cofre de segredos com rotação |
| Dependências | Versões não fixadas; 2 críticas conhecidas | Fixadas e atualizadas automaticamente; 0 críticas |
| Runtime | 3 funções em ambiente de execução próximo da descontinuação | Migradas, com alertas antecipados |
| Controle de abuso | Sem limites | Concorrência reservada e alerta de picos de custo |
| Código | Implantações manuais | Pipeline com assinatura de código e alerta para alterações fora dele |
| Resultado | 11 achados altos e críticos eliminados; superfície de entrada pública reduzida em 85% | |

## 10. Casos de uso corporativos

- Padrão de segurança para funções sem servidor, com módulos de IaC seguros por padrão.
- Verificação contínua de políticas de invocação, de papéis e de runtimes.
- Detecção de alterações de funções fora do pipeline.

## 11. Normas e frameworks relevantes

- OWASP Serverless Top 10; OWASP API Security Top 10; NIST SP 800-204 (série de segurança de microsserviços e de APIs); NIST SP 800-53 Rev. 5 (AC-6, SI-10 validação de entradas e SC-7)
- ISO/IEC 27002:2022 (8.3, 8.26 e 8.28); CIS Controls v8.1 (controles 3, 6 e 16); CSA CCM v4 (AIS e IAM)
- Documentação de AWS Lambda, Azure Functions, Google Cloud Functions e Cloud Run

## 12. Checklist operacional: funções e serviços gerenciados

- [ ] Inventário de funções, de contêineres sem servidor e de serviços gerenciados, com dono, runtime e criticidade
- [ ] Um papel por função, com privilégio mínimo e condições; políticas de invocação restritas
- [ ] Autenticação e autorização nas entradas; WAF e limites de taxa em APIs públicas
- [ ] Validação de esquema em todos os gatilhos, e não apenas em requisições HTTP
- [ ] Segredos em cofre, com rotação; sem dados sensíveis em registros
- [ ] Dependências fixadas e atualizadas; assinatura de código e implantação apenas por pipeline
- [ ] Runtimes suportados, com alertas de descontinuação
- [ ] Limites de concorrência e alertas de custo
- [ ] Bancos e serviços gerenciados com acesso privado, criptografia e auditoria
- [ ] Detecção de alterações fora do pipeline, de novos gatilhos públicos e de picos de uso

## 13. Referências

- OWASP. Serverless Top 10 e API Security Top 10.
- Documentação de AWS Lambda (políticas de recurso, assinatura de código e URLs de função), Azure Functions e Google Cloud Run (versões vigentes).
- Souppaya, M. et al. NIST SP 800-204 e 800-204A. 2019 e 2020.
- Pastas 06, 09, 10, 13, 15 e 17 deste repositório.
