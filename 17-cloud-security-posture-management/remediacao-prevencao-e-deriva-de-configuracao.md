# Remediação, Prevenção e Deriva de Configuração

> **Objetivo pedagógico:** corrigir e evitar desvios de configuração de forma sustentável: priorizar a **correção na origem** (infraestrutura como código e módulos), implantar **barreiras preventivas** (políticas organizacionais, SCPs e Azure Policy), decidir quando a **remediação automática** é segura e quando exige aprovação, detectar e tratar a **deriva** (alterações fora do processo), conduzir correções manuais com rastreabilidade e verificar o resultado.

> **Segurança:** exemplos de políticas preventivas e de remediação alteram configurações. Teste em **contas de laboratório**, em modo de relato quando possível, e implante gradualmente.

## 1. Hierarquia de tratamento

| Camada | Descrição | Exemplo |
|---|---|---|
| 1. Prevenir | Impedir a criação do recurso inseguro | Política organizacional que nega acesso público a armazenamento |
| 2. Corrigir na origem | Alterar o módulo ou o modelo de IaC que gera o desvio | Módulo de armazenamento com bloqueio de acesso público por padrão |
| 3. Remediar automaticamente | Ação automatizada, segura e reversível sobre recursos existentes | Habilitar o bloqueio de acesso público em armazenamentos sem dono de dados públicos |
| 4. Remediar com aprovação | Mudança com risco de impacto, executada após revisão | Fechar uma porta usada por um parceiro |
| 5. Corrigir manualmente | Ação humana, rastreada, para casos complexos | Reestruturar permissões de um papel |
| 6. Aceitar | Exceção formal, com prazo e controles compensatórios | Armazenamento público intencional de arquivos públicos |

**Princípio:** quanto mais acima na hierarquia, menor o esforço contínuo e a recorrência. Corrigir apenas os recursos (camadas 3 a 5) sem tratar a origem e a prevenção gera **retrabalho infinito**.

## 2. Correção na origem

| Prática | Descrição |
|---|---|
| Módulos padronizados e seguros por padrão | Módulos de IaC aprovados (armazenamento, rede, bancos e papéis) com a linha de base embutida |
| Catálogo de produtos aprovados | Serviços e modelos pré-aprovados que as equipes consomem |
| Verificação no pipeline | Análise de IaC e verificação de políticas antes da implantação (arquivo 3) |
| Alterações por *pull request* | Mudanças de infraestrutura revisadas, com verificação automática |
| Análise de causa raiz | Cada achado sistêmico leva à correção do módulo, do padrão ou do processo |
| Comunicação | Informar as equipes sobre novas versões de módulos e prazos de adequação |

## 3. Barreiras preventivas

| Provedor | Mecanismo preventivo | Exemplo |
|---|---|---|
| AWS | Políticas de controle de serviços (SCPs) em nível de organização ou de unidade organizacional | Impedir a desativação do bloqueio de acesso público e das trilhas de auditoria; restringir regiões |
| Azure | Azure Policy com efeito `Deny` | Negar contas de armazenamento com acesso público a blobs |
| Google Cloud | Políticas organizacionais (restrições) | Prevenção de acesso público ao armazenamento; proibição de endereços IP externos em instâncias |
| Todos | Funções de administração segregadas e acesso privilegiado temporário | Reduz o risco de alterações indevidas (pasta 06) |

### Exemplo de SCP (AWS): proteger a configuração de bloqueio de acesso público

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtegerBloqueioDeAcessoPublicoDoS3",
      "Effect": "Deny",
      "Action": [
        "s3:PutAccountPublicAccessBlock",
        "s3:PutBucketPublicAccessBlock"
      ],
      "Resource": "*",
      "Condition": {
        "ArnNotLike": {
          "aws:PrincipalArn": "arn:aws:iam::*:role/papel-plataforma-seguranca"
        }
      }
    }
  ]
}
```

O exemplo é **ilustrativo** e restritivo: bloqueia alterações da configuração de acesso público por qualquer identidade que não seja o papel da plataforma de segurança. **Teste em uma unidade organizacional de laboratório**, defina exceções e fluxo de pedido de mudança, e verifique o impacto em processos legítimos (por exemplo, pipelines que criam buckets com essa configuração) antes de ampliar. Aplique as políticas organizacionais **por etapas**.

## 4. Remediação automática: quando é segura

| Critério | Adequada à automação | Exige aprovação |
|---|---|---|
| Impacto potencial na disponibilidade | Nenhum ou desprezível | Pode interromper serviços ou integrações |
| Reversibilidade | Totalmente reversível, com registro do estado anterior | Difícil de reverter |
| Determinismo | Ação inequívoca | Depende do contexto de negócio |
| Escopo | Claramente definido e limitado | Amplo ou ambíguo |
| Exemplos | Habilitar registros e criptografia onde ausentes; aplicar etiquetas; habilitar bloqueio de acesso público em recursos sem exceção registrada; remover chaves de acesso expostas publicamente (após rotação coordenada) | Fechar portas em uso; remover permissões de papéis usados; alterar regras de rede de produção; excluir recursos |

```mermaid
flowchart TD
    A["Desvio detectado (varredura ou evento)"] --> B{"Há exceção registrada ou o recurso é crítico?"}
    B -- "Sim" --> C["Não automatizar: abrir tíquete para o dono com contexto e prazo"]
    B -- "Não" --> D{"A ação é segura, reversível e determinística?"}
    D -- "Sim" --> E["Remediação automática: registrar o estado anterior, executar, verificar e notificar o dono"]
    D -- "Não" --> F["Remediação com aprovação: propor a ação, solicitar aprovação do dono e janela de mudança"]
    E --> G["Verificação por nova avaliação"]
    F --> G
    C --> G
    G --> H{"Desvio resolvido?"}
    H -- "Sim" --> I["Encerrar e atualizar indicadores"]
    H -- "Não" --> J["Escalar e investigar a causa"]
