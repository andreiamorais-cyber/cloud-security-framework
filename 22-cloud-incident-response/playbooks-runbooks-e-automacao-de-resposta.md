# Playbooks, Runbooks e Automação de Resposta

> **Objetivo pedagógico:** padronizar e acelerar a resposta: distinguir **playbooks** (o que decidir) de **runbooks** (como executar), estruturar a **biblioteca de playbooks** por cenário, definir **níveis de automação** (enriquecimento, notificação, contenção com aprovação e contenção automática segura), construir **automações orientadas a eventos** nos provedores, aplicar um **exemplo de contenção automática de uma instância** com modo de teste, tratar a **segurança da própria automação** e testar e manter os playbooks.

> **Segurança:** a automação de resposta tem **poder de alterar o ambiente** e é, ela própria, um alvo. O exemplo abaixo altera recursos: use **primeiro com o modo de teste** e em **conta de laboratório**, com privilégios mínimos e registro. Os identificadores são fictícios.

## 1. Playbook e runbook

| Termo | Definição | Conteúdo |
|---|---|---|
| Playbook | Guia de resposta para um **tipo de incidente**, com fluxo de decisões, papéis e critérios | Gatilho, triagem, decisões, contenção, erradicação, recuperação, comunicação e encerramento |
| Runbook | Procedimento **operacional passo a passo** para uma tarefa específica | Comandos, ferramentas, parâmetros e verificações (por exemplo, "isolar uma instância") |
| Automação (SOAR) | Execução automatizada de etapas de playbooks e de runbooks | Fluxos, integrações e aprovações |

## 2. Biblioteca de playbooks

| Playbook | Gatilhos típicos |
|---|---|
| Credenciais ou chaves comprometidas | Uso anômalo de chave, segredo exposto |
| Papel ou sessão comprometida | Assunção de papel incomum, token usado fora do contexto |
| Conta de administrador ou de locatário comprometida | Alteração de políticas de administração, login de risco |
| Carga comprometida (VM, contêiner, pod ou função) | Detecção em execução, mineração, web shell |
| Armazenamento ou banco exposto | Política pública, achado de postura, aviso externo |
| Cryptojacking e abuso de recursos | Pico de custo, instâncias em regiões não usadas |
| Ransomware e destruição de dados | Criptografia em massa, exclusão de backups ou de chaves |
| Phishing e comprometimento de conta de SaaS | Login de risco, regras de caixa de correio |
| Pipeline ou cadeia de suprimentos comprometida | Alteração de fluxos, imagem não assinada, segredo do CI exposto |
| Exfiltração de dados | Volume anômalo de leitura ou de transferência |
| Negação de serviço | Picos de tráfego, esgotamento de recursos |
| Incidente no provedor ou em terceiro | Aviso do provedor ou do fornecedor |
| Incidente de privacidade | Dados pessoais envolvidos (integração com a gestão de privacidade) |

### Estrutura de um playbook

| Seção | Conteúdo |
|---|---|
| Identificação | Nome, versão, dono, data da última revisão e testes |
| Escopo e gatilhos | Quando usar; detecções associadas (pasta 13, arquivo 4) |
| Severidade e escalonamento | Critérios iniciais e de reclassificação |
| Papéis | Quem executa e quem decide |
| Pré-requisitos | Acessos, ferramentas e informações |
| Triagem | Perguntas, consultas e critérios de falso positivo |
| Contenção | Ações por tipo de recurso, com decisões (aprovação, impacto) |
| Preservação de evidências | O que capturar antes de agir (pasta 23) |
| Erradicação e recuperação | Passos e critérios |
| Comunicação | Quem avisar, quando e como (arquivo 5) |
| Encerramento e lições | Critérios e revisão pós-incidente |
| Referências | Runbooks, consultas e contatos |

## 3. Níveis de automação

