# Testes de Intrusão em Nuvem: Metodologia e Limites

> **Objetivo pedagógico:** compreender como são planejados e conduzidos os testes de intrusão em ambientes de nuvem, em nível **metodológico e defensivo**: fases, tipos de teste (caixa-preta, cinza e branca, e cenários de comprometimento presumido), áreas de foco específicas de nuvem, limites seguros (prova mínima, proibições e critérios de parada), correlação com a detecção, qualificação do avaliador, conteúdo dos entregáveis e como a organização deve se preparar e receber os resultados.

> **Escopo deste material:** conteúdo educacional para quem **contrata, planeja, acompanha e interpreta** testes de intrusão. Não contém instruções de exploração. Testes devem ser realizados apenas por profissionais qualificados, com autorização formal e dentro das regras de engajamento (arquivo 2).

## 1. O que é e para que serve

Um teste de intrusão em nuvem é uma avaliação **autorizada e dirigida** que tenta comprometer ativos para **demonstrar o impacto real** de falhas de configuração, de identidade, de aplicação e de desenho, simulando a conduta de um atacante dentro de limites combinados.

| Objetivo | Descrição |
|---|---|
| Verificar a explorabilidade | Confirmar se falhas teóricas ou reportadas por ferramentas são exploráveis no contexto |
| Demonstrar caminhos de ataque | Mostrar como falhas pequenas se encadeiam até dados ou funções críticas |
| Medir o impacto | Que dados e funções um atacante alcançaria |
| Validar controles e detecções | Quais controles resistiram e quais ataques foram detectados |
| Priorizar a correção | Evidência concreta para justificar investimentos |
| Atender a exigências | Normas e contratos que exigem testes periódicos (por exemplo, PCI DSS v4.0.1, requisito 11.4) |

## 2. Tipos de teste e cenários

| Tipo | Informações e acesso do avaliador | Uso |
|---|---|---|
| Caixa-preta | Nenhuma informação prévia além do alvo | Visão do atacante externo; menor eficiência |
| Caixa-cinza | Informações parciais e credenciais de baixo privilégio | **Mais comum em nuvem**: equilibra eficiência e realismo |
| Caixa-branca | Acesso a código, configuração e arquitetura | Máxima cobertura; testes aprofundados de sistemas críticos |

### Cenários de ponto de partida

| Cenário | Pergunta |
|---|---|
| Atacante externo sem acesso | O que é possível a partir da internet? |
| Comprometimento presumido (*assume breach*) de uma credencial de baixo privilégio | O que um atacante com uma credencial roubada de um desenvolvedor, de um usuário de suporte ou de uma carga conseguiria alcançar? |
| Comprometimento de uma carga de trabalho (por exemplo, uma aplicação vulnerável) | Quão longe vai o atacante a partir de uma função, de uma instância ou de um contêiner? |
| Agente interno malicioso | O que uma pessoa com acesso legítimo abusaria? |
| Locatário malicioso (em plataformas multi-inquilino) | Um cliente consegue acessar dados de outro? |
| Comprometimento do pipeline ou da cadeia de suprimentos | Quem controla a entrega controla a produção? |

O cenário de **comprometimento presumido** costuma gerar o maior valor: parte do princípio de que o primeiro acesso ocorrerá e testa o raio de impacto, a segmentação e a detecção.

## 3. Fases

```mermaid
flowchart TD
    A["1. Planejamento e autorização (arquivo 2)"] --> B["2. Reconhecimento e enumeração: superfície, identidades e serviços no escopo"]
    B --> C["3. Análise de vulnerabilidades e de configurações: falhas candidatas"]
    C --> D["4. Exploração controlada: confirmar a explorabilidade dentro das regras"]
    D --> E["5. Pós-exploração: avaliar privilégios, alcance e dados, com prova mínima"]
    E --> F["6. Análise de impacto e de detecção: o que foi visto pelo SOC"]
    F --> G["7. Relatório, apresentação e plano de correção"]
    G --> H["8. Limpeza e reteste"]
```

## 4. Áreas de foco específicas de nuvem