```

### Cuidados com a automação

| Risco | Controle |
|---|---|
| Interrupção de serviços legítimos | Começar em modo de relato; testar em homologação; exceções registradas; notificação prévia |
| Conflito com a infraestrutura como código (a IaC reverte a correção ou o inverso) | Corrigir na origem; as ações automáticas devem coexistir com o estado declarado (ou apenas abrir *pull requests*) |
| Funções de remediação com privilégios altos | Escopo mínimo por ação; segregação; registro e monitoramento |
| Laços de correção (a automação e a equipe alteram o mesmo recurso) | Controle de concorrência e marcação do recurso corrigido |
| Falta de rastreabilidade | Registrar quem, o quê, quando, estado anterior e motivo |
| Excesso de confiança | Revisões periódicas; amostragem das ações automáticas; botão de desativação de emergência |

### Mecanismos nativos de remediação

| Provedor | Mecanismo |
|---|---|
| AWS | Ações de remediação do AWS Config e do Security Hub com documentos de automação do Systems Manager; regras acionadas por eventos |
| Azure | Tarefas de remediação do Azure Policy (efeitos `DeployIfNotExists` e `Modify`) e *playbooks* de automação |
| Google Cloud | Notificações do Security Command Center com funções e fluxos de automação; políticas organizacionais |
| Código aberto | Cloud Custodian (políticas com ações) e fluxos de automação próprios |

## 5. Deriva de configuração

**Deriva** é a divergência entre o estado declarado (IaC e linha de base) e o estado real, geralmente causada por alterações manuais no console, por correções de emergência ou por automações concorrentes.

| Origem da deriva | Exemplo |
|---|---|
| Alteração manual de emergência | Abertura temporária de uma regra de rede que nunca foi revertida |
| Correção por equipe sem refletir na IaC | Mudança de permissões direto no console |
| Automações concorrentes | Ferramentas que modificam os mesmos recursos |
| Recursos criados fora do pipeline | Contas, redes e serviços criados manualmente |
| Mudanças do provedor | Valores padrão que mudam |

### Detecção de deriva

| Técnica | Descrição |
|---|---|
| Comparação com a IaC | `terraform plan` periódico (com código de saída), detecção de deriva do CloudFormation e equivalentes |
| Eventos de mudança de configuração | Alertas para alterações fora do pipeline, por identidade humana ou por ferramentas não autorizadas (pasta 13) |
| Política que nega alterações fora do pipeline | Prevenção: apenas a identidade do pipeline altera recursos de produção |
| Varredura de postura | Detecta desvios resultantes da deriva |
| Inventário e conciliação | Recursos sem origem na IaC (etiqueta de origem ausente) |

```bash
# Detecção de deriva com Terraform em modo de somente leitura (não aplica mudanças): código de saída 0 = sem diferenças, 1 = erro, 2 = há diferenças
terraform plan -detailed-exitcode -input=false -lock=false -out=plano.tfplan
codigo=$?
if [ "$codigo" -eq 2 ]; then
  echo "Deriva detectada: o ambiente real difere da infraestrutura como código."
  terraform show -no-color plano.tfplan | head -50
elif [ "$codigo" -eq 1 ]; then
  echo "Erro ao executar o plano."