| Nível | Descrição | Exemplos | Risco |
|---|---|---|---|
| 1. Enriquecimento | Coleta de contexto sem alterar o ambiente | Dono do recurso, histórico da identidade, reputação do endereço, criticidade | Baixo |
| 2. Notificação e orquestração | Abertura de tíquetes, convocação da equipe, atribuição e comunicação | Criar o incidente, avisar o plantão e o dono | Baixo |
| 3. Contenção com aprovação | A automação **propõe** e executa após aprovação humana | Isolar instância, desativar chave, revogar sessões | Moderado: aprovação em minutos |
| 4. Contenção automática segura | Ações **seguras, reversíveis e determinísticas**, executadas automaticamente em casos de alta confiança, com notificação | Isolar instância com mineração confirmada; bloquear acesso público de um armazenamento sem exceção registrada | Moderado: exige critérios, exceções e testes |
| 5. Autocorreção ampla | Ações que alteram o ambiente de forma ampla e irreversível sem supervisão | Excluir recursos, alterar políticas de produção | **Alto: evitar** |

```mermaid
flowchart TD
    A["Alerta de alta confiança (por exemplo, achado de detecção)"] --> B["Nível 1: enriquecer (dono, criticidade, exceções, histórico)"]
    B --> C["Nível 2: abrir incidente e notificar o plantão e o dono"]
    C --> D{"Recurso protegido ou crítico, ou ação de impacto?"}
    D -- "Sim" --> E["Nível 3: propor a ação e aguardar aprovação humana"]
    D -- "Não, e ação segura, reversível e determinística" --> F["Nível 4: executar a contenção automática, preservar evidências e notificar"]
    E --> G["Executar após aprovação; registrar"]
    F --> G
    G --> H["Verificar o resultado e escalar se falhar"]
```

**Princípios:** automatizar **primeiro o que é seguro e reversível**; manter **exceções** (recursos protegidos); **registrar tudo**; **testar** regularmente; permitir **desativação de emergência**; e **nunca** substituir a decisão humana em ações de grande impacto.

## 4. Automação orientada a eventos nos provedores

| Provedor | Componentes típicos |
|---|---|
| AWS | Achados do GuardDuty e do Security Hub, regras do EventBridge, funções Lambda e fluxos do Step Functions; documentos de automação do Systems Manager |
| Azure | Alertas do Defender for Cloud e do Microsoft Sentinel, regras de automação e playbooks com Logic Apps; funções do Azure |
| Google Cloud | Notificações do Security Command Center, Pub/Sub e Cloud Functions ou Cloud Run; fluxos de trabalho |
| Multinuvem | Plataformas SOAR e orquestração no SIEM |

## 5. Exemplo: contenção automática de uma instância (AWS Lambda, ilustrativo)

A função responde a um **achado do GuardDuty** (por exemplo, indicação de mineração ou de comunicação com destino malicioso) em uma instância EC2: respeita exceções, **preserva evidências** (instantâneos), **isola** a instância (grupo de quarentena) e **marca** o recurso. Opera por padrão em **modo de teste** (`DryRun`).

