# Fundamentos de Avaliações de Segurança em Nuvem

> **Objetivo pedagógico:** compreender o que são avaliações de segurança em nuvem e por que existem; distinguir os tipos (revisão de configuração, revisão de arquitetura, avaliação de vulnerabilidades, teste de intrusão, equipe vermelha, equipe roxa, avaliação baseada em ameaças, avaliação de maturidade, avaliação de terceiros e auditoria); escolher o tipo adequado a cada pergunta; entender independência, frequência e gatilhos; e aplicar o ciclo de uma avaliação (planejar, executar, reportar, corrigir e verificar).

## 1. Por que avaliar

Controles existem no papel e no código, mas **funcionam ou não na prática**. Avaliações respondem a perguntas que o monitoramento contínuo e as varreduras não respondem sozinhos:

| Pergunta | Tipo de avaliação |
|---|---|
| "Nossas contas e serviços seguem a linha de base?" | Revisão de configuração |
| "O desenho protege contra as ameaças modeladas?" | Revisão de arquitetura |
| "Que vulnerabilidades conhecidas existem?" | Avaliação de vulnerabilidades (pasta 15) |
| "Um atacante consegue chegar aos dados críticos?" | Teste de intrusão |
| "Nossa equipe detecta e responde a um adversário realista?" | Equipe vermelha |
| "Nossas detecções cobrem as técnicas relevantes?" | Equipe roxa |
| "Nossos fornecedores protegem nossos dados?" | Avaliação de terceiros |
| "Qual o nível de maturidade do programa?" | Avaliação de maturidade |
| "Atendemos aos requisitos e às evidências?" | Auditoria (pasta 29) |

## 2. Tipos de avaliação

| Tipo | Objetivo | Método | Resultado típico | Nível de intrusão |
|---|---|---|---|---|
| Revisão de configuração (postura) | Verificar configurações contra linhas de base | Ferramentas de leitura, benchmarks e inspeção | Lista de desvios por serviço e severidade | Nenhum (somente leitura) |
| Revisão de arquitetura | Verificar se o desenho trata as ameaças | Entrevistas, diagramas e modelo de ameaças | Lacunas de desenho e recomendações | Nenhum |
| Avaliação de vulnerabilidades | Identificar vulnerabilidades conhecidas em ativos | Varredura e análise (pasta 15) | Lista priorizada de vulnerabilidades | Baixo |
| Teste de intrusão | Verificar se vulnerabilidades e falhas são exploráveis e qual o impacto | Testes manuais e automatizados, autorizados | Caminhos de ataque comprovados e impacto | Moderado a alto |
| Equipe vermelha (*red team*) | Testar detecção e resposta contra um adversário realista, com objetivos definidos | Emulação de adversário, furtiva, de longa duração | Objetivos atingidos, tempo de detecção e lacunas de resposta | Alto |
| Equipe roxa (*purple team*) | Melhorar as detecções com colaboração entre ataque e defesa | Emulação de técnicas com observação conjunta | Cobertura de detecção e ajustes | Moderado (controlado) |
| Avaliação baseada em ameaças | Testar com cenários derivados de inteligência de ameaças | TIBER-EU, CBEST e TLPT | Resiliência contra ameaças específicas | Alto, regulado |
| Avaliação de maturidade | Medir a capacidade do programa | Modelos de maturidade e entrevistas | Nível por domínio e plano de evolução | Nenhum |
| Avaliação de terceiros | Verificar controles de fornecedores | Questionários, relatórios e evidências | Risco do fornecedor e condições | Nenhum |
| Auditoria | Verificação independente e formal contra critérios | Amostragem e evidências | Opinião e não conformidades | Nenhum |
| Programa de divulgação e recompensas | Receber relatos de pesquisadores externos | Canal público, com regras | Vulnerabilidades reportadas | Variável |

