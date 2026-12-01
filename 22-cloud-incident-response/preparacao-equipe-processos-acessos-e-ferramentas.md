# Preparação: Equipe, Processos, Acessos e Ferramentas

> **Objetivo pedagógico:** preparar a organização para responder bem: elaborar a **política e o plano de resposta**, definir equipe, escala e escalonamento, preparar **acessos de resposta** (papéis dedicados, de leitura e de contenção, com MFA e auditoria), garantir **registros e retenção** suficientes, manter **contatos** (provedores, jurídico, autoridades e clientes), selecionar **ferramentas** (SIEM, SOAR, tíquetes e armazenamento de evidências), preparar **canais de comunicação alternativos** e realizar **exercícios**.

> **Segurança:** os exemplos de políticas de acesso são ilustrativos, com identificadores fictícios. Restrinja por etiquetas e por condições, exija MFA e teste em contas de laboratório.

## 1. Política e plano de resposta

| Documento | Conteúdo |
|---|---|
| Política de resposta a incidentes | Princípios, escopo, autoridade da equipe, obrigações de relato, retenção e revisão |
| Plano de resposta | Fases, papéis, critérios de severidade, escalonamento, comunicação e checklists |
| Playbooks e runbooks | Procedimentos por cenário (arquivo 6) |
| Plano de comunicação | Quem comunica o quê, a quem e quando (arquivo 5) |
| Plano de continuidade e recuperação | Relação com continuidade de negócios (pasta 05, arquivo 5) |
| Lista de contatos e de escalonamento | Equipe, fornecedores, autoridades e clientes (item 5) |
| Matriz de decisão | Quem pode autorizar contenções de impacto (por exemplo, desligar um serviço crítico) |

Aspectos específicos de nuvem a incluir no plano: **organização das contas** (quem pode acessar quais), **responsabilidades por provedor**, **abertura de casos de suporte**, **regiões e localização dos registros**, **fluxo de acesso de emergência** e **contenção por identidade**.

## 2. Equipe e escala

| Elemento | Prática |
|---|---|
| Equipe central de resposta | Analistas de segurança, líderes técnicos e líder de incidente (com suplentes) |
| Escala de plantão (24x7 para ambientes críticos) | Cobertura com horários e contatos, e critérios de acionamento |
| Pontos de contato nas equipes de produto e de plataforma | Pessoas que conhecem a arquitetura e podem executar ações |
| Escalonamento | Níveis (analista, líder técnico, líder de incidente, direção) com prazos por severidade |
| Apoio externo | Contratos prévios com empresas de resposta e de forense (retentores), com acordos de nível de serviço e confidencialidade |
| Capacitação | Treinamentos específicos por provedor (registros, identidade e ferramentas) e exercícios |
| Bem-estar | Revezamento em incidentes longos, para evitar fadiga e erros |

## 3. Acessos de resposta

A resposta exige acessos poderosos, **que não devem existir permanentemente nem ser amplos demais**.

| Princípio | Prática |
|---|---|
| Papéis dedicados de resposta | Papéis de **leitura para investigação** e papéis de **contenção** distintos, assumidos sob demanda |
| Conta de segurança centralizada | Conta ou assinatura de segurança, separada das cargas, onde ficam as ferramentas e os registros (pasta 05) |
| Acesso entre contas | Papéis assumíveis a partir da conta de segurança, com condições (MFA, origem e aprovação) |
| Pré-provisionados e testados | Criados **antes** do incidente e verificados em exercícios; no incidente não há tempo de configurar |
| Menor privilégio | Leitura ampla para investigar; escrita limitada às ações de contenção previstas |
| Acesso de emergência (*break-glass*) | Contas de emergência protegidas, monitoradas e de uso excepcional (pasta 06, arquivo 4) |
| Auditoria e alertas | Todo uso dos papéis de resposta gera registro e alerta ao líder de incidente |
| Estações e ambientes de análise | Máquinas e ambientes preparados e isolados para análise (pasta 23) |