| Área | O que se avalia (em nível de objetivo) | Relação |
|---|---|---|
| Identidade e permissões | Credenciais expostas, permissões excessivas, cadeias de assunção de papéis, caminhos de escalonamento de privilégio e confianças entre contas | Pasta 06; ameaças 001 a 008 (pasta 14) |
| Serviço de metadados e credenciais de carga | Exposição de credenciais temporárias de instâncias e de funções por falhas de aplicação | Ameaça 019 |
| Armazenamento e dados | Exposição pública, compartilhamentos externos e acesso por credenciais comprometidas | Pastas 09 e 10 |
| Rede e exposição | Serviços de administração expostos, segmentação e controle de saída | Pasta 08 |
| Computação e contêineres | Imagens vulneráveis, privilégios dos contêineres e isolamento | Pastas 18 e 19 |
| Kubernetes | Exposição do servidor de API, RBAC, políticas de admissão e movimentação entre espaços de nomes | Pasta 20 |
| Funções sem servidor | Entradas de eventos, permissões e dependências | Pasta 18 |
| Pipelines e cadeia de suprimentos | Controle do pipeline, segredos, dependências e artefatos | Pasta 21; ameaças 027 a 030 |
| Aplicações e APIs | Autenticação, autorização por objeto, validação de entradas e lógica de negócio | OWASP Top 10 e API Security Top 10 |
| SaaS e identidade corporativa | Configurações do provedor de identidade, consentimentos de aplicativos e compartilhamentos | Pasta 12, arquivo 6 |
| Plano de controle e registros | Capacidade de um atacante de desabilitar registros e detecções, e de persistir | Pasta 13; ameaças 009 a 012 |
| Multi-inquilino | Isolamento entre locatários em plataformas próprias | Ameaça 031 |

## 5. Limites seguros

| Limite | Prática |
|---|---|
| Prova mínima de acesso | Demonstrar o acesso com o menor dado possível (por exemplo, a lista de nomes de objetos, a leitura de um registro de teste ou um arquivo marcador), sem copiar volumes de dados sensíveis |
| Nada de negação de serviço | Proibido por padrão e pelas políticas dos provedores |
| Sem dano à integridade | Não alterar nem apagar dados de produção; alterações de configuração apenas quando autorizadas, registradas e revertidas |
| Persistência | Proibida ou limitada a artefatos identificados e removidos ao final |
| Fora do escopo é fora do escopo | Ao encontrar caminhos para ativos não autorizados (por exemplo, um SaaS de terceiros), **parar e comunicar** |
| Credenciais encontradas | Não usar fora do escopo; relatar de forma imediata e proteger |
| Descoberta de comprometimento real | Parar a atividade correlata e acionar a resposta a incidentes |
| Dados pessoais e sensíveis | Mascarar em evidências e relatórios; notificar o responsável |
| Estabilidade da produção | Limitar a carga e as técnicas de risco; janelas aprovadas |
| Custos | Limites de gasto para recursos criados |

## 6. Qualificação do avaliador

| Aspecto | Critério |
|---|---|
| Experiência em nuvem | Conhecimento comprovado da plataforma avaliada (identidade, serviços e modelos de ameaças), e não apenas de testes de redes tradicionais |
| Certificações e padrões | Certificações reconhecidas de teste de intrusão e de nuvem; práticas alinhadas a padrões (por exemplo, PTES e OWASP) |
| Referências e histórico | Projetos similares e referências verificáveis |
| Metodologia e qualidade de relatórios | Amostras de relatórios com achados reproduzíveis e recomendações claras |
| Confidencialidade e segurança do avaliador | Controles de proteção de evidências; verificação de antecedentes; seguros |
| Independência | Sem conflitos de interesse (por exemplo, quem implementou não avalia sozinho) |
| Aderência às regras | Compromisso formal com as regras de engajamento |

## 7. Preparação da organização e correlação com a detecção

| Prática | Descrição |
|---|---|
| Preparar o ambiente | Ambiente de homologação espelhado, dados de teste, contas de teste e janelas |
| Identificar o avaliador | IPs de origem e contas dedicadas, para correlação e *deconfliction* |
| Registrar e preservar os registros | Garantir que os registros do período estejam completos e retidos |
| Medir a detecção | Para cada atividade relevante do avaliador (registrada no diário), verificar se houve alerta, em quanto tempo e se a resposta foi adequada |
| Mapear ao ATT&CK | Relacionar as técnicas usadas às detecções esperadas (pasta 13, arquivo 4) |
| Aprender com o que não foi detectado | Cada atividade não detectada gera uma ação de detecção ou de prevenção |
| Evitar "ajustes especiais" | Não reforçar controles só para o teste: avaliar o ambiente como ele está |

### Matriz de correlação (modelo)

| Atividade do avaliador (resumo) | Técnica ATT&CK | Detecção esperada | Alerta gerado? | Tempo até o alerta | Resposta adequada? | Ação |
|---|---|---|---|---|---|---|
| Enumeração de permissões com credencial de baixo privilégio | T1087.004 e T1069.003 | Volume anômalo de consultas de IAM | Não | n/a | n/a | Criar detecção |
| Uso de credencial de carga fora da carga | T1552.005 e T1078.004 | Uso de credencial de instância por origem externa | Sim | 12 min | Sim | Manter |
| Acesso à lista de objetos de um armazenamento sensível | T1619 e T1530 | Acesso fora do padrão a dados restritos | Parcial | 3 h | Parcial | Ajustar limiar e rota |