```python
# Exemplo ilustrativo de contenção automática de uma instância EC2 a partir de um achado do GuardDuty (AWS Lambda, Python)
# Teste primeiro com MODO_TESTE=true (DryRun) em conta de laboratório. Ajuste permissões ao mínimo necessário.
import os
import boto3
from botocore.exceptions import ClientError

ec2 = boto3.client("ec2")
SG_QUARENTENA = os.environ["SG_QUARENTENA"]
MODO_TESTE = os.environ.get("MODO_TESTE", "true").lower() == "true"


def executar(chamada, **parametros):
    """Executa a chamada; em modo de teste, o sucesso de uma chamada DryRun é sinalizado por uma exceção específica."""
    try:
        return chamada(DryRun=MODO_TESTE, **parametros)
    except ClientError as erro:
        if erro.response["Error"]["Code"] == "DryRunOperation":
            return {"dry_run": "permitido"}
        raise


def handler(event, context):
    detalhe = event.get("detail", {})
    id_instancia = detalhe.get("resource", {}).get("instanceDetails", {}).get("instanceId")
    if not id_instancia:
        return {"acao": "ignorado", "motivo": "achado sem instancia EC2"}

    instancia = ec2.describe_instances(InstanceIds=[id_instancia])["Reservations"][0]["Instances"][0]
    etiquetas = {t["Key"]: t["Value"] for t in instancia.get("Tags", [])}

    # Exceção: recursos protegidos não são contidos automaticamente (abrir tíquete para decisão humana)
    if etiquetas.get("contencao-automatica") == "proibida":
        return {"acao": "ignorado", "motivo": "instancia protegida", "instancia": id_instancia}

    resultado = {"instancia": id_instancia, "modo_teste": MODO_TESTE, "snapshots": []}

    # 1) Preservar evidências: instantâneo de cada volume
    for mapeamento in instancia.get("BlockDeviceMappings", []):
        if "Ebs" in mapeamento:
            id_volume = mapeamento["Ebs"]["VolumeId"]
            snap = executar(
                ec2.create_snapshot,
                VolumeId=id_volume,
                Description=f"Evidencia de incidente - instancia {id_instancia}",
                TagSpecifications=[{
                    "ResourceType": "snapshot",
                    "Tags": [{"Key": "incidente", "Value": "true"}, {"Key": "origem", "Value": id_instancia}],
                }],
            )
            resultado["snapshots"].append(snap.get("SnapshotId", "dry-run"))

    # 2) Isolar: substituir os grupos de segurança pelo grupo de quarentena
    executar(ec2.modify_instance_attribute, InstanceId=id_instancia, Groups=[SG_QUARENTENA])

    # 3) Marcar o recurso para identificação e acompanhamento
    executar(ec2.create_tags, Resources=[id_instancia], Tags=[{"Key": "incidente", "Value": "em-contencao"}])

    resultado["acao"] = "contida"
    return resultado
```

| Aspecto do exemplo | Boa prática demonstrada |
|---|---|
| Modo de teste (`DryRun`) | Validar permissões e fluxo sem alterar o ambiente |
| Exceção por etiqueta | Evitar conter recursos protegidos sem decisão humana |
| Preservar antes de isolar | Instantâneos antes da mudança de rede |
| Ação reversível | Isolar por grupo de segurança, em vez de encerrar ou excluir |
| Marcação | Rastreabilidade e acompanhamento |

**Limitações e cuidados:** (1) as **conexões já estabelecidas** podem continuar em grupos de segurança com estado; (2) a função precisa das permissões **mínimas** (`ec2:DescribeInstances`, `ec2:CreateSnapshot`, `ec2:ModifyInstanceAttribute` e `ec2:CreateTags`, restritas por etiquetas e por região); (3) trate **falhas e novas tentativas** com idempotência; (4) **notifique** a equipe e abra o incidente; (5) a identidade dos achados do GuardDuty não substitui a **triagem humana** para recursos críticos; (6) para contêineres e Kubernetes, use ações equivalentes (pastas 19 e 20).

## 6. Segurança da automação

| Risco | Controle |
|---|---|
| A automação com privilégios amplos é um alvo | Privilégios mínimos, por ação; funções separadas por tipo de ação |
| Acionamento indevido (eventos forjados ou abusados) | Validar a origem e o conteúdo dos eventos; restringir quem pode publicar eventos |
| Automação que causa interrupções | Critérios, exceções, aprovação para impacto, limites de taxa e botão de desativação |
| Laços de resposta (a automação e o atacante ou a equipe alteram o mesmo recurso) | Controle de concorrência, marcação e idempotência |
| Código e configuração sem controle | Versionar em repositório, revisar e implantar por pipeline (pasta 21) |
| Segredos e credenciais da automação | Cofres e identidades de carga; sem chaves estáticas |
| Falta de registros | Registrar cada ação (quem, o quê, quando e resultado) e enviar ao SIEM |
| Falhas silenciosas | Alertas quando a automação falha ou não executa |
| Dependência excessiva | Procedimentos manuais documentados para quando a automação não estiver disponível |

