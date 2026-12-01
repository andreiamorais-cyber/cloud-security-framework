# Contenção, Erradicação e Recuperação por Cenário

> **Objetivo pedagógico:** conter, erradicar e recuperar incidentes de nuvem com método: aplicar os **princípios de contenção** (rápida, proporcional e que preserve evidências), seguir **roteiros por cenário** (credenciais e chaves, papéis e sessões, cargas, armazenamento exposto, conta administrativa, mineração, ransomware, SaaS e provedor de identidade, pipeline e negação de serviço), executar a **caça a persistência**, recuperar com segurança e validar o encerramento.

> **Segurança:** os comandos que **alteram o estado** estão sinalizados e devem ser usados em **incidentes autorizados** (sob decisão do líder de incidente) ou em **laboratório**. Antes de conter, **preserve as evidências** necessárias (pasta 23). Os identificadores são fictícios.

## 1. Princípios de contenção

| Princípio | Descrição |
|---|---|
| Proporcionalidade e velocidade | Conter na medida do risco; dano em andamento exige ação imediata |
| Contenção em duas etapas | **Curto prazo**: interromper o dano (por exemplo, desativar a chave); **longo prazo**: soluções sustentáveis enquanto se investiga (por exemplo, isolar o segmento) |
| Preservar evidências | Capturar registros, instantâneos e configurações **antes** de excluir ou reconstruir |
| Conter a identidade primeiro | Em nuvem, o atacante age por credenciais: desativar chaves, revogar sessões e rotacionar segredos |
| Evitar alertar o atacante, quando possível e seguro | Em investigações prolongadas, coordenar a contenção para ser abrangente e simultânea; não à custa de dano contínuo |
| Autoridade de decisão | Ações de impacto (desligar um serviço crítico) com aprovação do líder de incidente |
| Registrar | Cada ação com responsável, horário e motivo |
| Reversibilidade | Preferir ações reversíveis (isolar em vez de excluir) |
| Considerar a continuidade | Alinhar com o negócio os impactos da contenção |

```mermaid
flowchart TD
    A["Comprometimento confirmado ou provável"] --> B["Há dano em andamento (exfiltração, destruição ou custos)?"]
    B -- "Sim" --> C["Contenção imediata da identidade e do recurso, com preservação mínima de evidências"]
    B -- "Não" --> D["Planejar a contenção abrangente: mapear identidades, recursos e persistência"]
    C --> E["Preservar evidências (pasta 23)"]
    D --> E
    E --> F["Contenção coordenada: identidades, rede e cargas"]
    F --> G["Erradicação: remover persistência, corrigir a causa e rotacionar credenciais"]
    G --> H["Recuperação: restaurar ou reconstruir com segurança e monitorar de forma reforçada"]
    H --> I["Validação e encerramento; lições aprendidas"]
```

## 2. Roteiros por cenário

### 2.1 Chave de acesso ou credencial de usuário de serviço comprometida

| Fase | Ações |
|---|---|
| Contenção | Desativar a chave; revogar sessões ativas; se necessário, aplicar política de negação à identidade |
| Preservação | Exportar os registros de uso da chave; registrar a configuração da identidade |
| Escopo | Identificar tudo que a chave fez e quais recursos criou (arquivo 3) |
| Erradicação | Remover recursos e identidades criados pelo atacante; remover persistência; rotacionar **todos** os segredos acessíveis pela identidade; corrigir a origem do vazamento (repositório, imagem ou registro) |
| Recuperação | Emitir novas credenciais (de preferência por federação, sem chaves estáticas); monitorar a identidade |
| Validação | Sem atividade anômala por 7 a 14 dias; revisão de permissões |

```bash
# AWS — ALTERA o estado (somente em incidente autorizado ou laboratório)
aws iam update-access-key --user-name usuario-ci-02 --access-key-id ID_DA_CHAVE --status Inactive
aws iam attach-user-policy --user-name usuario-ci-02 --policy-arn arn:aws:iam::aws:policy/AWSDenyAll

# AWS — somente leitura: chaves e políticas associadas à identidade
aws iam list-access-keys --user-name usuario-ci-02
aws iam list-attached-user-policies --user-name usuario-ci-02
aws iam list-user-policies --user-name usuario-ci-02

# Google Cloud — ALTERA o estado: desabilitar a conta de serviço e excluir uma chave específica
gcloud iam service-accounts disable sa-integracao@ID-DO-PROJETO.iam.gserviceaccount.com
gcloud iam service-accounts keys delete ID_DA_CHAVE --iam-account=sa-integracao@ID-DO-PROJETO.iam.gserviceaccount.com
```

