# Fundamentos de Auditoria de Segurança em Nuvem

> **Objetivo pedagógico:** distinguir os **tipos de auditoria** (interna, externa, regulatória, de terceiros e de clientes), situá-los no **Modelo de Três Linhas**, conhecer as **normas e frameworks** que orientam o trabalho, entender as particularidades da **nuvem** (responsabilidade compartilhada, efemeridade, escala e acesso por API) e percorrer o **ciclo de auditoria**.

> **Nota:** normas, requisitos e datas de vigência mudam (por exemplo, as Normas Globais de Auditoria Interna do IIA). **Confirme as versões vigentes.**

## 1. Tipos de auditoria

| Tipo | Quem executa | Finalidade | Exemplo |
|---|---|---|---|
| **Interna** | Auditoria interna (terceira linha) | Avaliação independente da governança, dos riscos e dos controles para a alta administração | Auditoria da gestão de identidades em nuvem |
| **Externa de demonstrações ou de certificação** | Auditor independente ou organismo de certificação | Opinião ou certificação (por exemplo, ISO/IEC 27001, SOC 2 e PCI DSS) | Auditoria de certificação do SGSI |
| **Regulatória** | Autoridades e supervisores | Verificar o cumprimento de requisitos legais e setoriais | Inspeção sobre contratação de serviços de nuvem |
| **De segunda parte** | Cliente que audita o fornecedor | Verificar controles contratados | Auditoria de um cliente ao seu provedor de SaaS |
| **Autoavaliação e revisões técnicas** | Segunda linha (segurança, risco e conformidade) | Monitorar o cumprimento de padrões e preparar auditorias | Revisão de configuração com benchmark (pasta 16) |
| **Avaliações técnicas** (testes de intrusão e equipes roxas) | Equipes especializadas | Verificar a eficácia técnica sob ataque simulado | Pasta 16 |

Auditoria **não é** teste de intrusão nem varredura de vulnerabilidades: estes podem **fornecer evidências**, mas a auditoria avalia o **desenho e a eficácia dos controles frente a critérios**, com independência e relatório formal.

## 2. Modelo de Três Linhas

```mermaid
flowchart TD
    A["Órgão de governança: supervisão e responsabilização"] --> B["Primeira linha: gestão e equipes operacionais (donos dos riscos e dos controles)"]
    A --> C["Segunda linha: segurança, risco e conformidade (apoio, monitoramento e desafio)"]
    A --> D["Terceira linha: auditoria interna (avaliação independente e objetiva)"]
    E["Auditoria externa e reguladores"] -.-> A
```

| Linha | Papel na segurança em nuvem |
|---|---|
| Primeira | Equipes de plataforma e de produto implementam e operam os controles |
| Segunda | Define políticas e padrões, monitora a conformidade e as métricas (pasta 27) |
| Terceira | Avalia de forma independente a eficácia da governança, da gestão de riscos e dos controles, e reporta ao órgão de governança |

A auditoria **não assume responsabilidades de gestão** (por exemplo, implantar os controles que depois audita), para preservar a **independência**.

## 3. Normas e frameworks para auditoria

| Referência | Contribuição |
|---|---|
| **ISO 19011:2018** | Diretrizes para auditar sistemas de gestão: princípios, programa de auditoria e competência dos auditores |
| **ISO/IEC 27007:2020** | Diretrizes específicas para auditar sistemas de gestão da segurança da informação |
| **ISO/IEC TS 27008:2019** | Diretrizes para avaliar **controles técnicos** de segurança da informação |
| **ISO/IEC 27001:2022** e **27017:2015**, **27018:2019** | Requisitos do SGSI e controles específicos para nuvem e para dados pessoais em nuvem |
| **IIA** (Modelo de Três Linhas e Normas Globais de Auditoria Interna) | Princípios, independência, objetividade e desempenho da auditoria interna (confirme a versão vigente) |
| **ISACA ITAF** e **COBIT 2019** | Estrutura para auditoria de TI e objetivos de governança e gestão |
| **AICPA SOC 2** (Critérios dos Serviços de Confiança) | Relatórios de controles de provedores de serviços |
| **CSA CCM v4** e programa **STAR** | Controles específicos de nuvem, questionário (CAIQ) e atestações |
| Benchmarks técnicos (CIS, MCSB, FSBP) | Critérios de configuração por provedor (pastas 24 a 26) |

## 4. Particularidades da auditoria em nuvem