fi
```

Execute a verificação de deriva com um **papel de somente leitura** e com estado remoto protegido. O sinalizador `-lock=false` evita bloquear o estado em uma verificação apenas de leitura; use-o somente nesse cenário.

### Tratamento da deriva

| Situação | Ação |
|---|---|
| Alteração indevida | Reverter ao estado declarado, investigar quem e por quê (pode ser um incidente, pasta 22) |
| Alteração necessária (emergência) | Registrar, refletir na IaC por *pull request* e remover o ajuste manual |
| Alteração recorrente por falta de capacidade do modelo | Corrigir o módulo para atender à necessidade legítima |
| Alterações por ferramentas concorrentes | Definir um único responsável por recurso |
| Medição | Taxa de deriva por conta e por equipe; recursos sem origem em IaC |

## 6. Remediação manual rastreável e verificação

| Prática | Descrição |
|---|---|
| Tíquete com contexto | Recurso, dono, desvio, risco, caminho de ataque, recomendação e prazo |
| Roteamento por dono | Etiquetas e inventário direcionam o achado à equipe correta |
| Janelas e aprovação | Mudanças de impacto com janela e aprovação (pasta 12, arquivo 4) |
| Evidência da correção | Resultado da nova avaliação e registro da alteração |
| Verificação independente | Para críticos e altos (pasta 16) |
| Encerramento automático | O tíquete fecha quando a ferramenta confirma que o desvio foi resolvido |
| Reabertura | Se o desvio retornar (indicador de recorrência) |

## 7. Exemplo prático: do alerta à prevenção

| Etapa | Ação | Resultado |
|---|---|---|
| Alerta | 69 armazenamentos sem bloqueio de acesso público em contas legadas | Desvio crítico recorrente |
| Causa raiz | Contas legadas fora da política organizacional e módulo antigo sem a configuração | Tratar origem e prevenção |
| Correção na origem | Módulo de armazenamento atualizado, com bloqueio por padrão | Novos recursos já nascem corretos |
| Prevenção | Política organizacional em todas as contas, com exceção formal | Novos desvios impedidos |
| Remediação automática | Habilitação do bloqueio nos 61 recursos sem exceção e sem acesso público legítimo (após verificação de acessos), com registro do estado anterior | 61 corrigidos em 2 dias, sem incidentes |
| Remediação com aprovação | 8 recursos com acessos públicos em uso: revisão com os donos, migração para entrega por distribuição de conteúdo e depois bloqueio | Concluída em 3 semanas |
| Deriva | Verificação diária por plano do Terraform e alerta de alterações fora do pipeline | 4 alterações manuais detectadas no primeiro mês e revertidas ou refletidas na IaC |
| Resultado | Desvio eliminado e mantido por prevenção; recorrência zero em 6 meses | |

## 8. Casos de uso corporativos

- Biblioteca de módulos seguros e políticas organizacionais como barreira preventiva.
- Catálogo de ações de remediação classificadas por segurança (automáticas, com aprovação e manuais).
- Monitoramento contínuo de deriva e de recursos sem origem em IaC.

## 9. Normas e frameworks relevantes

- NIST SP 800-53 Rev. 5 (CM-2, CM-3 controle de mudanças, CM-6 e SI-2); NIST SP 800-128; NIST SP 800-137
- ISO/IEC 27002:2022 (8.9, gestão de configuração; 8.32, gestão de mudanças); CIS Controls v8.1 (controle 4)
- Documentação de SCPs, Azure Policy, políticas organizacionais do Google Cloud, AWS Config, Terraform e Cloud Custodian

## 10. Checklist operacional: remediação, prevenção e deriva

- [ ] Hierarquia de tratamento adotada: prevenir, corrigir na origem, remediar e aceitar
- [ ] Módulos de IaC seguros por padrão e verificação no pipeline
- [ ] Barreiras preventivas em nível de organização, implantadas em etapas, testadas e com fluxo de exceção
- [ ] Remediação automática apenas para ações seguras, reversíveis e determinísticas, com registro do estado anterior e notificação
- [ ] Remediação com aprovação e janela para ações de impacto
- [ ] Funções de remediação com privilégio mínimo, segregação e monitoramento; botão de desativação de emergência
- [ ] Detecção de deriva por comparação com IaC e por eventos fora do pipeline; recursos sem origem em IaC monitorados
- [ ] Tratamento de deriva: reverter, refletir na IaC e investigar quando for indevida
- [ ] Verificação por nova avaliação, encerramento com evidência e indicador de recorrência
- [ ] Revisão trimestral das ações automatizadas e das barreiras

## 11. Referências

- Souppaya, M.; Scarfone, K. NIST SP 800-128. 2011.
- HashiCorp. Terraform: `terraform plan` e detecção de deriva (documentação).
- Amazon Web Services. Service Control Policies e AWS Config remediation; Microsoft. Azure Policy remediation; Google Cloud. Organization Policy constraints (documentação vigente).
- Cloud Custodian (documentação).
- Pastas 06, 12, 13, 21 e 22 deste repositório.