A política gerenciada `AWSDenyAll` nega todas as ações à identidade: é uma forma reversível de contenção (basta desassociá-la depois). Preserve as informações da chave **antes** de excluí-la.

### 2.2 Papel assumido ou sessão temporária comprometida

| Fase | Ações |
|---|---|
| Contenção | **Revogar as sessões ativas** do papel (política de negação com a condição de horário de emissão do token, pasta 18, arquivo 7); restringir a política de confiança; corrigir a origem do acesso |
| Atenção | Credenciais temporárias continuam válidas até expirar: a revogação de sessões **é necessária** além de desativar chaves |
| Erradicação | Revisar as permissões e as relações de confiança (agente confuso, condições ausentes) e quem pode assumir o papel |
| Recuperação | Permissões mínimas e condições; monitoramento de assunções |

### 2.3 Carga comprometida (máquina virtual, contêiner, pod ou função)

| Fase | Ações |
|---|---|
| Contenção | Isolar por rede (grupo de quarentena, política de rede ou restrição de entrada e de saída); retirar do tráfego; revogar a identidade da carga |
| Preservação | Instantâneos de discos, registros, definição e imagem exata (pasta 23; pasta 18, arquivo 7; pasta 19, arquivo 7; pasta 20, arquivo 7) |
| Erradicação | Identificar e corrigir o vetor (vulnerabilidade, segredo ou configuração); verificar outras cargas com a mesma imagem ou modelo |
| Recuperação | **Substituir** por uma carga reconstruída a partir da imagem confiável e corrigida; não "limpar" a comprometida |
| Validação | Varredura da nova carga; detecção reforçada por algumas semanas |

```bash
# AWS — ALTERA o estado: isolar uma instância trocando seu grupo de segurança por um de quarentena (sem entrada e sem saída)
aws ec2 modify-instance-attribute --instance-id i-0123456789abcdef0 --groups sg-0quarentena00000000

# AWS — ALTERA o estado (cria recurso): instantâneo do volume para preservar evidências
aws ec2 create-snapshot --volume-id vol-0123456789abcdef0 --description "Evidencia incidente INC-2026-117"
```

Em grupos de segurança com estado, as **conexões já estabelecidas podem continuar** por algum tempo mesmo após a troca do grupo; se for crítico encerrar a comunicação imediatamente, combine com regras de rede em nível de sub-rede ou outras medidas de isolamento. Para cargas em orquestradores e contêineres, veja as rotinas das pastas 19 e 20.

### 2.4 Armazenamento ou banco de dados exposto

| Fase | Ações |
|---|---|
| Contenção | Habilitar o bloqueio de acesso público; remover compartilhamentos externos; restringir a rede do banco |
| Preservação | Registros de acesso, políticas e configurações **antes** de alterá-las; instantâneo do estado |
| Escopo | Determinar **por quanto tempo** esteve exposto e **quem acessou** (registros de acesso, endereços externos, volume); que dados estavam no recurso |
| Erradicação | Corrigir a causa (módulo, política, processo); verificar outros recursos com o mesmo defeito |
| Recuperação | Rotacionar credenciais que estavam no recurso; implantar política preventiva (pasta 17) |
| Comunicação | Avaliar obrigações de notificação (arquivo 5) |

```bash
# AWS — ALTERA o estado: bloquear o acesso público de um bucket
aws s3api put-public-access-block --bucket bucket-exemplo \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

# AWS — somente leitura: estado atual do bloqueio e política do bucket
aws s3api get-public-access-block --bucket bucket-exemplo
aws s3api get-bucket-policy --bucket bucket-exemplo
```

### 2.5 Conta raiz ou administrador do locatário comprometido

| Fase | Ações |
|---|---|
| Contenção | Acionar o acesso de emergência; redefinir credenciais e fatores de autenticação; revogar sessões; contatar o suporte do provedor se o acesso for perdido |
| Escopo | **Toda** a conta é suspeita: persistência em identidades, políticas, chaves, regras, regiões e serviços |
| Erradicação | Revisão completa de identidades, de confianças, de chaves, de recursos e de configurações; reconstruir o que não puder ser verificado |
| Recuperação | Recriar controles preventivos; considerar migrar cargas críticas para uma conta nova e limpa |
| Governança | Revisão do processo de proteção das contas privilegiadas (pasta 06) |

### 2.6 Mineração de criptomoedas (*cryptojacking*) e abuso de recursos

| Fase | Ações |
|---|---|
| Contenção | Identificar e interromper recursos de mineração (por etiqueta, por tipo de instância, por região e por horário de criação); desativar a identidade usada; definir limites de cotas |
| Preservação | Registros de criação e imagens usadas; instantâneos de amostra |
| Erradicação | Identificar a origem do acesso (credenciais, vulnerabilidade e imagem pública comprometida); remover recursos em todas as regiões |
| Recuperação | Cotas e alertas de custo; política de regiões aprovadas; eventual solicitação de ajuste de cobrança ao provedor |
| Observação | O custo cresce rápido: priorize a contenção |

