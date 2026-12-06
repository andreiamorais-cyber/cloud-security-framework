# Fundamentos de Métricas e Indicadores de Segurança em Nuvem

> **Objetivo pedagógico:** distinguir **métricas**, **indicadores de desempenho (KPIs)**, **indicadores de risco (KRIs)** e **indicadores de controle**; derivar métricas de objetivos pelo método **GQM** (*Goal, Question, Metric*); definir cada métrica por uma **ficha** padronizada; avaliar a **qualidade dos dados**; e evitar as armadilhas mais comuns (métricas de vaidade, lei de Goodhart e percentuais sem inventário).

> **Nota:** as normas citadas têm revisões em andamento (por exemplo, o NIST SP 800-55 está em revisão). **Confirme as versões vigentes.**

## 1. Termos e tipos

| Termo | Definição | Exemplo |
|---|---|---|
| **Medida** | Valor bruto, obtido por contagem ou observação | 412 buckets; 17 com acesso público |
| **Métrica** | Medida com definição, unidade e método de cálculo | Percentual de buckets com acesso público |
| **KPI** (indicador de desempenho) | Métrica ligada a um **objetivo** do programa, com meta | Tempo médio para corrigir achados críticos: meta de 7 dias |
| **KRI** (indicador de risco) | Métrica que sinaliza **mudança na exposição ao risco**, com limiares ligados ao apetite de risco | Dias desde o último teste de restauração de backup |
| **Indicador de controle** | Mede **existência, cobertura e eficácia** de um controle | Percentual de contas com MFA resistente a phishing |
| **Indicador antecedente** (*leading*) | Prevê desempenho futuro | Cobertura de varredura de IaC no pipeline |
| **Indicador consequente** (*lagging*) | Mede resultados já ocorridos | Número de incidentes por configuração incorreta |

### Três perguntas que toda métrica deve responder

1. **Cobertura:** que parte do universo (contas, recursos e identidades) está sendo medida?
2. **Conformidade:** que parte do medido atende ao padrão?
3. **Eficácia:** o controle reduz o risco na prática (por exemplo, incidentes e tempo de exposição)?

## 2. Níveis de métricas

```mermaid
flowchart TD
    A["Estratégico: conselho e comitê de riscos (poucos KRIs e tendências)"] --> B["Tático: CISO e gestores (KPIs por domínio e metas)"]
    B --> C["Operacional: equipes de engenharia e SOC (métricas de fila, de tempo e de cobertura)"]
    D["Dados e definições comuns, mesma fonte da verdade"] -.-> A
    D -.-> B
    D -.-> C
```

| Nível | Público | Característica |
|---|---|---|
| Estratégico | Conselho, comitê de riscos e diretoria | 5 a 10 indicadores, tendência, relação com o apetite de risco e decisões necessárias |
| Tático | CISO, gestores e líderes de produto | KPIs por domínio, metas, desvios e planos de ação |
| Operacional | Engenharia de nuvem, SOC e equipes donas | Métricas detalhadas e filas de trabalho, por dono e por recurso |

## 3. Do objetivo à métrica: método GQM

| Etapa | Pergunta | Exemplo |
|---|---|---|
| **Objetivo** (*Goal*) | O que queremos alcançar? | Reduzir a exposição de dados por configuração incorreta |
| **Questões** (*Questions*) | O que precisamos saber? | Quantos recursos de dados estão expostos? Por quanto tempo? Quem é o dono? |
| **Métricas** (*Metrics*) | Como responder com números? | Recursos de dados expostos (contagem); tempo médio de exposição; percentual de achados com dono |

O GQM impede a coleta de números sem propósito: **sem uma questão e uma decisão associadas, a métrica não deve existir**.

## 4. Ficha de definição de métrica

| Campo | Conteúdo |
|---|---|
| Identificador e nome | Por exemplo, `IDN-003` e "Administradores com MFA resistente a phishing" |
| Objetivo e decisão apoiada | Que risco se reduz e que decisão a métrica orienta |
| Tipo | KPI, KRI ou indicador de controle; antecedente ou consequente |
| Fórmula | Numerador e denominador **explícitos** (universo definido) |
| Fonte e método de coleta | Sistema, API ou consulta; automático ou manual |
| Frequência | Diária, semanal, mensal ou trimestral |
| Dono | Quem responde pelo resultado e quem produz o dado |
| Meta e limiares | Verde, amarelo e vermelho, ligados ao apetite de risco |
| Qualidade dos dados | Atualidade máxima, cobertura mínima e tratamento de lacunas |
| Público | Quem recebe a métrica e em que forma |
| Revisão | Data e responsável pela revisão da métrica |

## 5. Qualidade dos dados