## 7. Testes e manutenção dos playbooks

| Prática | Descrição |
|---|---|
| Testes em exercícios | Usar os playbooks em exercícios de mesa e técnicos; registrar o que falhou |
| Testes de automação | Em laboratório, com o modo de teste, com cenários positivos e negativos |
| Equipe roxa | Validar que as detecções acionam os playbooks e que as ações funcionam (pasta 16, arquivo 5) |
| Revisão periódica | Pelo menos semestral, e após cada incidente relevante |
| Controle de versão | Playbooks e automações versionados, com histórico e responsável |
| Métricas | Tempo de execução, taxa de sucesso, intervenções manuais e falsos acionamentos |
| Simplicidade | Playbooks curtos e acionáveis; detalhes técnicos nos runbooks |

## 8. Exemplo prático: biblioteca de playbooks e automação de uma plataforma

| Item | Antes | Depois |
|---|---|---|
| Playbooks | Documento genérico de 40 páginas | 12 playbooks por cenário, com fluxos de decisão e runbooks por provedor |
| Triagem | Manual, com consultas individuais | Enriquecimento automático (dono, criticidade, histórico e exceções) em todos os alertas |
| Contenção | Manual, por acesso individual | Contenção automática segura para 4 cenários (mineração, armazenamento público, instância com detecção confirmada e chave exposta publicamente), com exceções e notificação; aprovação para o restante |
| Segurança da automação | Funções com permissões amplas | Privilégios mínimos por ação, registros no SIEM e botão de desativação |
| Testes | Nenhum | Testes trimestrais em laboratório; exercícios semestrais |
| Resultado | Tempo médio de contenção de 4 horas para 18 minutos nos cenários automatizados; nenhum impacto indevido em produção em 12 meses | |

## 9. Casos de uso corporativos

- Biblioteca de playbooks versionada, com dono e ciclo de revisão.
- Plataforma SOAR integrada ao SIEM e aos serviços de detecção dos provedores.
- Programa de automação de resposta com critérios de segurança, exceções e testes.

## 10. Normas e frameworks relevantes

- NIST SP 800-61 (procedimentos e ferramentas); NIST SP 800-53 Rev. 5 (IR-4, IR-8, SI-4 e AU-6); ISO/IEC 27035-2
- ISO/IEC 27002:2022 (5.24, 5.26 e 8.16); CIS Controls v8.1 (controle 17); MITRE ATT&CK for Cloud
- Documentação de EventBridge, Lambda, Step Functions, Logic Apps, Microsoft Sentinel, Cloud Functions e plataformas SOAR

## 11. Checklist operacional: playbooks e automação

- [ ] Biblioteca de playbooks por cenário, com dono, versão, gatilhos, decisões e runbooks
- [ ] Níveis de automação definidos, com critérios para contenção automática segura e exceções para recursos protegidos
- [ ] Automação com privilégios mínimos, registros no SIEM, alertas de falha e botão de desativação
- [ ] Automações em modo de teste antes da produção; testadas em laboratório e em exercícios
- [ ] Preservação de evidências antes de ações de contenção; ações reversíveis preferidas
- [ ] Aprovação humana para ações de impacto e para recursos críticos
- [ ] Código e configuração da automação versionados, revisados e implantados por pipeline
- [ ] Procedimentos manuais documentados para a indisponibilidade da automação
- [ ] Métricas de execução acompanhadas; revisão semestral e após cada incidente relevante

## 12. Referências

- Amazon Web Services. AWS Security Incident Response Guide; documentação de GuardDuty, EventBridge e Lambda.
- Microsoft. Microsoft Sentinel (playbooks e regras de automação) (documentação).
- Google Cloud. Security Command Center (notificações e respostas) (documentação).
- Pastas 13, 16, 18, 19, 20 e 21 deste repositório.
