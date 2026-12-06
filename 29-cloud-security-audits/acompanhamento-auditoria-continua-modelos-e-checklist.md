# Acompanhamento, Auditoria Contínua, Modelos e Checklist

> **Objetivo pedagógico:** acompanhar a **correção dos achados** com verificação independente, evoluir para a **auditoria e o monitoramento contínuos** (usando as métricas da pasta 27), medir o desempenho da **função de auditoria**, e usar **modelos** (plano anual, RCM, registro de acompanhamento) e um **checklist** completo.

## 1. Acompanhamento e encerramento

| Etapa | Atividade |
|---|---|
| Registro | Todo achado entra em um registro único, com severidade, dono, prazo e estado |
| Monitoramento | Acompanhamento periódico, com alertas de prazos |
| Verificação | **Reexecutar o teste** que gerou o achado e examinar as evidências de conclusão; não encerrar apenas com a declaração da gestão |
| Encerramento | Fechamento verificado, com registro da evidência |
| Prorrogações | Justificadas, aprovadas pelo comitê e limitadas; severidade pode subir se o risco crescer |
| Reincidência | Marcar achados repetidos e investigar a causa sistêmica |
| Escalonamento | Atrasos relevantes e riscos aceitos vão ao comitê de auditoria |

## 2. Auditoria e monitoramento contínuos

```mermaid
flowchart LR
    A["Fontes de dados: CSPM, inventário, IdP, registros e pipelines"] --> B["Testes automatizados de controles (consultas e regras)"]
    B --> C["Exceções e alertas por controle"]
    C --> D["Investigação: segunda linha e auditoria"]
    D --> E["Relatórios e painéis; evidências arquivadas"]
    E --> F["Ajuste do plano de auditoria baseado em risco"]
```

| Conceito | Descrição |
|---|---|
| **Monitoramento contínuo de controles** | A gestão (primeira e segunda linhas) monitora os controles continuamente, por meio de métricas e alertas (pasta 27) |
| **Auditoria contínua** | A auditoria interna testa controles críticos com frequência por análise de dados, para ajustar o plano e focar nos desvios |
| Benefícios | Cobertura de 100% da população, detecção precoce, redução de amostragem e menos trabalho manual |
| Cuidados | Qualidade dos dados, falsos positivos, independência (a auditoria não opera os controles da gestão) e proteção dos dados |

### Exemplos de testes contínuos para a nuvem

| Controle | Teste automatizado | Frequência |
|---|---|---|
| MFA para administradores | Consulta de administradores sem MFA resistente a phishing | Diária |
| Credenciais de longa duração | Consulta de chaves e segredos sem expiração ou antigos | Diária |
| Exposição pública de dados | Consulta de recursos de dados com acesso público ou externo | Contínua |
| Registros ativos | Verificação de contas e regiões sem registros de auditoria e de serviços de detecção | Diária |
| Exceções de políticas | Lista de exceções vencidas | Semanal |
| Restaurações | Verificação de testes de recuperação vencidos | Mensal |
| Alterações em controles de segurança | Alertas de desabilitação de registros, de políticas e de detecção (pastas 24 a 26) | Contínua |

Os testes contínuos devem ser **versionados, revisados e validados** como as métricas da pasta 27 (métricas como código), e as **exceções** devem gerar um fluxo de tratamento com dono e prazo.

## 3. Medição do desempenho da função de auditoria

| Indicador | Definição | Meta típica |
|---|---|---|
| Cobertura do universo de auditoria | Itens de alto risco auditados no ciclo ÷ itens de alto risco | 100% |
| Cumprimento do plano anual | Trabalhos concluídos no prazo ÷ trabalhos planejados | Acima de 90% |
| Achados abertos vencidos | Contagem e idade, por severidade | Decrescente |
| Taxa de fechamento verificado no prazo | Achados fechados no prazo ÷ achados com prazo no período | Acima de 85% |
| Reincidência | Achados repetidos ÷ achados do período | Decrescente |
| Satisfação das partes interessadas | Pesquisa pós-auditoria | Crescente |
| Uso de análise de dados | Trabalhos com testes sobre população completa ÷ trabalhos | Crescente |
| Qualidade (revisão externa) | Conformidade com as normas, em avaliações de qualidade periódicas | Conforme |

## 4. Programa de garantia e melhoria da qualidade

| Elemento | Descrição |
|---|---|
| Supervisão contínua | Revisão dos trabalhos em andamento |
| Avaliações internas periódicas | Autoavaliação da conformidade com as normas |
| Avaliação externa | Avaliação independente periódica (por exemplo, a cada 5 anos, conforme a norma aplicável: confirmar) |
| Atualização da metodologia | Normas, frameworks e tecnologias de nuvem mudam; revisão anual |
| Capacitação | Trilhas por provedor e por tema (identidade, dados, registros e resposta) |

## 5. Modelos

### 5.1 Plano anual de auditoria de segurança em nuvem