| Dimensão | Pergunta | Controle |
|---|---|---|
| **Completude** | O inventário cobre todas as contas, assinaturas e projetos? | Reconciliação com a estrutura da organização (pasta 24 a 26: contas e projetos) |
| **Atualidade** | Quando o dado foi coletado? | Carimbo de data e hora e alerta de dado obsoleto |
| **Precisão** | A fórmula está correta e o universo está bem definido? | Revisão por pares e testes com dados sintéticos |
| **Consistência** | A mesma métrica tem o mesmo valor em fontes diferentes? | Fonte da verdade única e definições versionadas |
| **Rastreabilidade** | É possível reproduzir o número? | Consultas e versões armazenadas; evidências retidas |
| **Confidencialidade** | O dado da métrica é sensível? | Acesso restrito, agregação e minimização (LGPD) |

## 6. Armadilhas comuns

| Armadilha | Consequência | Prevenção |
|---|---|---|
| **Métricas de vaidade** (por exemplo, "bloqueamos 2 milhões de ataques") | Não orientam decisões | Exigir uma decisão associada a cada métrica |
| **Lei de Goodhart**: a medida vira meta e deixa de ser boa medida | Manipulação (por exemplo, fechar achados sem corrigir) | Conjunto equilibrado, auditorias por amostragem e métricas de eficácia |
| Percentuais sem inventário completo | "98% conformes" sobre 60% do ambiente | Medir e reportar a **cobertura** junto |
| Médias que escondem a cauda | Itens antigos ignorados | Usar **mediana, percentis (P90) e envelhecimento** |
| Contagens absolutas sem normalização | Crescimento do ambiente distorce a tendência | Normalizar por ativos, contas ou recursos |
| Excesso de métricas | Ruído e fadiga | Poucos indicadores por público |
| Comparar números sem contexto | Conclusões erradas | Mostrar tendência, meta e limiar |
| Definições que mudam sem aviso | Quebra de séries históricas | Versionamento e registro de mudanças |

## 7. Referências normativas e frameworks

| Referência | Contribuição |
|---|---|
| **ISO/IEC 27004:2016** | Processo de monitoramento, medição, análise e avaliação; atributos de medidas |
| **ISO/IEC 27001:2022** (cláusula 9.1) | Exige determinar o que, como e quando medir, e avaliar o desempenho do SGSI |
| **NIST SP 800-55** | Guia de medição de desempenho de segurança: medidas de implementação, de eficácia e de impacto (confirme a revisão vigente) |
| **NIST CSF 2.0** | Funções e categorias (inclui Govern) como estrutura para organizar métricas; perfis e níveis |
| **CIS Controls v8** | Salvaguardas com métricas associadas e grupos de implementação |
| **Open FAIR** | Quantificação de risco em valores financeiros (frequência e magnitude de perdas) |
| **COBIT 2019** e ISO 31000:2018 | Governança, desempenho e gestão de riscos |

## 8. Exemplo prático: de um objetivo a um conjunto de métricas

| Objetivo | Questões | Métricas selecionadas |
|---|---|---|
| Reduzir a exposição pública de dados em nuvem | Quantos recursos de dados estão expostos? Quanto tempo ficam expostos? Quem corrige? | Recursos de dados expostos (contagem e %), tempo médio e P90 de exposição, achados com dono (%), cobertura de varredura (%) |
| Eliminar credenciais de longa duração | Quantas existem? Onde? Há alternativa? | Chaves e segredos de longa duração (contagem), % migrados para federação, idade máxima |
| Detectar rapidamente abuso de conta | Quanto tempo leva a detecção? Todos os eventos críticos geram alerta? | MTTD de eventos críticos, cobertura do catálogo de detecções (%) |

## 9. Casos de uso corporativos

- Catálogo único de métricas, com fichas versionadas e donos definidos.
- Revisão semestral do conjunto de indicadores, removendo métricas sem decisão associada.
- Alinhamento do conjunto de métricas ao apetite de risco e ao NIST CSF 2.0.

## 10. Normas e frameworks relevantes

- ISO/IEC 27001:2022 e 27004:2016; NIST SP 800-55; NIST CSF 2.0; CIS Controls v8
- ISO 31000:2018; COBIT 2019; Open FAIR
- LGPD (minimização no tratamento de dados das métricas); pastas 03, 04 e 12 deste repositório

## 11. Checklist operacional: fundamentos

- [ ] Objetivos do programa de segurança em nuvem definidos e ligados ao apetite de risco
- [ ] Métricas derivadas por GQM, cada uma com decisão associada
- [ ] Ficha de definição preenchida para todas as métricas, com dono, fonte, fórmula, meta e limiares
- [ ] Cobertura reportada junto de cada percentual
- [ ] Qualidade dos dados avaliada (completude, atualidade, rastreabilidade)
- [ ] Definições versionadas e mudanças registradas
- [ ] Revisão semestral do conjunto de indicadores

## 12. Referências

- ISO/IEC. ISO/IEC 27004:2016, Information security management: Monitoring, measurement, analysis and evaluation.
- NIST. SP 800-55, Performance Measurement Guide for Information Security (revisão vigente).
- NIST. Cybersecurity Framework 2.0.
- Pastas 03, 04, 12 e 13 deste repositório.
