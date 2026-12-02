# Relatórios, Cadeia de Custódia, Aspectos Legais, Modelos e Checklist

> **Objetivo pedagógico:** documentar e defender a investigação: manter a **cadeia de custódia** (inclusive à luz do Código de Processo Penal, arts. 158-A a 158-F), estruturar o **relatório forense** (fatos, método, achados, limitações e conclusões), tratar os **aspectos legais** (Marco Civil da Internet, LGPD, privacidade, jurisdição e cooperação com provedores), preparar-se para o papel de **perito ou assistente técnico**, controlar o **descarte** de evidências, medir o programa com indicadores, e usar **modelos** e um **checklist** completo.

> **Aviso:** este material é educacional e **não constitui assessoria jurídica**. Normas e requisitos mudam: **confirme o texto vigente** e consulte o jurídico em cada caso.

## 1. Cadeia de custódia

A cadeia de custódia documenta a **história cronológica da evidência**: de onde veio, quem a manuseou, onde esteve e como foi tratada, **do reconhecimento ao descarte**. Sem ela, a evidência pode perder credibilidade.

### 1.1 Etapas (referência do Código de Processo Penal, art. 158-B)

O Código de Processo Penal brasileiro (arts. 158-A a 158-F, incluídos pela Lei 13.964/2019) trata a cadeia de custódia de **vestígios** e descreve etapas que servem de **referência de boas práticas** também para evidências digitais:

| Etapa | Em evidências digitais em nuvem |
|---|---|
| Reconhecimento | Identificar o que é potencialmente relevante (instância, volume, registro e conta) |
| Isolamento | Proteger a evidência contra alteração (isolamento de rede, restrição de acesso) |
| Fixação | Descrever e registrar o estado e a posição original (metadados, capturas e documentação) |
| Coleta | Obter a evidência (instantâneo, captura de memória e exportação de registros) |
| Acondicionamento | Armazenar com proteção e identificação (armazenamento imutável, etiquetas e criptografia) |
| Transporte | Transferir com integridade (cópia entre contas, com resumo verificado) |
| Recebimento | Registrar a recepção, o estado e o resumo |
| Processamento | Examinar e analisar (sobre cópias, com registro) |
| Armazenamento | Guardar durante o processo, com controle de acesso e retenção |
| Descarte | Eliminar ou devolver, com autorização e registro |

### 1.2 Registro de custódia (modelo)

| Campo | Preenchimento |
|---|---|
| ID da evidência e do caso | |
| Descrição (tipo, origem, conta, região e recurso) | |
| Método e ferramenta de coleta (com versão) | |
| Data e hora (UTC) e responsável pela coleta | |
| Resumo criptográfico (algoritmo e valor) | |
| Local e identificação do armazenamento | |
| Transferências (de, para, data, responsável e resumo verificado) | |
| Acessos (quem, quando e finalidade) | |
| Estado no recebimento e observações | |
| Descarte (autorização, data, método e responsável) | |

```mermaid
flowchart LR
    A["Reconhecimento e isolamento"] --> B["Fixação e coleta (com resumo)"]
    B --> C["Acondicionamento: armazenamento imutável e criptografado"]
    C --> D["Transferência com verificação de integridade"]
    D --> E["Processamento sobre cópias, com registro de cada acesso"]
    E --> F["Armazenamento durante o processo e retenção legal"]
    F --> G["Descarte autorizado e registrado"]
    H["Registro de custódia em cada etapa"] -.-> A
    H -.-> D
    H -.-> G
```

## 2. Relatório forense

### 2.1 Estrutura

| Seção | Conteúdo |
|---|---|
| Identificação | Caso, autor, data, solicitante e versão |
| Resumo executivo | Objetivo, principais achados e conclusões, em linguagem não técnica |
| Escopo e perguntas da investigação | O que se buscou responder; período e sistemas |
| Evidências examinadas | Lista com origem, método de coleta, resumos e custódia |
| Metodologia e ferramentas | Procedimentos, ferramentas e versões; justificativas |
| Linha do tempo | Eventos em ordem cronológica, em UTC, com a fonte de cada um |
| Achados e análise | Fatos observados, interpretações e correlação entre fontes; distinção clara entre **fato**, **inferência** e **hipótese** |
| Impacto | Sistemas, dados e titulares afetados |
| Limitações | O que não pôde ser verificado (registros ausentes, criptografia, dependência de terceiros) |
| Conclusões | Respostas às perguntas, com grau de confiança |
| Recomendações | Correções, melhorias e acompanhamento |
| Anexos | Registro de custódia, consultas e comandos, capturas e glossário |