| Campo | Conteúdo |
|---|---|
| Tema e justificativa de risco | Identidade em nuvem: incidentes e credenciais de longa duração |
| Pontuação de risco | 18 de 25 |
| Trimestre e recursos | T2; 2 auditores e 1 especialista, 6 semanas |
| Critérios principais | Política interna, CIS, MCSB, FSBP e LGPD |
| Dependências | Acessos somente leitura e disponibilidade das equipes |
| Observações | Coordenar com a auditoria externa |

### 5.2 Registro de acompanhamento de achado

| Campo | Conteúdo |
|---|---|
| Identificador e severidade | ACH-101, alta |
| Ação, dono e prazo | Federação de identidade de carga; líder de identidade; 2027-03-31 |
| Marcos e estado | 25% concluído; marco 2 no prazo |
| Verificação | Reexecutar o teste IDN-T05 em 2027-04-15 |
| Evidência de encerramento | Consulta com zero chaves privilegiadas e política aplicada |
| Prorrogações e escalonamentos | Nenhuma |

### 5.3 Termo de aceitação de risco (resumo)

| Campo | Conteúdo |
|---|---|
| Risco e achado | Tempo de retenção de registros inferior ao exigido em um sistema legado |
| Justificativa | Sistema será desativado em 6 meses; custo de adequação desproporcional |
| Controles compensatórios | Exportação mensal dos registros para armazenamento imutável |
| Aprovador e data | Diretor responsável e comitê de riscos |
| Prazo de revisão | 6 meses ou na desativação |

## 6. Exemplo prático: do ciclo manual ao monitoramento contínuo

| Item | Antes | Depois |
|---|---|---|
| Testes de controles | Amostras manuais anuais | 12 testes contínuos por consulta sobre população completa |
| Tempo de auditoria de identidade | 8 semanas | 3 semanas (foco em desvios e em controles não automatizáveis) |
| Achados identificados | Em média 18 por ano | Desvios detectados em semanas, não em meses |
| Acompanhamento | Planilhas | Registro central com alertas e verificação por reexecução |
| Resultado | Menos tempo de coleta, mais tempo para análise de causa raiz e recomendações; cobertura de 100% da população nos testes automatizados | |

## 7. Checklist da função de auditoria de segurança em nuvem

**Escopo:** ____________________
**Responsável:** ____________________
**Data:** ____________________

### 7.1 Planejamento e execução

- [ ] Plano anual baseado em risco, aprovado pelo comitê, com cobertura do universo e gatilhos extraordinários
- [ ] RCM, programas de trabalho e critérios atualizados; versões de normas confirmadas
- [ ] Acessos somente leitura aprovados e registrados; coleta rastreável com hash
- [ ] Papéis de trabalho completos, com revisão independente

### 7.2 Relatório e acompanhamento

- [ ] Achados validados, classificados com critérios consistentes e com causa raiz
- [ ] Relatórios com resumo executivo, conclusão e confidencialidade
- [ ] Registro central de achados; verificação por reexecução antes do encerramento
- [ ] Prorrogações e riscos aceitos aprovados e com prazo de revisão

### 7.3 Contínua e qualidade

- [ ] Testes contínuos dos controles críticos, versionados e validados
- [ ] Indicadores da função de auditoria reportados ao comitê
- [ ] Programa de garantia e melhoria da qualidade, com avaliação externa periódica
- [ ] Capacitação por provedor e revisão anual da metodologia

## 8. Resultado da verificação

| Resultado | Condição |
|---|---|
| Conforme | Todos os itens aplicáveis marcados |
| Conforme com ressalvas | Pendências sem impacto na independência, na qualidade e na rastreabilidade das conclusões, com plano e prazos |
| Não conforme | Plano sem base em risco; ausência de independência; evidências insuficientes ou sem rastreabilidade; achados encerrados sem verificação; riscos aceitos sem aprovação; ou acessos de auditoria sem controle; corrigir com prioridade |

**Assinatura do responsável:** ____________________
**Assinatura do revisor:** ____________________

## 9. Casos de uso corporativos

- Relatório trimestral ao comitê de auditoria com envelhecimento, reincidência e cobertura.
- Integração dos testes contínuos às métricas da pasta 27 e aos alertas da segunda linha.
- Revisão anual da metodologia com base em lições aprendidas e mudanças de normas.

## 10. Normas e frameworks relevantes

- IIA (Normas Globais, programa de garantia e melhoria da qualidade); ISO 19011:2018; ISACA ITAF e COBIT 2019
- ISO/IEC 27001:2022 (ações corretivas e melhoria contínua); NIST SP 800-53 Rev. 5 (CA-2 e CA-7)
- Pastas 27 e 28 deste repositório

## 11. Referências

- IIA. Normas Globais de Auditoria Interna.
- ISO. ISO 19011:2018.
- Pastas 27 e 28 deste repositório.
