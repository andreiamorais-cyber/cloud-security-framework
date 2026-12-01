# Fundamentos de Resposta a Incidentes em Nuvem

> **Objetivo pedagógico:** compreender o que é um incidente de segurança e como a resposta se organiza (NIST SP 800-61, ISO/IEC 27035 e SANS); distinguir evento, alerta e incidente; reconhecer o que a nuvem muda na resposta (responsabilidade compartilhada, efemeridade, APIs, identidade e registros); conhecer as categorias típicas de incidentes em nuvem; classificar a severidade; e definir papéis e responsabilidades.

## 1. Conceitos

| Termo | Definição | Exemplo em nuvem |
|---|---|---|
| Evento | Ocorrência observável em um sistema | Um usuário listou os buckets de armazenamento |
| Alerta | Evento ou conjunto de eventos que uma detecção sinaliza para análise | Alerta de uso de credencial de instância por origem externa |
| Incidente | Evento ou série de eventos que comprometem, ou ameaçam comprometer, a confidencialidade, a integridade ou a disponibilidade, ou violam políticas | Chave de acesso comprometida usada para criar recursos de mineração |
| Incidente de segurança com dados pessoais | Incidente que afeta dados pessoais, com possíveis obrigações de comunicação (LGPD) | Exposição de um armazenamento com dados de clientes |
| Quase-incidente | Situação que poderia ter causado um incidente, sem efeito | Segredo exposto e rotacionado antes de uso indevido |
| Crise | Incidente de impacto grave que exige decisões da direção e comunicação ampla | Ransomware em ambientes de produção |
| Falso positivo | Alerta sem atividade maliciosa | Administrador usando uma ferramenta legítima |

## 2. Ciclo de vida da resposta

### 2.1 Modelos de referência

| Modelo | Fases |
|---|---|
| NIST SP 800-61 Rev. 2 | Preparação; detecção e análise; contenção, erradicação e recuperação; atividade pós-incidente |
| NIST SP 800-61 Rev. 3 (2025) | Reorganiza a resposta em torno das funções do CSF 2.0 (governar, identificar, proteger, detectar, responder e recuperar), tratando a resposta como parte da gestão de riscos; os conceitos práticos do ciclo anterior continuam úteis |
| ISO/IEC 27035 | Planejar e preparar; detectar e relatar; avaliar e decidir; responder; lições aprendidas |
| SANS (PICERL) | Preparação; identificação; contenção; erradicação; recuperação; lições aprendidas |

```mermaid
flowchart TD
    A["Preparação: plano, equipe, acessos, registros e exercícios (arquivo 2)"] --> B["Detecção e análise: triagem, escopo e linha do tempo (arquivo 3)"]
    B --> C["Contenção: limitar o dano e preservar evidências (arquivo 4)"]
    C --> D["Erradicação: remover a causa e a persistência (arquivo 4)"]
    D --> E["Recuperação: restaurar com segurança e monitorar (arquivo 4)"]
    E --> F["Pós-incidente: lições, melhorias e métricas (arquivo 7)"]
    F --> A
    G["Comunicação e aspectos legais, durante todo o ciclo (arquivo 5)"] -.-> B
    G -.-> C
    G -.-> E
```

O ciclo **não é linear**: durante a análise pode ser necessário conter; durante a erradicação, descobre-se novo escopo e volta-se à análise.

## 3. O que a nuvem muda na resposta

| Aspecto | Efeito na resposta |
|---|---|
| Responsabilidade compartilhada | O provedor investiga e corrige o que é dele; o cliente responde ao que está sob sua responsabilidade (identidade, configuração, dados e cargas); é preciso saber **quem faz o quê** (pasta 02) |
| Identidade como perímetro | Muitos incidentes são **abusos de credenciais e de permissões**: conter a identidade é a ação central |
| APIs e automação | Atacantes agem por APIs e em segundos; a contenção também pode ser automatizada |
| Efemeridade | Recursos desaparecem; as evidências precisam ser capturadas rapidamente e os registros devem estar centralizados |
| Registros do plano de controle | Fonte principal da investigação (pasta 13): quem fez o quê, quando e de onde |
| Sem acesso físico | Não há como "desligar da tomada" ou retirar o disco; usam-se instantâneos, imagens e APIs |
| Multiconta e multirregião | O atacante pode agir em várias contas e regiões; o escopo deve considerar toda a organização |
| Escala e custos | Abuso de recursos (mineração) gera custos rapidamente |
| Localização e legislação | Dados e registros em múltiplas regiões e países: considerar restrições legais |
| Cooperação com o provedor | Casos de suporte, equipes de resposta do provedor e solicitações de informações têm prazos e limites |
| Imutabilidade e infraestrutura como código | Recursos comprometidos podem ser **substituídos** a partir de modelos confiáveis, em vez de "limpos" |

## 4. Categorias de incidentes em nuvem