### Exemplo de política de um papel de resposta (AWS, ilustrativo)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LeituraParaInvestigacao",
      "Effect": "Allow",
      "Action": [
        "cloudtrail:LookupEvents",
        "cloudtrail:Get*",
        "cloudtrail:Describe*",
        "ec2:Describe*",
        "iam:Get*",
        "iam:List*",
        "s3:ListAllMyBuckets",
        "s3:GetBucketPolicy",
        "s3:GetBucketAcl",
        "logs:StartQuery",
        "logs:GetQueryResults",
        "logs:FilterLogEvents"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ContencaoDeInstancias",
      "Effect": "Allow",
      "Action": [
        "ec2:ModifyInstanceAttribute",
        "ec2:CreateSnapshot",
        "ec2:CreateTags"
      ],
      "Resource": "*"
    }
  ]
}
```

O exemplo é um ponto de partida: **restrinja** por etiquetas, por regiões e por condições, exija **MFA** na assunção do papel, e crie um papel de contenção de identidade **separado**, assumível apenas com aprovação. Equivalentes: papéis de leitor de segurança e de respondedor no Azure e no Entra ID, e papéis de visualizador de segurança no Google Cloud (pastas 06 e 16).

```mermaid
flowchart LR
    A["Analista de resposta (SSO com MFA)"] --> B["Conta de segurança: ferramentas, registros e evidências"]
    B --> C["Assume papel de LEITURA nas contas de carga (condições: MFA e origem)"]
    B --> D["Assume papel de CONTENÇÃO sob aprovação do líder de incidente"]
    C --> E["Consulta registros, configurações e recursos"]
    D --> F["Isola, preserva e substitui recursos"]
    G["Todo uso é registrado e gera alerta ao líder de incidente"] -.-> C
    G -.-> D