### 2.7 Ransomware e destruição de dados

| Fase | Ações |
|---|---|
| Contenção | Isolar cargas afetadas; desativar as identidades abusadas; proteger **backups** e chaves (verificar se estão íntegros, isolados e imutáveis); bloquear exclusões |
| Preservação | Instantâneos dos sistemas afetados, notas e artefatos do atacante, registros |
| Escopo | Identificar o vetor, os sistemas afetados e se houve exfiltração prévia (extorsão dupla) |
| Erradicação | Remover o acesso do atacante; corrigir a causa; reconstruir sistemas a partir de imagens confiáveis |
| Recuperação | Restaurar dados a partir de **backups verificados** (limpos, anteriores ao comprometimento); priorizar por criticidade; validar a integridade |
| Decisões sensíveis | Pagamento de resgate: decisão da direção com assessoria jurídica e das autoridades; **não** é uma estratégia de recuperação confiável |
| Comunicação | Crise: jurídico, privacidade, seguradora e autoridades (arquivo 5) |

### 2.8 Comprometimento de SaaS e do provedor de identidade

| Fase | Ações |
|---|---|
| Contenção | Revogar sessões e tokens; redefinir credenciais e métodos de MFA das contas afetadas; bloquear o acesso; desabilitar aplicativos e consentimentos suspeitos |
| Escopo | Regras de encaminhamento de e-mail, delegações, aplicativos autorizados, métodos de autenticação adicionados, arquivos acessados e compartilhamentos |
| Erradicação | Remover regras, delegações, aplicativos e métodos de MFA criados pelo atacante; revisar a federação e os provedores de identidade confiáveis |
| Recuperação | Restabelecer o acesso com verificação forte de identidade; monitorar |
| Prevenção | Acesso condicional, MFA resistente a phishing e revisão de consentimentos (pasta 12, arquivo 6) |

```bash
# Microsoft Entra ID — ALTERA o estado: desabilitar a conta e revogar as sessões de entrada de um usuário (requer permissões adequadas)
az ad user update --id usuario@exemplo.org --account-enabled false
az rest --method POST --url "https://graph.microsoft.com/v1.0/users/ID_DO_USUARIO/revokeSignInSessions"
```

### 2.9 Pipeline ou cadeia de entrega comprometida

| Fase | Ações |
|---|---|
| Contenção | Desabilitar os fluxos afetados e o acesso do atacante à plataforma de CI/CD; restringir as relações de confiança OIDC; bloquear implantações |
| Preservação | Registros de execução, definições de fluxos, artefatos e históricos de repositório |
| Escopo | Que segredos e identidades o pipeline tinha; que artefatos foram construídos e publicados durante o período; onde foram implantados |
| Erradicação | **Rotacionar todos os segredos** acessíveis; revisar e restaurar os arquivos de fluxo; remover acessos indevidos |
| Recuperação | **Reconstruir e reimplantar** os artefatos a partir de código verificado, com assinatura e proveniência; verificar a integridade do que está em produção (pasta 21, arquivo 4) |
| Comunicação | Clientes e parceiros que possam ter recebido artefatos comprometidos |

### 2.10 Negação de serviço e abuso de APIs

| Fase | Ações |
|---|---|
| Contenção | Ativar proteção de borda (WAF, limitação de taxa e serviços de mitigação de DDoS); bloquear origens; aumentar capacidade quando for adequado |
| Escopo | Alvos, vetores e duração; verificar se o ataque é uma cortina de fumaça para outra atividade |
| Recuperação | Normalizar tráfego e capacidade; revisar custos |
| Melhoria | Arquitetura resiliente e planos de DDoS (pasta 08, arquivo 4) |

## 3. Caça a persistência em nuvem

Antes de declarar a erradicação, verifique **onde o atacante pode ter deixado acessos**:

| Local | O que procurar |
|---|---|
| Identidades | Novos usuários, grupos, chaves de acesso, credenciais de console e métodos de autenticação |
| Papéis e políticas | Novos papéis, alterações em políticas de confiança, políticas anexadas com privilégios amplos |
| Federação e provedores de identidade | Novos provedores confiáveis, alterações de configuração |
| Computação | Instâncias, imagens, funções e contêineres novos ou alterados; scripts de inicialização; tarefas agendadas |
| Automação e eventos | Regras de eventos, funções acionadas, fluxos de trabalho e modelos de infraestrutura alterados |
| Dados e armazenamento | Compartilhamentos externos, regras de replicação e instantâneos copiados para outras contas |
| Rede | Novos pontos de acesso, VPNs, regras abertas e rotas |
| Chaves e segredos | Políticas de chaves alteradas, novos segredos e permissões de leitura |
| SaaS | Aplicativos autorizados, regras de caixa de correio, delegações e tokens |
| Regiões e contas | Atividade em regiões não usadas e em outras contas da organização |
| Pipelines | Fluxos, segredos, executores e integrações novos |