| Particularidade | Implicação para a auditoria |
|---|---|
| **Responsabilidade compartilhada** | Delimitar o que o cliente controla e o que se apoia em relatórios do provedor (arquivo 5) |
| **Ambientes efêmeros e dinâmicos** | A população muda continuamente; usar inventário em ponto no tempo e dados históricos (registros e configuração) |
| **Escala e multiplicidade de contas** | Amostragem e análise de dados completos por consulta, em vez de verificações manuais |
| **Acesso por API e IaC** | Evidências podem ser coletadas por consultas de leitura; o código de IaC é evidência do desenho do controle |
| **Controles preventivos e detectivos nativos** | Avaliar políticas organizacionais, SCPs, Azure Policy e restrições, e sua eficácia (pastas 24 a 26) |
| **Terceiros e subcontratados** | Cadeia de fornecimento (provedor, SaaS e serviços gerenciados): avaliar a confiança nos relatórios e nos contratos |
| **Residência e soberania de dados** | Verificar localização, replicação e transferências (LGPD) |
| **Direito de auditoria limitado** | Provedores de nuvem raramente permitem auditorias presenciais: usar certificações, relatórios e provas contratuais |

## 5. Ciclo de auditoria

```mermaid
flowchart LR
    A["1. Planejamento anual e por trabalho"] --> B["2. Preparação: escopo, critérios e programa"]
    B --> C["3. Execução: evidências e testes"]
    C --> D["4. Avaliação e achados"]
    D --> E["5. Relatório e resposta da gestão"]
    E --> F["6. Acompanhamento e encerramento"]
    F --> A
```

| Etapa | Principais produtos |
|---|---|
| Planejamento | Universo de auditoria, plano anual baseado em risco, recursos e cronograma |
| Preparação | Carta de trabalho, escopo, critérios, matriz de riscos e controles e programa de trabalho |
| Execução | Evidências, testes, papéis de trabalho e registros de entrevistas |
| Avaliação | Achados com critério, condição, causa, efeito e recomendação |
| Relatório | Relatório com conclusão, resposta da gestão e planos de ação |
| Acompanhamento | Verificação de correção e encerramento; reporte ao comitê |

## 6. Princípios e competências do auditor

| Princípio | Descrição |
|---|---|
| Independência e objetividade | Ausência de conflitos; julgamento isento |
| Ética e confidencialidade | Proteger as informações e os dados auditados (inclusive dados pessoais) |
| Cuidado profissional e competência | Conhecimento de nuvem, de IAM, de redes, de dados e de ferramentas; atualização contínua |
| Abordagem baseada em evidências | Conclusões sustentadas por evidências suficientes e apropriadas |
| Abordagem baseada em risco | Priorizar o que importa |
| Comunicação | Achados claros, justos e acionáveis; sem surpresas para a auditada |

## 7. Exemplo prático: auditoria interna de identidade em nuvem

| Etapa | Atividade |
|---|---|
| Planejamento | O tema "identidade em nuvem" foi priorizado pelo risco (credenciais de longa duração e privilégios) e pelo incidente do ano anterior |
| Escopo | 3 provedores, 48 contas, 120 projetos; critérios: política interna, CIS e MCSB |
| Execução | Exportações somente leitura de identidades, funções e credenciais; testes de desenho e de eficácia (arquivos 3 e 4) |
| Achados | 11 chaves privilegiadas de longa duração; 9 revisões de acesso sem evidência; política de contas de emergência não testada |
| Relatório | Opinião "parcialmente eficaz", respostas da gestão e plano de ação com datas |
| Acompanhamento | Verificação do fechamento em 120 dias, com reexecução dos testes |

## 8. Casos de uso corporativos

- Plano anual de auditoria de segurança em nuvem baseado em risco.
- Auditorias temáticas (identidade, dados, registros e resposta) com programas de trabalho padronizados.
- Preparação para auditorias externas e regulatórias.

## 9. Normas e frameworks relevantes

- ISO 19011:2018; ISO/IEC 27007:2020; ISO/IEC TS 27008:2019; ISO/IEC 27001:2022
- IIA (Três Linhas e Normas Globais); ISACA ITAF e COBIT 2019; AICPA SOC 2; CSA CCM v4
- LGPD; Resolução CMN 4.893/2021; Resolução BCB 85/2021; pastas 03, 11 e 12 deste repositório

## 10. Checklist operacional: fundamentos

- [ ] Tipos de auditoria e papéis das três linhas compreendidos e documentados
- [ ] Normas e critérios aplicáveis identificados (versões vigentes confirmadas)
- [ ] Particularidades da nuvem consideradas: responsabilidade compartilhada, efemeridade e terceiros
- [ ] Independência e objetividade preservadas; conflitos tratados
- [ ] Ciclo de auditoria definido, com produtos e responsáveis
- [ ] Competências da equipe avaliadas e plano de capacitação
- [ ] Revisão anual da metodologia

## 11. Referências

- ISO. ISO 19011:2018; ISO/IEC 27007:2020; ISO/IEC TS 27008:2019.
- IIA. Modelo de Três Linhas; Normas Globais de Auditoria Interna.
- Pastas 02, 03, 11 e 16 deste repositório.