## 8. Entregáveis

| Entregável | Conteúdo |
|---|---|
| Resumo executivo | Objetivos, resultado geral, riscos principais e recomendações estratégicas, em linguagem não técnica |
| Escopo e metodologia | O que foi testado, como e quando, limitações |
| Caminhos de ataque | Narrativa dos encadeamentos de falhas até o impacto, com diagramas |
| Achados | Fichas com severidade, evidência, impacto, recomendação e referências (arquivo 7) |
| Observações positivas | Controles que resistiram |
| Correlação com a detecção | Matriz do item 7 |
| Anexos | Diário de atividades, evidências mascaradas e lista de recursos criados e removidos |
| Apresentação | Reunião de devolutiva com as equipes técnicas e com a liderança |
| Reteste | Verificação das correções dos achados críticos e altos |

## 9. Exemplo prático: teste de intrusão com comprometimento presumido

| Item | Descrição |
|---|---|
| Objetivo | Verificar se uma credencial de baixo privilégio de suporte pode levar a dados de cartões ou à alteração do pipeline |
| Ponto de partida | Credencial de usuário de suporte e documentação da arquitetura (caixa-cinza) |
| Resultado resumido | Um papel de suporte podia assumir outro papel com permissões de leitura amplas por uma relação de confiança sem condições; o papel de leitura alcançava um armazenamento de relatórios com dados pessoais; o pipeline resistiu (revisão obrigatória e identidade federada) |
| Prova mínima | Listagem de nomes de objetos e leitura de um arquivo marcador, sem cópia de dados |
| Detecção | A assunção do papel foi detectada em 14 minutos; o acesso aos relatórios não gerou alerta |
| Achados | 1 crítico (confiança excessiva entre papéis), 2 altos (permissões amplas de leitura e ausência de detecção de acesso a dados) e 5 médios |
| Ações | Condições nas políticas de confiança, remoção de permissões, detecção de acesso a dados restritos e reteste em 30 dias |
| Resultado | Achado crítico corrigido em 6 dias; reteste confirmou a correção; nova detecção validada em exercício roxo posterior | |

## 10. Casos de uso corporativos

- Testes de intrusão anuais de sistemas críticos e de plataformas compartilhadas, com cenário de comprometimento presumido.
- Teste antes da entrada em produção de novos sistemas críticos.
- Uso dos resultados como evidência para clientes, reguladores e auditores.

## 11. Normas e frameworks relevantes

- NIST SP 800-115; NIST SP 800-53 Rev. 5 (CA-8, testes de penetração); PTES; OWASP Web Security Testing Guide, Top 10 e API Security Top 10; OSSTMM
- PCI DSS v4.0.1 (11.4, testes de penetração internos e externos, incluindo segmentação); ISO/IEC 27002:2022 (8.29, testes de segurança em desenvolvimento e aceitação)
- MITRE ATT&CK for Cloud; Resolução CMN 4.893/2021 (testes e cenários de incidentes)

## 12. Checklist operacional: testes de intrusão

- [ ] Objetivo, escopo, cenário (por exemplo, comprometimento presumido) e tipo de teste definidos
- [ ] Autorização formal, regras de engajamento e conformidade com as políticas do provedor (arquivo 2)
- [ ] Avaliador qualificado e independente, com compromisso formal com as regras
- [ ] Ambiente, contas de teste, janelas e contatos preparados; IPs de origem registrados
- [ ] Limites seguros aplicados (prova mínima, sem negação de serviço, sem persistência e critérios de parada)
- [ ] Diário de atividades do avaliador mantido e correlacionado com a detecção do SOC
- [ ] Relatório com caminhos de ataque, achados reproduzíveis, observações positivas e matriz de detecção
- [ ] Limpeza verificada e acessos revogados
- [ ] Plano de correção com responsáveis e prazos; reteste dos críticos e altos
- [ ] Lições aplicadas à modelagem de ameaças, às detecções e à arquitetura

## 13. Referências

- Scarfone, K. et al. NIST SP 800-115. 2008.
- PTES (pentest-standard.org); OWASP. Web Security Testing Guide; API Security Top 10.
- PCI Security Standards Council. Penetration Testing Guidance.
- MITRE. ATT&CK for Cloud (documentação).
- Pastas 06, 13, 14 e 22 deste repositório.