### 2.2 Boas práticas

| Prática | Descrição |
|---|---|
| Objetividade e neutralidade | Descrever o que as evidências mostram, sem preconceitos nem especulação |
| Distinguir fato de interpretação | Facilita a avaliação por terceiros |
| Rastreabilidade | Cada afirmação ligada a uma evidência |
| Linguagem acessível | Resumo executivo claro; detalhes técnicos nos anexos |
| Declarar limitações e incertezas | Aumenta a credibilidade |
| Reprodutibilidade | Comandos, versões e parâmetros documentados |
| Revisão | Revisão por pares e pelo jurídico antes da distribuição |
| Confidencialidade | Distribuição restrita; atenção a dados pessoais e a segredos no relatório |
| Versões controladas | Histórico de alterações do relatório |

## 3. Aspectos legais

| Tema | Pontos de atenção |
|---|---|
| Autorização e base legal | A coleta e o tratamento de dados na investigação devem ter amparo (contrato, política interna e legislação); consulte o jurídico |
| Privacidade de colaboradores | Políticas de uso aceitável e de monitoramento informadas previamente; proporcionalidade e finalidade; participação do encarregado (DPO) e do jurídico em investigações internas |
| LGPD | Dados pessoais nas evidências exigem finalidade, minimização, segurança e retenção adequadas (pasta 09); as evidências podem conter dados de terceiros |
| Marco Civil da Internet (Lei 12.965/2014) | Estabelece deveres de guarda de registros: provedores de conexão guardam registros de conexão por 1 ano (art. 13) e provedores de aplicações guardam registros de acesso a aplicações por 6 meses (art. 15), com requisitos de requisição judicial para o acesso; verifique a aplicabilidade ao seu caso |
| Jurisdição e localização dos dados | Evidências em outras regiões e países podem ter restrições de acesso e de transferência; planeje com o jurídico (pasta 11) |
| Cooperação com provedores | Pedidos de dados a provedores seguem seus canais e termos; ordens judiciais e cooperação internacional podem ser necessárias |
| Autoridades | Quando houver crime, avaliar com o jurídico o acionamento de autoridades policiais e a preservação para o processo penal |
| Privilégio e confidencialidade | Em alguns ordenamentos, investigações sob a direção de advogados podem ter proteção especial; defina a estrutura com o jurídico (pasta 22, arquivo 5) |
| Retenção legal | Preservar evidências relevantes enquanto houver litígio ou obrigação; suspender exclusões |
| Seguros | Cumprir as exigências da apólice sobre investigação e fornecedores |
| Admissibilidade | Em geral depende de legalidade da obtenção, integridade, autenticidade e cadeia de custódia; as regras variam por jurisdição |

## 4. Perito, assistente técnico e testemunho

| Papel | Observações |
|---|---|
| Analista forense interno | Apoia a resposta e a organização; relatório técnico e executivo |
| Perito ou assistente técnico em processos | Atua conforme as regras processuais aplicáveis (por exemplo, perícia oficial, perito nomeado ou assistente técnico das partes); exige independência, método e relatório fundamentado |
| Profissional externo contratado | Independência e confidencialidade, definidas em contrato e coordenadas com o jurídico |
| Testemunho | Preparar-se para explicar métodos, ferramentas, limitações e conclusões em linguagem clara; manter documentação completa |

## 5. Retenção e descarte de evidências

| Prática | Descrição |
|---|---|
| Prazos de retenção | Definidos com o jurídico, conforme litígios, prazos prescricionais, obrigações regulatórias e políticas |
| Revisão periódica | Revisar as retenções ativas e liberar o que não é mais necessário |
| Descarte autorizado | Aprovação formal, método seguro (incluindo a destruição de chaves e a eliminação dos artefatos) e registro |
| Evidências com dados pessoais | Minimização e eliminação ao fim da finalidade |
| Cópias e derivados | Controlar cópias de trabalho, extrações e relatórios |
| Registro do descarte | Data, responsável, método e autorização |

## 6. Análise do registro de evidências com DuckDB

`registro_evidencias.csv` (fictício):

