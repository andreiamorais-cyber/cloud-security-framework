# Fundamentos de Forense Digital em Nuvem

> **Objetivo pedagógico:** compreender o que é a forense digital e como ela se aplica à nuvem; conhecer os princípios e as normas de referência (ISO/IEC 27037, 27041, 27042 e 27043; NIST SP 800-86 e NIST IR 8006); reconhecer os desafios da nuvem (volatilidade, multilocação, jurisdição, falta de acesso físico, dependência do provedor, retenção de registros e criptografia); entender quais evidências estão sob responsabilidade do cliente e do provedor em cada modelo de serviço; e aplicar o processo forense (identificar, preservar, coletar, examinar, analisar e relatar).

## 1. O que é forense digital

**Forense digital** é o conjunto de métodos para **identificar, preservar, coletar, examinar, analisar e relatar** evidências digitais de forma que sejam **confiáveis, verificáveis e, quando necessário, aceitas em processos legais, trabalhistas ou regulatórios**.

| Objetivo possível | Exemplo em nuvem |
|---|---|
| Responder a um incidente | Determinar o vetor de entrada, o escopo e o impacto de um comprometimento de credenciais |
| Dar suporte a ações legais | Provar a autoria e a sequência de ações em uma fraude ou em um acesso indevido |
| Atender a obrigações regulatórias | Demonstrar a quais dados pessoais houve acesso, para decidir sobre notificações |
| Apoiar ações disciplinares | Investigar uso indevido por colaborador, com respeito às políticas e à privacidade |
| Aprender e melhorar | Identificar causas raiz e lacunas de controles e de detecção |

**Diferença entre resposta a incidentes e forense:** a resposta busca **conter e restaurar** rapidamente; a forense busca **entender e comprovar** com rigor. Na prática, as duas se complementam (pasta 22): a resposta deve **preservar evidências** antes de agir, e a forense informa a erradicação e a prevenção.

## 2. Princípios fundamentais

| Princípio | Descrição |
|---|---|
| Preservar a evidência original | Trabalhar sobre **cópias verificadas**; manter o original protegido |
| Integridade verificável | Calcular e registrar resumos criptográficos (por exemplo, SHA-256) na coleta e antes de cada análise |
| Mínima alteração | Evitar modificar o estado dos sistemas; documentar toda ação que o altere (por exemplo, executar uma ferramenta de coleta em um sistema ativo) |
| Cadeia de custódia | Registrar quem teve a posse da evidência, quando, onde, por quê e com que verificação (arquivo 7) |
| Documentação completa | Cada passo registrado, com datas e horários em UTC |
| Reprodutibilidade | Métodos e ferramentas descritos de modo que outro profissional possa repetir e obter o mesmo resultado |
| Competência | Profissionais treinados; ferramentas validadas |
| Proporcionalidade e legalidade | Coletar apenas o necessário, com autorização e respeitando a privacidade e a legislação |
| Ordem de volatilidade | Coletar primeiro o que se perde mais rápido (memória, conexões e processos), depois discos e registros |

## 3. Normas e referências

| Norma ou documento | Conteúdo |
|---|---|
| ISO/IEC 27037 | Diretrizes para **identificação, coleta, aquisição e preservação** de evidências digitais |
| ISO/IEC 27041 | Garantia da **adequação** e da **suficiência** dos métodos de investigação de incidentes |
| ISO/IEC 27042 | Diretrizes para **análise e interpretação** de evidências digitais |
| ISO/IEC 27043 | **Princípios e processos** de investigação de incidentes; inclui a **prontidão forense** |
| NIST SP 800-86 | Integração de técnicas forenses à resposta a incidentes |
| NIST IR 8006 | Desafios da ciência forense em computação em nuvem |
| Guias de forense e de resposta dos provedores | Orientações específicas por plataforma |

## 4. Desafios da forense em nuvem

