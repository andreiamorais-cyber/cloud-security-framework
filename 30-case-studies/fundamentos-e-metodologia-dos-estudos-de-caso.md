# Fundamentos e Metodologia dos Estudos de Caso

> **Objetivo pedagógico:** aprender a analisar incidentes e programas de segurança em nuvem de forma estruturada: reconstruir a **linha do tempo**, mapear técnicas do **MITRE ATT&CK for Cloud**, identificar **falhas e acertos de controle**, distinguir **causa raiz de causa imediata**, avaliar a **resposta** e transformar as **lições** em ações e métricas.

> **Aviso:** os casos desta pasta são **fictícios** e baseados em padrões. Os identificadores de técnicas do ATT&CK e as normas citadas devem ter as **versões vigentes confirmadas**.

## 1. Modelo de análise de um caso

| Seção | Pergunta | Produto |
|---|---|---|
| Resumo | O que aconteceu, em poucas linhas? | Parágrafo executivo |
| Contexto | Quem é a organização, que nuvens usa e que dados trata? | Descrição do ambiente |
| Linha do tempo | Em que ordem os eventos ocorreram, e quando foram detectados? | Diagrama e tabela |
| Análise técnica | Como o atacante ou a falha operou? | Mapeamento ATT&CK for Cloud |
| Falhas e acertos de controle | Que controles falharam, não existiam ou funcionaram? | Tabela ligada às pastas do repositório |
| Resposta e recuperação | Como foi a contenção, a preservação, a erradicação e a recuperação? | Avaliação do processo |
| Aspectos legais e de comunicação | Que obrigações e comunicações se aplicaram? | Lista de obrigações |
| Impacto | Quais as consequências para dados, serviços e negócio? | Quantificação |
| Causas raiz | Por que ocorreu, além da causa imediata? | Cinco porquês |
| Ações corretivas | O que mudar, em que ordem e com que métricas? | Plano e indicadores |
| Lições | O que isso ensina para outras organizações? | Síntese |

## 2. Distinção entre causas

| Tipo | Pergunta | Exemplo |
|---|---|---|
| **Causa imediata** | O que disparou o evento? | Uma chave de acesso exposta foi usada |
| **Causa contribuinte** | O que ampliou o impacto ou a chance? | Privilégio excessivo e ausência de alertas |
| **Causa raiz** | Que falha sistêmica permitiu isso? | Ausência de política que impeça chaves de longa duração e de dono para credenciais de pipeline |

Uma ação corretiva que trate apenas a causa imediata **não evita a reincidência**.

## 3. Ciclo de ataque em nuvem (referência)

```mermaid
flowchart LR
    A["Acesso inicial: credenciais, vulnerabilidade, terceiro"] --> B["Descoberta de serviços e de recursos"]
    B --> C["Escalonamento de privilégio e persistência"]
    C --> D["Evasão de defesas: registros e detecções"]
    D --> E["Coleta e exfiltração de dados"]
    E --> F["Impacto: destruição, extorsão ou abuso de recursos"]
```

| Fase | Técnicas ATT&CK for Cloud (exemplos) |
|---|---|
| Acesso inicial | T1078.004 (contas de nuvem válidas), T1190 (aplicação exposta), T1566 (phishing), T1195 (cadeia de suprimentos), T1199 (relação de confiança) |
| Credenciais | T1552.001 (credenciais em arquivos), T1552.005 (API de metadados), T1528 (roubo de token de aplicação) |
| Descoberta | T1580 (infraestrutura de nuvem), T1526 (serviços de nuvem), T1619 (objetos de armazenamento) |
| Persistência | T1098 e T1098.001 (credenciais adicionais), T1136.003 (criar conta de nuvem) |
| Evasão | T1562.008 (desabilitar ou modificar registros), T1578 (modificar infraestrutura de computação) |
| Exfiltração | T1530 (dados de armazenamento em nuvem), T1537 (transferência para outra conta), T1567 (serviço web) |
| Impacto | T1485 (destruição de dados), T1490 (impedir recuperação), T1486 (criptografia para impacto), T1496 (sequestro de recursos) |