```
id_evidencia,caso,descricao,hash_sha256,coletado_em,coletado_por,armazenado_em,lacrado_em,ultimo_acesso,ultimo_acesso_por,descartada_em
EV-117-001,INC-2026-117,Instantaneo vol-0abc,9f2c...a1,2026-11-25 02:40:12,analista.a,s3://evidencias/117/snap-0abc,2026-11-25 03:10:00,2026-11-26 09:00:00,analista.b,
EV-117-002,INC-2026-117,Memoria i-0123 (AVML),,2026-11-25 02:55:30,analista.a,s3://evidencias/117/mem-i-0123.lime,2026-11-25 03:10:00,2026-11-25 04:00:00,analista.a,
EV-117-003,INC-2026-117,Registros CloudTrail 45 dias,71ab...c9,2026-11-25 04:20:00,analista.a,s3://evidencias/117/cloudtrail/,2026-11-25 05:00:00,2026-11-27 08:00:00,desconhecido,
EV-118-001,INC-2026-118,Exportacao de auditoria M365,4d0e...7b,2026-11-26 10:00:00,analista.c,s3://evidencias/118/m365.csv,2026-11-26 10:30:00,2026-11-26 10:35:00,analista.c,
```

```sql
-- Evidências com problemas de integridade ou de custódia: sem resumo, com acesso após o lacre por pessoa não identificada ou com descarte sem registro
SELECT id_evidencia, caso, descricao, coletado_por, ultimo_acesso, ultimo_acesso_por,
       concat_ws('; ',
         CASE WHEN hash_sha256 IS NULL OR hash_sha256 = '' THEN 'sem resumo criptografico' END,
         CASE WHEN ultimo_acesso_por IN ('desconhecido', '') OR ultimo_acesso_por IS NULL THEN 'ultimo acesso sem identificacao' END,
         CASE WHEN lacrado_em IS NULL OR lacrado_em = '' THEN 'sem registro de lacre' END
       ) AS problemas
FROM read_csv_auto('registro_evidencias.csv')
WHERE hash_sha256 IS NULL OR hash_sha256 = ''
   OR ultimo_acesso_por IN ('desconhecido', '') OR ultimo_acesso_por IS NULL
   OR lacrado_em IS NULL OR lacrado_em = ''
ORDER BY caso, id_evidencia;
```

O resultado do exemplo destaca a evidência de memória **sem resumo** (coletada, mas sem verificação de integridade) e a de registros com **último acesso sem identificação**. Esses problemas enfraquecem a cadeia de custódia e devem ser **corrigidos e documentados** (por exemplo, calculando o resumo imediatamente e investigando o acesso), declarando a limitação no relatório.

## 7. Indicadores do programa forense

| Indicador | Definição | Meta típica |
|---|---|---|
| Tempo até a primeira preservação | Do reconhecimento ao primeiro artefato preservado e com resumo | Em minutos a poucas horas |
| Evidências com resumo e custódia completos | Evidências conformes ÷ total | 100% |
| Cobertura de fontes de registros com retenção suficiente | Fontes críticas com retenção estendida ÷ fontes críticas | 100% |
| Prontidão: exercícios técnicos de coleta | Exercícios por ano | Pelo menos 2 |
| Casos com relatório revisado por pares | Revisados ÷ casos | 100% em casos relevantes |
| Lacunas de evidências por falta de retenção | Casos com limitações por retenção insuficiente | Em redução |
| Evidências descartadas conforme o procedimento | Descartes autorizados e registrados ÷ descartes | 100% |
| Tempo até o relatório | Do encerramento da coleta ao relatório final | Conforme o objetivo por severidade |

## 8. Modelos

### 8.1 Solicitação de preservação e de informações a provedor (estrutura)

| Seção | Conteúdo |
|---|---|
| Identificação da organização e do contato | Nome, cargo e canais |
| Caso e identificadores | Contas, projetos, recursos, identidades e período |
| Dados solicitados | Descrição precisa (registros, instantâneos e configurações) |
| Base legal e finalidade | Contrato, obrigação legal ou ordem judicial, conforme o caso |
| Prazo e urgência | Justificativa |
| Formato e integridade | Formatos desejados, resumos e forma segura de entrega |
| Confidencialidade | Tratamento e restrição de acesso |

### 8.2 Plano de análise forense (estrutura)