| Desafio | Descrição | Resposta |
|---|---|---|
| Volatilidade e efemeridade | Instâncias, contêineres e funções desaparecem; a memória e o estado se perdem | Prontidão, automação de preservação e registros centralizados |
| Falta de acesso físico | Não é possível retirar o disco ou fazer uma imagem física | Instantâneos, imagens e APIs dos provedores |
| Multilocação | Recursos compartilhados; a evidência pode misturar-se a dados de outros clientes | Coletar apenas o que é do cliente; confiar nos limites do provedor |
| Dependência do provedor | Alguns registros e dados só o provedor possui | Contratos, casos de suporte e processos formais de solicitação |
| Jurisdição e localização | Dados e registros em várias regiões e países | Mapear a localização e as restrições legais antes de transferir evidências |
| Retenção limitada de registros | Muitos registros têm retenção padrão curta | Exportar e reter com antecedência (arquivo 4) |
| Criptografia | Discos, instantâneos e dados criptografados exigem acesso às chaves | Gestão de chaves e permissões de forense (pasta 10) |
| Escala | Muitos recursos e grande volume de registros | Automação, consultas e amostragem justificada |
| Credibilidade de fontes de terceiros | Dados fornecidos pelo provedor não são coletados pelo investigador | Documentar a origem, validar integridade e declarar limitações |
| Mudanças contínuas | O ambiente é alterado (inclusive pela resposta) durante a investigação | Registrar o estado e as ações; preservar antes de agir |
| Falta de padronização | Ferramentas e formatos variam por provedor | Procedimentos e treinamentos por plataforma |

## 5. Evidências por modelo de serviço e responsabilidades

| Elemento | IaaS | PaaS e contêineres gerenciados | Funções sem servidor | SaaS |
|---|---|---|---|---|
| Disco e sistema de arquivos | **Cliente** (instantâneos) | Limitado (volumes e imagens) | Código e configuração | Provedor |
| Memória e processos | **Cliente** (coleta ao vivo antes de desligar) | Limitado (agentes e telemetria) | Indisponível | Provedor |
| Rede | Cliente (logs de fluxo e espelhamento) | Cliente (logs de fluxo e de aplicação) | Cliente (logs de invocação e de gateway) | Provedor |
| Registros do plano de controle | Cliente (habilitar e reter) | Cliente | Cliente | Cliente (registros de auditoria do serviço, quando disponíveis) |
| Registros de aplicação | Cliente | Cliente | Cliente | Provedor e cliente (exportações) |
| Registros de identidade | Cliente (e do provedor de identidade) | Idem | Idem | Cliente e provedor |
| Registros internos da plataforma | Provedor | Provedor | Provedor | Provedor |
| Dados do serviço | Cliente | Cliente | Cliente | Cliente (exportação) e provedor |

**Regra prática:** quanto mais gerenciado o serviço, **menos evidências de baixo nível** o cliente pode coletar e **mais ele depende de registros e de pedidos ao provedor**.

## 6. Processo forense

```mermaid
flowchart TD
    A["1. Identificação: fontes de evidência, escopo e prioridades"] --> B["2. Preservação: proteger a evidência e o contexto; ordem de volatilidade"]
    B --> C["3. Coleta e aquisição: cópias verificadas com resumo criptográfico"]
    C --> D["4. Exame: extrair e organizar artefatos relevantes"]
    D --> E["5. Análise: correlacionar, construir a linha do tempo e responder às perguntas"]
    E --> F["6. Relato: relatório, conclusões, limitações e apresentação"]
    G["Cadeia de custódia e documentação em todas as etapas"] -.-> B
    G -.-> C
    G -.-> D
    G -.-> E
    H["Prontidão forense (preparação antes do incidente)"] -.-> A
```

| Etapa | Pergunta-chave |
|---|---|
| Identificação | Que evidências existem, onde estão e quanto tempo durarão? |
| Preservação | Como protejo o que pode se perder? Qual a ordem? |
| Coleta | Como obtenho cópias fiéis e verificáveis, alterando o mínimo? |
| Exame | Quais dados são relevantes para as perguntas da investigação? |
| Análise | O que aconteceu, quando, por quem e com que impacto? |
| Relato | Como comunico fatos, métodos, limitações e conclusões de forma clara e defensável? |