## 4. Padrões de incidentes publicamente conhecidos (para pesquisa)

Os padrões abaixo são **amplamente discutidos** em fontes públicas; use-os como ponto de partida e **confirme os fatos nas fontes primárias** (relatórios dos envolvidos, autoridades e análises independentes).

| Padrão | Característica | Pastas relacionadas |
|---|---|---|
| Tomada de conta de nuvem com destruição de dados e de backups | Acesso ao console por credenciais comprometidas e exclusão de recursos e de backups na mesma conta | 06, 09, 22 |
| Vulnerabilidade de aplicação (SSRF) com roubo de credenciais de instância e leitura de dados | Metadados sem proteção e papel com privilégio excessivo | 18 e 25 |
| Credenciais sem MFA de clientes de uma plataforma de dados | Contas de serviço e de usuários sem autenticação forte | 06 e 27 |
| Comprometimento da cadeia de suprimentos de uma ferramenta de CI | Segredos de pipelines extraídos por componente adulterado | 21 |
| Comprometimento de chaves de assinatura de identidade | Tokens forjados com acesso a serviços de e-mail | 06 e 07 |

## 5. Rubrica de avaliação da análise

| Critério | Insuficiente | Adequado | Excelente |
|---|---|---|---|
| Linha do tempo | Incompleta ou sem detecção | Eventos e detecção identificados | Tempos (MTTD, MTTA, MTTC e MTTR) calculados e interpretados |
| Mapeamento técnico | Sem técnicas | Técnicas principais mapeadas | Técnicas, controles e detecções associados |
| Causas raiz | Só causa imediata | Causas imediata e contribuintes | Causas raiz sistêmicas com cinco porquês |
| Controles | Lista genérica | Controles ligados às pastas | Falhas, acertos e prioridades justificadas |
| Resposta | Descrição superficial | Etapas do ciclo avaliadas | Preservação de evidências, comunicação e lições |
| Ações corretivas | Genéricas | Específicas e com donos | Priorizadas, com prazos e métricas |
| Comunicação | Sem aspecto legal | Obrigações listadas | Prazos, responsáveis e conteúdo das comunicações |

## 6. Ética e proteção

| Tema | Orientação |
|---|---|
| Dados | Usar apenas dados fictícios ou anonimizados |
| Técnicas | As análises são **defensivas**; não replique técnicas ofensivas em ambientes reais ou sem autorização |
| Laboratório | Exercícios técnicos somente em contas e projetos de laboratório, com funções de leitura quando possível |
| Linguagem | Evitar culpar pessoas: concentrar-se em processos, controles e decisões (cultura de aprendizado, sem atribuição de culpa) |
| Confidencialidade | Em casos reais da sua organização, respeitar sigilo e a classificação das informações |

## 7. Casos de uso corporativos

- Treinamento de equipes de segurança, de plataforma, de risco, jurídico e auditoria com casos integrados.
- Exercícios de mesa baseados nos casos, com papéis e injeções de eventos (pasta 22).
- Revisão pós-incidente (*post-mortem*) padronizada com o modelo de análise.

## 8. Normas e frameworks relevantes

- MITRE ATT&CK for Cloud; NIST SP 800-61 Rev. 3; ISO/IEC 27035; NIST CSF 2.0
- ISO/IEC 27001:2022 (ações corretivas e melhoria); ISO 31000:2018
- LGPD e regulação setorial; pastas 22, 23 e 27 a 29 deste repositório

## 9. Checklist operacional: análise de caso

- [ ] Resumo, contexto e linha do tempo com tempos de detecção e de resposta
- [ ] Mapeamento ATT&CK for Cloud e identificação de falhas e acertos de controle
- [ ] Causa imediata, contribuintes e raiz distinguidas
- [ ] Resposta, preservação de evidências e comunicação avaliadas
- [ ] Ações corretivas priorizadas, com donos, prazos e métricas
- [ ] Lições registradas e ligadas às pastas do repositório
- [ ] Revisão sem atribuição de culpa

## 10. Referências

- MITRE. ATT&CK for Cloud.
- NIST. SP 800-61 Rev. 3.
- Pastas 14, 22, 23 e 27 deste repositório.
