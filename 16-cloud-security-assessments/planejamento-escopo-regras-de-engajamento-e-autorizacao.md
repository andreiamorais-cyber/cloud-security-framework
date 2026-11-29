# Planejamento, Escopo, Regras de Engajamento e Autorização

> **Objetivo pedagógico:** planejar uma avaliação de segurança em nuvem de forma segura e legal: definir objetivos e escopo (contas, regiões, serviços, aplicações e locatários de SaaS), estabelecer regras de engajamento (técnicas permitidas e proibidas, janelas, contatos e critérios de parada), obter autorização formal, respeitar as políticas de testes dos provedores, tratar dados pessoais e informações sensíveis encontradas, definir a comunicação com o SOC e planejar a limpeza ao final.

> **Aviso:** este material é educacional e não constitui assessoria jurídica. Consulte o jurídico e o contrato do provedor antes de qualquer teste. Testes sem autorização podem configurar crime e violação contratual.

## 1. Por que o planejamento é crítico

| Risco sem planejamento | Consequência |
|---|---|
| Testar ativos que não são seus (por exemplo, SaaS de terceiros ou infraestrutura do provedor) | Violação contratual e legal |
| Escopo vago | Lacunas de cobertura ou testes fora do que foi autorizado |
| Sem regras de engajamento | Danos a produção, indisponibilidade e perda de dados |
| Sem comunicação | O SOC trata o teste como incidente real, ou o incidente real passa por teste |
| Sem tratamento de dados | Exposição de dados pessoais e de segredos nos próprios relatórios |
| Sem limpeza | Contas, chaves e recursos de teste esquecidos viram riscos |

## 2. Fases do planejamento

```mermaid
flowchart TD
    A["Iniciação: objetivo, patrocinador, orçamento e prazo"] --> B["Definição do escopo: ativos, ambientes, técnicas e exclusões"]
    B --> C["Regras de engajamento: permitido, proibido, janelas, contatos e critérios de parada"]
    C --> D["Autorização formal: carta, contrato, confidencialidade e conformidade com o provedor"]
    D --> E["Reunião de abertura: papéis, canais, credenciais e dados de teste"]
    E --> F["Execução com comunicação contínua e registro de atividades"]
    F --> G["Encerramento: limpeza, devolução de acessos, evidências protegidas e relatório"]
```

## 3. Escopo

| Elemento | Perguntas e conteúdo |
|---|---|
| Objetivo | Que pergunta a avaliação deve responder? Por que agora? |
| Contas, assinaturas e projetos | Quais identificadores estão incluídos? Produção, homologação e desenvolvimento? |
| Regiões | Quais regiões estão no escopo? |
| Serviços e componentes | Computação, armazenamento, bancos, identidade, rede, funções, contêineres, pipelines e SaaS |
| Aplicações e APIs | Nomes, endereços e ambientes |
| Identidades | Quais usuários e papéis o avaliador receberá? Há credenciais de baixo privilégio para cenários *assume breach*? |
| Tipo de teste | Caixa-preta (sem informações), caixa-cinza (informações e acesso parciais) ou caixa-branca (acesso total e código) |
| Dados | Há dados reais? Quais classificações? Que dados de teste serão usados? |
| Exclusões | Sistemas frágeis, serviços de terceiros sem autorização, infraestrutura do provedor, dados proibidos |
| Janelas | Dias e horários, restrições de períodos críticos (fechamentos e picos) |
| Origem dos testes | Endereços IP de origem dos avaliadores, para identificação e *deconfliction* |
| Dependências | Aprovações de terceiros e de provedores; ambiente espelho |
| Resultados esperados | Formato do relatório, apresentação e reteste |

## 4. Regras de engajamento (RoE)

### 4.1 Técnicas

| Categoria | Orientação |
|---|---|
| Permitido (exemplos) | Enumeração e análise de configuração; testes de autorização; exploração controlada de falhas no escopo para demonstrar impacto; uso de credenciais fornecidas; movimentação lateral dentro do escopo acordado |
| Permitido com aprovação prévia | Acesso a dados reais além do mínimo para prova; engenharia social; testes em horários de pico; técnicas com risco de instabilidade; criação de recursos que gerem custos relevantes |
| Proibido (padrão) | Negação de serviço; ataques à infraestrutura do provedor ou a outros locatários; exfiltração de dados reais além da prova mínima; destruição ou alteração de dados de produção; persistência que permaneça após o teste; uso de credenciais de terceiros fora do escopo |
| Prova mínima de acesso | Demonstrar o acesso com o menor dado possível (por exemplo, listar nomes de objetos, ler um registro de teste ou usar um marcador), sem copiar volumes de dados sensíveis |

### 4.2 Operação