## 4. Recuperação e retorno à produção

| Prática | Descrição |
|---|---|
| Restaurar a partir de fontes confiáveis | Imagens e modelos de IaC verificados; backups anteriores ao comprometimento e testados |
| Reconstruir, e não limpar | Substituir recursos comprometidos por novos |
| Rotacionar credenciais e chaves | Todas as potencialmente expostas |
| Reforçar controles antes do retorno | Corrigir a causa raiz e aplicar controles preventivos |
| Priorização por criticidade | Serviços críticos primeiro, com validação |
| Monitoramento reforçado | Detecções adicionais e vigilância por período definido |
| Critérios de retorno à produção | Checklist com aprovação do líder de incidente e do dono do sistema |
| Validação | Varreduras, testes funcionais e ausência de atividade anômala |
| Encerramento formal | Decisão documentada, com pendências e plano de melhoria |

## 5. Exemplo prático: contenção e erradicação do incidente da chave exposta

| Hora | Ação |
|---|---|
| T+0 | Alerta de uso da chave por origem incomum; triagem confirma atividade anômala |
| T+10 min | Líder de incidente designado; decisão de contenção imediata (há criação de recursos em andamento) |
| T+15 min | Chave desativada e política de negação aplicada à identidade; sessões revogadas |
| T+22 min | Instantâneos e registros preservados; 40 instâncias de mineração identificadas |
| T+40 min | Instâncias encerradas por etiqueta e por região; limites de cotas definidos |
| T+3 h | Escopo delimitado: 1 armazenamento com dados pessoais lido; 1 chave de persistência criada e removida; sem outras contas |
| T+5 h | Todos os segredos acessíveis pela identidade rotacionados; origem do vazamento (repositório público) removida e histórico limpo |
| T+1 dia | Federação por OIDC no pipeline, eliminando a chave; política de regiões aprovadas |
| T+7 dias | Sem atividade anômala; encerramento do incidente; avaliação de notificação concluída com o jurídico |

## 6. Casos de uso corporativos

- Biblioteca de roteiros de contenção, erradicação e recuperação por cenário, testados em exercícios.
- Checklist de caça a persistência e de critérios de retorno à produção.
- Matriz de decisão para ações de impacto, com autoridade definida.

## 7. Normas e frameworks relevantes

- NIST SP 800-61 (contenção, erradicação e recuperação); NIST SP 800-53 Rev. 5 (IR-4 e IR-6); ISO/IEC 27035-2 (resposta)
- ISO/IEC 27002:2022 (5.26 e 5.27); CIS Controls v8.1 (controle 17); MITRE ATT&CK for Cloud
- Documentação de IAM, de Microsoft Entra ID e de Google Cloud IAM sobre revogação de credenciais e de sessões

## 8. Checklist operacional: contenção, erradicação e recuperação

- [ ] Princípios de contenção (proporcional, rápida, reversível, com preservação de evidências e decisão por autoridade) documentados
- [ ] Roteiros por cenário (credenciais, papéis e sessões, cargas, armazenamento exposto, conta administrativa, mineração, ransomware, SaaS e identidade, pipeline e negação de serviço)
- [ ] Contenção da identidade como primeira ação em incidentes de credenciais, incluindo a revogação de sessões
- [ ] Preservação de evidências antes de excluir ou reconstruir recursos
- [ ] Caça a persistência em identidades, papéis, federação, computação, automação, dados, rede, chaves, SaaS, regiões e pipelines
- [ ] Rotação de todas as credenciais e segredos potencialmente expostos
- [ ] Recuperação por reconstrução a partir de fontes confiáveis; backups verificados
- [ ] Critérios formais de retorno à produção e monitoramento reforçado
- [ ] Todas as ações registradas, com responsável, horário e motivo
- [ ] Revisão semestral dos roteiros

## 9. Referências

- Cichonski, P. et al. NIST SP 800-61 Rev. 2. 2012.
- Amazon Web Services. AWS Security Incident Response Guide (cenários e playbooks).
- Microsoft. Incident response playbooks (comprometimento de identidades e de aplicações) (documentação).
- Pastas 06, 09, 17, 18, 19, 20, 21 e 23 deste repositório.