## 7. Evidências digitais típicas em nuvem

| Categoria | Exemplos |
|---|---|
| Disco e sistema | Instantâneos de volumes, imagens de máquinas e arquivos |
| Memória e estado em execução | Processos, conexões, módulos carregados e chaves em memória |
| Rede | Registros de fluxo, de DNS e de balanceadores; capturas de pacotes (quando possível) |
| Plano de controle | Registros de auditoria de chamadas de API (CloudTrail, Azure Activity Log e Cloud Audit Logs) |
| Identidade | Registros de autenticação, de assunção de papéis e de alteração de permissões |
| Aplicações e bancos | Registros de aplicação, de consultas e de auditoria de bancos |
| Configuração | Histórico de configuração, IaC e estado |
| Contêineres e Kubernetes | Imagens, camadas, registros, eventos e auditoria do cluster |
| Funções sem servidor | Código, versões, configuração, registros de invocação e rastreamento |
| SaaS | Registros de auditoria, exportações de dados, regras e integrações |
| Pipelines | Registros de execução, definições de fluxos e artefatos |

## 8. Exemplo prático: perguntas de uma investigação

Cenário: uma chave de acesso de uma conta de serviço foi usada por uma origem desconhecida (pasta 22, arquivo 3).

| Pergunta | Fonte de evidência | Responsabilidade |
|---|---|---|
| O que a identidade fez e quando? | Registros do plano de controle (CloudTrail) | Cliente |
| De onde vieram as requisições? | Endereços e agentes de usuário nos registros | Cliente |
| Que dados foram lidos? | Registros de eventos de dados e de acesso ao armazenamento | Cliente |
| Como a chave vazou? | Histórico do repositório, registros do CI/CD e estações do desenvolvedor | Cliente e terceiros |
| Há persistência em instâncias? | Instantâneos e artefatos das instâncias criadas pelo atacante | Cliente |
| Houve atividade em outras contas? | Registros organizacionais e centrais | Cliente |
| O provedor tem informações adicionais? | Pedido formal de registros internos | Provedor |

## 9. Casos de uso corporativos

- Procedimentos forenses padronizados por provedor, alinhados a ISO/IEC 27037 e 27043.
- Equipe ou contrato de retenção com especialistas em forense em nuvem.
- Integração da forense ao plano de resposta a incidentes e à gestão de riscos.

## 10. Normas e frameworks relevantes

- ISO/IEC 27037, 27041, 27042 e 27043; NIST SP 800-86; NIST IR 8006; NIST SP 800-53 Rev. 5 (IR-4, AU-9, AU-10 e AU-11)
- ISO/IEC 27002:2022 (5.28 coleta de evidências; 8.15 registros); ISO/IEC 27035-2
- Código de Processo Penal, arts. 158-A a 158-F (cadeia de custódia); LGPD

## 11. Checklist operacional: fundamentos

- [ ] Princípios forenses adotados (preservação, integridade, mínima alteração, custódia, documentação e reprodutibilidade)
- [ ] Normas e referências adotadas e conhecidas pela equipe (ISO/IEC 27037, 27041, 27042, 27043 e NIST SP 800-86)
- [ ] Desafios da nuvem mapeados e tratados no plano (retenção, criptografia, jurisdição e dependência do provedor)
- [ ] Mapa de evidências por modelo de serviço e responsabilidades entre cliente e provedor
- [ ] Processo forense documentado, com papéis e integração à resposta a incidentes
- [ ] Equipe capacitada ou apoio externo contratado
- [ ] Revisão anual dos procedimentos

## 12. Referências

- Kent, K. et al. NIST SP 800-86. 2006.
- NIST IR 8006: NIST Cloud Computing Forensic Science Challenges. 2020.
- ISO/IEC 27037:2012; ISO/IEC 27041:2015; ISO/IEC 27042:2015; ISO/IEC 27043:2015.
- Pastas 02, 13 e 22 deste repositório.