| Tema | Regra |
|---|---|
| Contatos | Lista de contatos 24 horas (patrocinador, líder técnico, SOC e jurídico) |
| Critérios de parada | Impacto na produção, descoberta de comprometimento real, exposição inesperada de dados sensíveis ou solicitação do patrocinador |
| Descoberta de comprometimento real | **Parar** a atividade correlata e escalar imediatamente ao responsável de resposta a incidentes (pasta 22) |
| Registro de atividades | Registro horário das ações, com origem e alvo, para correlação com os registros da organização |
| Comunicação com o SOC | Modelo **informado** (o SOC sabe), **parcialmente informado** (somente a liderança sabe) ou **cego** (equipe vermelha), definido de forma explícita |
| Contas e recursos de teste | Identificados por etiquetas e por prefixos para identificação e limpeza |
| Custos | Limites de gastos para recursos criados |
| Alterações | Qualquer alteração na configuração é registrada e revertida ao final |
| Dados sensíveis encontrados | Notificar o responsável, proteger e não incluir em relatórios (usar mascaramento) |

## 5. Autorização e aspectos legais

| Elemento | Descrição |
|---|---|
| Carta de autorização | Documento assinado pela alçada competente que autoriza o avaliador, descreve o escopo, o período e as técnicas, e identifica os responsáveis |
| Contrato e confidencialidade | Escopo, responsabilidades, limitação de responsabilidade, confidencialidade, propriedade e retenção de resultados |
| Conformidade com as políticas do provedor | Verificar a política de testes de segurança do provedor vigente antes do início (item 6) |
| Autorização de terceiros | Para SaaS, provedores gerenciados e infraestrutura compartilhada, obter autorização do titular; o cliente não pode autorizar o que não controla |
| Dados pessoais | Se houver acesso possível a dados pessoais, formalizar o papel do avaliador (operador, quando aplicável), o dever de sigilo e as medidas de proteção (LGPD, pasta 11, arquivo 6) |
| Legislação | No Brasil, o acesso não autorizado a dispositivos informáticos pode configurar crime (art. 154-A do Código Penal, incluído pela Lei 12.737/2012 e alterado pela Lei 14.155/2021); a autorização formal e o respeito ao escopo são essenciais |
| Seguros e responsabilidades | Seguro de responsabilidade profissional do avaliador, quando aplicável |
| Regulação setorial | Requisitos de testes e de relato a reguladores (por exemplo, a Resolução CMN 4.893/2021) |

## 6. Políticas de testes dos provedores

Os provedores de nuvem publicam políticas que definem o que o cliente pode testar em seus próprios recursos sem aprovação prévia e o que é proibido. **Leia a versão vigente antes de cada avaliação:**

| Provedor | Política (referência) | Pontos usuais |
|---|---|---|
| AWS | Política de suporte ao cliente para testes de penetração (*AWS Customer Support Policy for Penetration Testing*) | Testes em serviços permitidos sem aprovação prévia; atividades proibidas, como inundação de rede e negação de serviço; respeitar os termos de uso |
| Microsoft Azure | Regras de engajamento para testes de penetração em nuvem da Microsoft (*Microsoft Cloud Penetration Testing Rules of Engagement*) | Sem aprovação prévia para testes dentro das regras; proibido acessar dados de outros clientes, realizar negação de serviço e atacar a infraestrutura da Microsoft |
| Google Cloud | Termos de serviço e política de uso aceitável | Testes nos próprios recursos permitidos, respeitando a política de uso aceitável; não atacar a infraestrutura do Google nem outros clientes |

Os textos e as listas de serviços mudam: confirme na documentação oficial. Para SaaS (por exemplo, plataformas de colaboração e de gestão de identidades), consulte a política do fornecedor e peça autorização.

## 7. Comunicação com o SOC e deconfliction

| Modelo | Quando usar | Cuidados |
|---|---|---|
| Informado | Testes de intrusão, revisões e equipes roxas: o SOC sabe quando e o que será testado | Evita falsos incidentes; reduz o valor de teste da detecção, mas permite ajustes |
| Parcialmente informado (célula branca) | Equipe vermelha: somente um grupo restrito (célula branca) sabe do exercício | Necessário um canal para *deconfliction* (identificar se uma atividade é do exercício) |
| Cego | Avaliações de resposta realistas | Exige cuidado extra; a liderança deve aprovar; manter a capacidade de interromper |

**Deconfliction:** quando o SOC identifica uma atividade suspeita durante o exercício, a célula branca verifica, com os registros de atividades e com os IPs de origem, se é do exercício. Se for, orienta a **continuar a resposta até um ponto acordado** (para medir a resposta) ou a encerrar a investigação.

## 8. Modelos de documentos

### 8.1 Carta de autorização (estrutura)

| Campo | Conteúdo |
|---|---|
| Organização autorizante e responsável | Nome, cargo e contato |
| Avaliador e equipe | Empresa ou área, nomes e contatos |
| Objetivo | Descrição |
| Escopo | Contas, regiões, serviços, aplicações, endereços e exclusões |
| Período e janelas | Datas e horários |
| Técnicas autorizadas e proibidas | Referência às regras de engajamento |
| Origem dos testes | Endereços IP de origem |
| Contatos de emergência | 24 horas |
| Declaração | A organização declara ter a autoridade para autorizar os testes nos ativos listados |
| Assinaturas | Autorizante, líder do avaliador e jurídico |