| Seção | Conteúdo |
|---|---|
| Objetivo e perguntas | O que se quer responder |
| Escopo, período e sistemas | Delimitação |
| Evidências disponíveis e lacunas | Fontes e limitações |
| Ferramentas e métodos | Com versões |
| Responsáveis e prazos | Equipe e cronograma |
| Aspectos legais e de privacidade | Autorizações, restrições e minimização |
| Critérios de conclusão | O que será considerado respondido |

### 8.3 Esboço de relatório forense

Use a estrutura do item 2.1 como modelo, com os anexos de custódia (item 1.2) e a lista de consultas e comandos.

## 9. Checklist de forense digital em nuvem

**Caso:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 9.1 Prontidão e coleta

- [ ] Registros centralizados, imutáveis e com retenção suficiente; conta forense isolada com armazenamento imutável
- [ ] Preservação conforme a ordem de volatilidade; cópias com resumo criptográfico e registro de custódia
- [ ] Coleta de plano de controle, identidade, rede, dados, SaaS, contêineres, Kubernetes e funções, conforme o caso

### 9.2 Análise e relatório

- [ ] Integridade verificada e acessos registrados; análise sobre cópias, em ambiente isolado e com montagem somente leitura
- [ ] Linha do tempo integrada em UTC e correlação entre fontes; hipóteses e achados negativos documentados
- [ ] Relatório com resumo executivo, método, achados, limitações e conclusões; revisão por pares e pelo jurídico

### 9.3 Aspectos legais e governança

- [ ] Autorização, privacidade e base legal verificadas com o jurídico e o DPO; retenção legal aplicada
- [ ] Pedidos a provedores formalizados; origem de dados de terceiros documentada
- [ ] Retenção e descarte de evidências conforme o procedimento; registro de evidências revisado
- [ ] Indicadores acompanhados; programa revisado anualmente

## 10. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem evidências críticas sem resumo ou sem custódia, com plano e prazos |
| Não conforme | Evidências críticas sem integridade ou sem custódia, análise sobre originais, ausência de retenção legal, falta de autorização ou de avaliação de privacidade, ou registros críticos sem retenção; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 11. Exemplo prático: relatório de um incidente de credenciais

| Elemento | Descrição |
|---|---|
| Caso | Chave de acesso exposta, com leitura de dados pessoais e criação de instâncias de mineração |
| Evidências | 14 artefatos (registros de plano de controle de 45 dias, histórico de configuração, 3 instantâneos, 1 captura de memória, registros de identidade e de aplicação), todos com resumo e custódia |
| Linha do tempo integrada | Do vazamento da chave em um repositório público ao encerramento das instâncias, em UTC |
| Achados | Vetor (chave exposta), ações do atacante, dados lidos (12 objetos com dados pessoais de 8.400 titulares), persistência (uma chave criada e removida), sem outras contas afetadas |
| Limitações | Registros de aplicação com retenção de 7 dias (cobertura parcial); dado de terceiro (confirmação do provedor) documentado como tal |
| Uso do relatório | Avaliação de notificação com o jurídico e o DPO (pasta 22, arquivo 5); informações à seguradora; melhorias de controles |
| Resultado | O relatório foi aceito pelas áreas jurídica e de privacidade e usado perante a seguradora; recomendações implementadas em 60 dias | |

## 12. Casos de uso corporativos

- Modelos padronizados de custódia, de plano de análise, de pedido a provedores e de relatório.
- Auditoria periódica do registro de evidências e da retenção.
- Treinamento em redação de relatórios e em preparação para testemunho.

## 13. Normas e frameworks relevantes

- ISO/IEC 27037, 27041, 27042 e 27043; NIST SP 800-86; NIST SP 800-53 Rev. 5 (IR-4, AU-9, AU-10 e AU-11)
- Código de Processo Penal, arts. 158-A a 158-F (cadeia de custódia); Lei 12.965/2014 (Marco Civil da Internet); Lei 13.709/2018 (LGPD)
- ISO/IEC 27002:2022 (5.28, 5.31 e 5.34); RFC 3227

## 14. Referências

- Brasil. Decreto-Lei 3.689/1941 (Código de Processo Penal), com as alterações da Lei 13.964/2019.
- Brasil. Lei 12.965/2014 (Marco Civil da Internet) e Lei 13.709/2018 (LGPD).
- ISO/IEC 27037:2012 e ISO/IEC 27042:2015.
- Pastas 09, 11, 22 e 24 a 26 deste repositório.