```

## 4. Registros e dados necessários

Sem registros, não há investigação (pasta 13). Verifique **antes** do incidente:

| Requisito | Verificação |
|---|---|
| Registros do plano de controle em todas as contas e regiões | Habilitados, centralizados e imutáveis |
| Registros de identidade (IdP e SSO) | Retidos e consultáveis |
| Registros de rede, de DNS, de balanceadores e de gateways | Habilitados para ativos críticos |
| Registros de acesso a dados sensíveis | Armazenamento, bancos e chaves |
| Registros de Kubernetes e de cargas | Auditoria e detecção em execução (pastas 18 e 20) |
| Retenção | Suficiente para investigar (muitos ataques são descobertos semanas ou meses depois): ao menos 12 meses para fontes críticas e 90 dias de consulta rápida, ajustando à política e à legislação |
| Sincronização de relógios | Fusos e horários consistentes (UTC) |
| Capacidade de consulta | SIEM e ferramentas de consulta com desempenho adequado |
| Armazenamento de evidências | Local seguro, com acesso restrito, criptografia, retenção e cadeia de custódia (pasta 23) |

## 5. Contatos e relacionamentos

| Contato | Conteúdo mantido |
|---|---|
| Equipe de resposta e plantão | Nomes, telefones, canais e suplentes |
| Direção e comitê de crise | Responsáveis por decisões de alto impacto |
| Jurídico, privacidade (DPO), comunicação e recursos humanos | Responsáveis e suplentes |
| Provedores de nuvem | Canais de suporte de segurança, níveis de suporte contratados, equipes de resposta do provedor (por exemplo, o AWS Security Incident Response, a equipe de detecção e resposta da Microsoft e os serviços de resposta do Google Cloud/Mandiant, quando contratados) |
| Fornecedores críticos e SaaS | Contatos de segurança e cláusulas de notificação (pasta 16, arquivo 6) |
| Empresas de resposta e de forense | Contratos e acordos de nível de serviço |
| Seguradora cibernética | Procedimento de aviso e fornecedores homologados |
| Autoridades e entidades | Autoridade Nacional de Proteção de Dados (ANPD), reguladores setoriais, centros de resposta (por exemplo, o CERT.br e, para o setor público, o CTIR Gov) e autoridades policiais especializadas em crimes cibernéticos |
| Clientes e parceiros | Contatos para comunicação de incidentes, conforme os contratos |

Teste os contatos periodicamente: listas desatualizadas são uma causa frequente de atraso.

## 6. Canais de comunicação alternativos

| Prática | Descrição |
|---|---|
| Canal fora da banda | Se o ambiente de comunicação corporativo (e-mail, mensagens e videoconferência) puder estar comprometido, tenha canais alternativos previamente combinados |
| Sala de crise virtual e física | Local ou canal dedicado, com registro das decisões |
| Informações sensíveis | Evitar discutir detalhes da investigação em canais que o atacante possa monitorar |
| Registro oficial | Linha do tempo mantida pelo escriba, em local protegido |

## 7. Ferramentas

| Categoria | Funções |
|---|---|
| SIEM | Centralização, correlação e consulta de registros (pasta 13) |
| SOAR e automação | Enriquecimento, orquestração e ações de contenção aprovadas (arquivo 6) |
| Gestão de incidentes e de tíquetes | Registro, atribuição, linha do tempo, tarefas e relatórios |
| Ferramentas nativas de nuvem | Serviços de detecção, de investigação e de consulta de registros dos provedores |
| Detecção em cargas (EDR e XDR, detecção em tempo de execução) | Visibilidade e contenção em hosts, contêineres e clusters (pasta 18) |
| Ferramentas de investigação em nuvem | Consultas sobre registros, análise de permissões e de caminhos, e ferramentas de coleta (pasta 23) |
| Inteligência de ameaças | Indicadores e contexto (pasta 13, arquivo 6) |
| Armazenamento de evidências | Seguro, imutável e com controle de acesso |
| Comunicação e colaboração | Canais seguros e alternativos |
| Documentação | Playbooks, diagramas de arquitetura e inventário de ativos acessíveis durante o incidente, **inclusive off-line** |

## 8. Informações que a equipe precisa ter à mão

| Informação | Uso |
|---|---|
| Inventário de contas, assinaturas e projetos, com donos e criticidade | Entender o escopo e acionar os responsáveis |
| Diagramas de arquitetura e fluxos de dados dos sistemas críticos | Análise e contenção |
| Mapa de identidades privilegiadas e de relações de confiança entre contas | Avaliar o raio de impacto |
| Classificação de dados e localização | Avaliar o impacto em dados e as notificações |
| Padrões de comportamento normais | Distinguir anomalias |
| Imagens e modelos confiáveis (IaC) | Reconstrução de recursos |
| Backups e procedimentos de restauração testados | Recuperação |
| Lista de segredos e chaves críticos e processo de rotação | Contenção de credenciais |

## 9. Exercícios de preparação

| Exercício | Objetivo | Frequência |
|---|---|---|
| Exercício de mesa | Testar o plano, as decisões, a comunicação e a coordenação, sem tocar nos sistemas | Semestral |
| Exercício técnico (*game day*) | Praticar contenção e coleta em ambiente de laboratório ou de homologação | Semestral |
| Teste de acessos de resposta | Verificar que os papéis de resposta funcionam e estão auditados | Trimestral |
| Teste de contatos e de escalonamento | Confirmar que as pessoas são alcançadas nos prazos | Trimestral |
| Teste de restauração | Recuperar a partir de backups e de IaC | Conforme criticidade (pasta 09) |
| Equipe roxa e emulação | Validar detecções e a resposta (pasta 16, arquivo 5) | Semestral |

## 10. Exemplo prático: preparação de uma organização com 60 contas

| Item | Antes | Depois |
|---|---|---|
| Plano de resposta | Genérico, sem foco em nuvem | Plano específico, com cenários de nuvem, severidade e escalonamento |
| Acessos de resposta | Administradores acionados por chat, com acesso amplo e permanente | Papéis de leitura e de contenção pré-provisionados, com MFA, aprovação e alertas de uso |
| Registros | Trilhas em 70% das contas; retenção de 30 dias | 100% das contas, centralizados e imutáveis, retenção de 13 meses |
| Contatos | Lista desatualizada | Lista validada trimestralmente, com casos de suporte e retentores de resposta e de forense |
| Comunicação | Apenas o canal corporativo | Canal alternativo definido e testado |
| Exercícios | Nenhum | Mesa semestral e técnico semestral; 14 melhorias implementadas no primeiro ano |
| Resultado | Em um exercício, o tempo para começar a investigar caiu de 3 horas para 25 minutos | |

## 11. Casos de uso corporativos

- Plano de resposta a incidentes em nuvem com acessos de resposta pré-provisionados e testados.
- Contratos e acordos prévios com provedores, empresas de resposta e seguradora.
- Calendário anual de exercícios e testes de preparação.

## 12. Normas e frameworks relevantes

- NIST SP 800-61 (preparação); NIST SP 800-53 Rev. 5 (IR-1 a IR-8); ISO/IEC 27035-2 (planejamento e preparação); ISO/IEC 27002:2022 (5.24 e 5.25)
- CIS Controls v8.1 (controle 17); NIST SP 800-84 (testes, treinamento e exercícios); Resolução CMN 4.893/2021
- Guias de preparação para resposta a incidentes dos provedores de nuvem

## 13. Checklist operacional: preparação

- [ ] Política, plano, playbooks e matriz de severidade e de escalonamento aprovados e acessíveis (inclusive off-line)
- [ ] Equipe, suplentes e escala de plantão definidos; apoio externo contratado
- [ ] Papéis de resposta (leitura e contenção) pré-provisionados, com MFA, condições, auditoria e alertas; contas de emergência protegidas
- [ ] Registros do plano de controle, de identidade, de rede e de dados habilitados, centralizados, imutáveis e retidos pelo tempo necessário
- [ ] Contatos de provedores, jurídico, autoridades, seguradora e clientes validados periodicamente
- [ ] Canais de comunicação alternativos e sala de crise definidos
- [ ] Ferramentas (SIEM, SOAR, tíquetes e evidências) operacionais; inventário e diagramas disponíveis
- [ ] Exercícios de mesa e técnicos periódicos, com melhorias registradas
- [ ] Revisão semestral da preparação

## 14. Referências

- NIST SP 800-84: Guide to Test, Training, and Exercise Programs for IT Plans and Capabilities. 2006.
- Documentação de resposta a incidentes e de papéis de segurança dos provedores (versões vigentes).
- ISO/IEC 27035-2:2023.
- Pastas 05, 06, 09, 13 e 23 deste repositório.