| Categoria | Exemplos | ATT&CK (referência) |
|---|---|---|
| Comprometimento de credenciais e de contas | Chaves de acesso vazadas, sessões roubadas, MFA contornado, conta administrativa comprometida | T1078, T1528, T1552 |
| Escalonamento de privilégio e abuso de permissões | Criação de papéis e de políticas, assunção de papéis entre contas | T1098, T1548 |
| Exposição de dados | Armazenamento público, instantâneos compartilhados, bancos expostos | T1530, T1537 |
| Exfiltração de dados | Cópia em massa por credenciais comprometidas | T1567, T1537 |
| Cryptojacking e abuso de recursos | Criação de instâncias e de contêineres de mineração | T1496 |
| Ransomware e destruição de dados | Criptografia ou exclusão de dados, de backups e de chaves | T1486, T1485, T1490 |
| Comprometimento de cargas | Exploração de vulnerabilidades, web shells, contêineres e pods comprometidos | T1190, T1505, T1609 |
| Comprometimento de pipeline e da cadeia de suprimentos | Pipeline alterado, dependências e imagens maliciosas | T1195, T1525 |
| Comprometimento de SaaS e do provedor de identidade | Roubo de tokens, consentimentos maliciosos, regras de caixa de correio | T1550, T1528 |
| Ameaça interna | Uso indevido de acessos legítimos | T1078 |
| Negação de serviço e abuso de API | Ataques de volume e de esgotamento de cotas | T1498, T1499 |
| Incidentes no provedor ou em terceiros | Falhas de isolamento, vazamentos em fornecedores | n/a |

## 5. Classificação de severidade

| Severidade | Critérios (exemplo) | Resposta |
|---|---|---|
| Crítica (SEV-1) | Comprometimento confirmado de dados restritos ou pessoais em larga escala, conta administrativa ou plano de controle comprometido, ransomware em produção | Resposta imediata 24x7; líder de incidente; direção e jurídico informados; avaliação de notificações |
| Alta (SEV-2) | Comprometimento confirmado de credenciais ou de cargas com acesso a dados confidenciais, exfiltração provável, impacto relevante | Resposta em horas; líder de incidente; jurídico e privacidade consultados |
| Média (SEV-3) | Atividade maliciosa contida e sem dados sensíveis, abuso de recursos de baixo impacto | Resposta no dia; equipe de segurança com o dono do sistema |
| Baixa (SEV-4) | Tentativa bloqueada, quase-incidente, achado de configuração sem exploração | Tratamento no fluxo normal de vulnerabilidades e de postura |

Critérios de **reclassificação** devem ser claros: a severidade muda conforme o escopo e o impacto são conhecidos (por exemplo, de média para crítica ao descobrir acesso a dados restritos).

## 6. Papéis

| Papel | Responsabilidade |
|---|---|
| Líder de incidente (*incident commander*) | Coordena a resposta, toma decisões, define prioridades e mantém o foco; **não** executa a investigação técnica |
| Líder técnico | Conduz a análise e a contenção técnicas |
| Analistas (SOC, resposta e forense) | Triagem, investigação, coleta de evidências e execução das ações |
| Engenharia de plataforma e donos dos sistemas | Executam contenção e recuperação nos sistemas; conhecem a arquitetura |
| Comunicação (interna e externa) | Mensagens, atualizações e porta-voz |
| Jurídico e privacidade (DPO) | Obrigações legais, notificações, privilégio e relação com autoridades |
| Gestão de riscos e conformidade | Impacto regulatório e registro |
| Escriba | Registra decisões, ações e horários (linha do tempo oficial) |
| Direção | Decisões de alto impacto e comunicação a conselho e a clientes |
| Provedores e terceiros | Suporte, equipes de resposta e informações |

## 7. Exemplo prático: classificação de um incidente

| Elemento | Descrição |
|---|---|
| Alerta | Detecção de uso de uma chave de acesso de um sistema de integração a partir de um endereço de outro país |
| Triagem inicial | A chave pertence a uma conta de serviço com permissões de leitura em armazenamento e de criação de instâncias; sem MFA (não se aplica a chaves) |
| Hipótese | Credencial comprometida |
| Classificação inicial | SEV-3 (sem confirmação de acesso a dados) |
| Análise | Os registros mostram listagem de buckets, leitura de objetos de um armazenamento com dados pessoais e criação de 40 instâncias de mineração em regiões não usadas |
| Reclassificação | **SEV-2**, com avaliação de notificação por dados pessoais |
| Ações | Líder de incidente designado; contenção da identidade; preservação de registros; jurídico e privacidade acionados |

## 8. Casos de uso corporativos

- Política e plano de resposta a incidentes em nuvem alinhados ao NIST SP 800-61 e à ISO/IEC 27035.
- Matriz de severidade e de escalonamento comum a toda a organização.
- Definição clara de papéis, com suplentes e escala de plantão.

## 9. Normas e frameworks relevantes

- NIST SP 800-61 Rev. 2 e Rev. 3; NIST SP 800-53 Rev. 5 (família IR); ISO/IEC 27035-1, -2 e -3; ISO/IEC 27002:2022 (5.24 a 5.28)
- CIS Controls v8.1 (controle 17, gestão de resposta a incidentes); CSA CCM v4 (SEF)
- MITRE ATT&CK for Cloud; Resolução CMN 4.893/2021 (plano de ação e de resposta a incidentes)

## 10. Checklist operacional: fundamentos

- [ ] Definições de evento, alerta, incidente e crise documentadas
- [ ] Ciclo de vida da resposta adotado (NIST, ISO/IEC 27035 ou equivalente) e adaptado à nuvem
- [ ] Responsabilidades entre a organização, os provedores e os terceiros mapeadas
- [ ] Categorias de incidentes e matriz de severidade, com critérios de reclassificação
- [ ] Papéis, suplentes e escala de plantão definidos
- [ ] Revisão anual do plano e dos critérios

## 11. Referências

- Cichonski, P. et al. NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide. 2012; e NIST SP 800-61 Rev. 3. 2025.
- ISO/IEC 27035-1:2023, 27035-2:2023 e 27035-3:2020.
- Amazon Web Services. AWS Security Incident Response Guide; Microsoft e Google Cloud (guias de resposta a incidentes).
- Pastas 02, 11 e 13 deste repositório.