### 8.2 Questionário de escopo

| Pergunta | Resposta |
|---|---|
| Qual o objetivo da avaliação? | |
| Que contas, assinaturas e projetos estão no escopo? | |
| Há ambientes de produção? Dados reais? Classificação? | |
| Que serviços de terceiros ou SaaS estão envolvidos e quem os autoriza? | |
| Há sistemas frágeis ou períodos críticos? | |
| Que credenciais e níveis de acesso serão fornecidos? | |
| O SOC será informado? Como será o *deconfliction*? | |
| Quais são os critérios de parada e os contatos de emergência? | |
| Que obrigações regulatórias ou contratuais se aplicam? | |
| Qual o formato do relatório e a data do reteste? | |

### 8.3 Registro de atividades de teste (diário)

| Data e hora (UTC) | Avaliador | Origem | Alvo | Ação | Resultado | Alteração feita (se houver) | Reversão |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## 9. Limpeza e encerramento

| Item | Ação |
|---|---|
| Identidades de teste | Desativar e remover usuários, chaves, tokens e papéis criados |
| Recursos criados | Remover por etiqueta e conferir custos residuais |
| Alterações de configuração | Reverter e verificar |
| Credenciais fornecidas | Revogar ou rotacionar |
| Evidências | Armazenar criptografadas, com acesso restrito e retenção definida; destruir cópias do avaliador conforme o contrato |
| Dados sensíveis | Confirmar a destruição de cópias não necessárias |
| Confirmação | Declaração formal de limpeza pelo avaliador e verificação pela organização |

## 10. Exemplo prático: escopo de um teste de intrusão em uma plataforma de pagamentos

| Elemento | Definição |
|---|---|
| Objetivo | Verificar se um atacante com credencial de baixo privilégio de uma conta de produção consegue acessar dados de cartões ou alterar o pipeline |
| Escopo | Duas contas de produção e uma de homologação; API pública, serviço de extratos, funções de geração de PDF, pipeline e identidades; região principal |
| Tipo | Caixa-cinza, com credencial de usuário de suporte e documentação da arquitetura |
| Exclusões | Infraestrutura do provedor, processador de pagamentos de terceiros (autorização própria necessária) e sistemas legados fora do escopo |
| Regras | Sem negação de serviço; prova mínima de acesso a dados (marcadores de teste); alterações de configuração somente na homologação |
| SOC | Informado; deconfliction por IPs de origem e identidades de teste |
| Parada | Descoberta de sinais de comprometimento real, instabilidade na produção ou exposição de dados reais |
| Autorização | Carta assinada pelo diretor de tecnologia e pelo CISO; confirmação das políticas do provedor; contrato com cláusulas de confidencialidade e de LGPD |
| Encerramento | Limpeza verificada; relatório em 10 dias; reteste de achados altos e críticos em 45 dias |

## 11. Casos de uso corporativos

- Modelos padronizados de carta de autorização, regras de engajamento e questionário de escopo.
- Calendário de avaliações coordenado com mudanças e períodos críticos.
- Processo de autorização com o jurídico e com os donos dos sistemas.

## 12. Normas e frameworks relevantes

- NIST SP 800-115 (planejamento e regras de engajamento); PTES (pré-engajamento); OWASP Web Security Testing Guide (introdução e escopo)
- ISO/IEC 27002:2022 (5.35 e 5.36, análises independentes e conformidade; 8.34, proteção dos sistemas de informação durante testes de auditoria); ISO/IEC 27007:2020
- Lei 13.709/2018 (LGPD); Código Penal, art. 154-A; políticas de testes dos provedores; Resolução CMN 4.893/2021

## 13. Checklist operacional: planejamento

- [ ] Objetivo e pergunta da avaliação definidos
- [ ] Escopo detalhado (contas, regiões, serviços, aplicações, identidades, dados e exclusões)
- [ ] Regras de engajamento (permitido, proibido, prova mínima, critérios de parada e contatos)
- [ ] Carta de autorização assinada pela alçada; contrato e confidencialidade vigentes
- [ ] Políticas do provedor e dos fornecedores verificadas na versão vigente; autorizações de terceiros obtidas
- [ ] Tratamento de dados pessoais formalizado (papéis, sigilo e proteção)
- [ ] Modelo de comunicação com o SOC e deconfliction definidos
- [ ] Registro de atividades de teste e identificação de contas e recursos por etiquetas
- [ ] Limpeza, revogação de acessos e proteção das evidências planejadas
- [ ] Reunião de abertura realizada

## 14. Referências

- Scarfone, K. et al. NIST SP 800-115, cap. 2 e 5. 2008.
- PTES. Pre-engagement Interactions (pentest-standard.org).
- AWS Customer Support Policy for Penetration Testing; Microsoft Cloud Penetration Testing Rules of Engagement; Google Cloud Terms of Service (documentação vigente).
- Lei 12.737/2012; Lei 14.155/2021; Lei 13.709/2018.
- Pastas 11, 13 e 22 deste repositório.