```mermaid
flowchart TD
    A["Avaliações de segurança em nuvem"] --> B["Verificação de controles e desenho"]
    A --> C["Verificação de explorabilidade"]
    A --> D["Verificação de detecção e resposta"]
    A --> E["Verificação de terceiros e de conformidade"]
    B --> B1["Revisão de configuração"]
    B --> B2["Revisão de arquitetura"]
    C --> C1["Avaliação de vulnerabilidades"]
    C --> C2["Teste de intrusão"]
    D --> D1["Equipe roxa"]
    D --> D2["Equipe vermelha"]
    D --> D3["Baseada em ameaças (TIBER-EU, CBEST e TLPT)"]
    E --> E1["Avaliação de provedores e fornecedores"]
    E --> E2["Auditoria interna e externa"]
```

## 3. Diferenças que costumam ser confundidas

| Confusão | Esclarecimento |
|---|---|
| Varredura de vulnerabilidades e teste de intrusão | A varredura **lista** vulnerabilidades por detecção automática; o teste de intrusão **explora e encadeia** falhas para demonstrar impacto, com análise humana |
| Teste de intrusão e equipe vermelha | O teste de intrusão busca **o maior número de falhas** no escopo, geralmente sem sigilo; a equipe vermelha busca **atingir objetivos** com furtividade para testar a defesa |
| Equipe vermelha e equipe roxa | A vermelha opera de forma **independente** e oculta; a roxa opera de forma **colaborativa**, com a defesa observando cada técnica |
| Avaliação de configuração e gestão de postura contínua | A avaliação é **pontual** e aprofundada; a gestão de postura (pasta 17) é **contínua** e automatizada |
| Avaliação e auditoria | A avaliação pode ser interna e orientada à melhoria; a auditoria é **formal, independente e baseada em critérios** (pasta 29) |

## 4. Independência e quem avalia

| Modelo | Vantagens | Limitações |
|---|---|---|
| Equipe interna (primeira linha ou equipe de segurança) | Conhecimento do ambiente, custo, frequência | Menor independência; possíveis vieses |
| Equipe interna independente (segunda ou terceira linha) | Independência organizacional | Capacidade técnica limitada em especialidades |
| Terceiro especializado | Independência, visão externa, experiência ampla | Custo, curva de aprendizado do ambiente, confidencialidade |
| Pesquisadores externos (divulgação e recompensas) | Diversidade de abordagens | Menor controle do escopo e do momento |
| Provedor de nuvem ou fornecedor | Conhecimento da plataforma | Conflito de interesses se avaliar seu próprio serviço |

Critério: quanto mais **crítico o ambiente** e mais **exigente o público** (reguladores, clientes e conselho), maior a independência necessária. Alterne os avaliadores externos periodicamente para variar as perspectivas.

## 5. Frequência e gatilhos

| Gatilho | Avaliação sugerida |
|---|---|
| Novo sistema crítico ou mudança relevante de arquitetura | Revisão de arquitetura e teste de intrusão antes da entrada em produção |
| Ciclo anual | Teste de intrusão dos sistemas críticos; revisão de configuração aprofundada; avaliação de terceiros críticos |
| Contínuo | Gestão de postura e varredura de vulnerabilidades (pastas 15 e 17) |
| Semestral ou anual | Equipe roxa sobre as técnicas priorizadas pela modelagem de ameaças |
| A cada 2 a 3 anos (ou conforme regulação) | Equipe vermelha ou avaliação baseada em ameaças |
| Após incidente relevante | Avaliação dirigida do cenário e revisão das lições |
| Exigência regulatória, contratual ou de certificação | Avaliação conforme o requisito (por exemplo, varreduras e testes periódicos do PCI DSS) |
| Aquisição, fusão ou novo provedor | Avaliação de integração e de due diligence |

## 6. Ciclo de uma avaliação

```mermaid
flowchart TD
    A["1. Definir objetivo e pergunta a responder"] --> B["2. Planejar: escopo, regras de engajamento, autorização e riscos (arquivo 2)"]
    B --> C["3. Executar: coletar evidências e testar dentro das regras"]
    C --> D["4. Analisar: classificar, validar e agrupar achados por causa"]
    D --> E["5. Reportar: relatório, apresentação e plano de ação (arquivo 7)"]
    E --> F["6. Corrigir: responsáveis e prazos"]
    F --> G["7. Verificar: reteste e confirmação"]
    G --> H["8. Aprender: indicadores, lições e melhoria do programa"]
    H --> A
```

## 7. Resultados que agregam valor

| Resultado | Característica |
|---|---|
| Achados reproduzíveis | Evidência suficiente para a equipe reproduzir e entender |
| Impacto contextualizado | Ligado a ativos, dados e processos de negócio |
| Causa raiz | Distinguir falhas pontuais de falhas sistêmicas |
| Recomendações acionáveis | Específicas, priorizadas e com responsáveis possíveis |
| Observações positivas | Controles eficazes que devem ser preservados |
| Métricas de detecção e resposta | Tempo de detecção, técnicas detectadas e lacunas |
| Verificação da correção | Reteste dos achados críticos e altos |

## 8. Exemplo prático: escolhendo a avaliação certa

| Situação | Pergunta | Avaliação escolhida |
|---|---|---|
| Nova plataforma de pagamentos prestes a entrar em produção | "O desenho resiste às ameaças modeladas e há caminhos para os dados de cartões?" | Revisão de arquitetura e teste de intrusão grey box, com acesso de baixo privilégio |
| Ambiente com 60 contas, sem revisão há 18 meses | "Estamos alinhados à linha de base?" | Revisão de configuração com ferramentas de leitura e amostragem manual |
| SOC recém-estruturado | "Nossas detecções funcionam?" | Equipe roxa com 20 técnicas priorizadas |
| Instituição financeira sujeita à regulação europeia | "Resistimos a um adversário real contra serviços críticos?" | Avaliação baseada em ameaças (TLPT) conforme a regulação aplicável |
| Contratação de um SaaS que tratará dados pessoais | "O fornecedor protege os dados e cumpre a LGPD?" | Avaliação de terceiros com relatório SOC 2, questionário e cláusulas |

## 9. Casos de uso corporativos

- Programa anual de avaliações com tipos, frequências e responsáveis definidos.
- Seleção e gestão de avaliadores externos, com critérios de qualificação e de independência.
- Integração dos resultados ao registro de riscos e ao plano de melhoria da segurança.

## 10. Normas e frameworks relevantes

- NIST SP 800-115 (testes técnicos de segurança); NIST SP 800-53A Rev. 5 (avaliação de controles); NIST SP 800-53 Rev. 5 (CA-2 avaliações de controles; CA-8 testes de penetração; RA-5)
- ISO/IEC 27007:2020 (auditoria de SGSI); ISO/IEC 27008:2019 (avaliação de controles); ISO 19011:2018 (auditoria de sistemas de gestão); ISO/IEC 27001:2022 (9.2 e 9.3)
- PTES (Penetration Testing Execution Standard); OWASP Web Security Testing Guide; OSSTMM; certificações e padrões de empresas de teste (por exemplo, CREST)
- CSA CCM v4 (AAC, auditoria e garantia); PCI DSS v4.0.1 (11.4, testes de penetração); Resolução CMN 4.893/2021 (testes e cenários de incidentes)

## 11. Checklist operacional: base do programa de avaliações

- [ ] Tipos de avaliação definidos, com a pergunta que cada um responde
- [ ] Frequência e gatilhos por criticidade documentados
- [ ] Critérios de independência e de qualificação de avaliadores
- [ ] Ciclo da avaliação padronizado (planejar, executar, reportar, corrigir e verificar)
- [ ] Resultados integrados ao registro de riscos e ao plano de ação
- [ ] Reteste obrigatório para achados críticos e altos
- [ ] Revisão anual do programa

## 12. Referências

- Scarfone, K. et al. NIST SP 800-115. 2008.
- Joint Task Force. NIST SP 800-53A Rev. 5: Assessing Security and Privacy Controls. 2022.
- ISO/IEC 27007:2020; ISO/IEC 27008:2019; ISO 19011:2018.
- PTES (pentest-standard.org); OWASP Web Security Testing Guide; OSSTMM (ISECOM).
- Pastas 04, 15, 17 e 29 deste repositório.
