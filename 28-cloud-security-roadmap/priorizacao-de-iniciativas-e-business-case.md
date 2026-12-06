# Priorização de Iniciativas e Business Case

> **Objetivo pedagógico:** transformar as lacunas em **iniciativas**, priorizá-las por **redução de risco, obrigação regulatória, esforço, custo e dependências**, identificar **ganhos rápidos**, e construir o **business case** (custos, benefícios, retorno e comparação de alternativas) que sustenta a decisão de investimento.

> **Nota:** os modelos de pontuação e de retorno são **ilustrativos**: calibre os pesos com o comitê de riscos e use faixas, e não valores únicos, para benefícios incertos.

## 1. Da lacuna à iniciativa

| Elemento | Descrição |
|---|---|
| Resultado esperado | O que muda para o risco e para o negócio (por exemplo, "zero chaves privilegiadas de longa duração em produção") |
| Escopo | Provedores, contas, equipes e sistemas atingidos |
| Entregas | Políticas, automações, migrações, treinamentos e métricas |
| Dono e patrocinador | Responsável pela entrega e executivo que remove obstáculos |
| Esforço e custo | Pessoas-mês, licenças, serviços e custos operacionais |
| Dependências | Iniciativas ou condições necessárias antes |
| Métricas de sucesso | Indicadores da pasta 27 que comprovam o resultado |

Evite iniciativas "guarda-chuva" vagas; prefira iniciativas com **resultado verificável** e prazo de até 6 meses, divididas em marcos.

## 2. Critérios de priorização

| Critério | Pergunta | Escala ilustrativa |
|---|---|---|
| **Redução de risco** | Quanto reduz a probabilidade ou o impacto dos principais riscos? | 1 a 5 |
| **Obrigação regulatória ou contratual** | Há prazo ou requisito mandatório? | 0 ou 1 (com prazo) |
| **Exposição atual** | Há incidente, achado de auditoria ou vulnerabilidade explorada ligada ao tema? | 0 a 3 |
| **Esforço** | Qual o esforço de implementação e de mudança? | 1 (baixo) a 5 (alto) |
| **Dependências** | Quantas iniciativas precisam ser concluídas antes? | Registro |
| **Habilitador** | A iniciativa destrava outras (por exemplo, inventário e identidade)? | Sim ou não |
| **Custo** | Qual o custo total no horizonte? | Valores em reais |

### Modelo de pontuação (exemplo)

```
pontuacao = (2 x reducao_de_risco + 3 x obrigacao + exposicao_atual + 2 x habilitador) / esforco
```

O modelo é uma **ferramenta de conversa**, e não uma decisão automática: iniciativas **habilitadoras** e **obrigações com prazo** podem passar na frente da pontuação, e as decisões finais são do comitê (arquivo 5).

## 3. Ganhos rápidos (*quick wins*)

| Critério | Exemplos |
|---|---|
| Alto retorno de risco, baixo esforço e sem dependências | MFA resistente a phishing para administradores; política que impede acesso público a armazenamento; habilitar registros de auditoria e serviços de detecção em todas as regiões; remover permissões e chaves não usadas; ativar a proteção das contas raiz e dos superadministradores |
| Cuidado | Ganhos rápidos não substituem a fundação: devem ser incluídos **sem** adiar as iniciativas estruturais |

## 4. Análise de priorização em DuckDB (exemplo)

`iniciativas.csv` (fictício):

```
id,nome,reducao_risco,obrigacao,exposicao_atual,habilitador,esforco,custo_mil_reais
INI-01,Eliminar chaves privilegiadas de longa duracao,5,0,3,0,3,180
INI-02,MFA resistente a phishing para administradores,4,0,2,0,1,40
INI-03,Politicas preventivas por organizacao,4,0,2,1,3,220
INI-04,Registros centralizados e imutaveis,4,1,2,1,2,150
INI-05,Backups imutaveis e teste de restauracao,4,1,1,0,3,260
INI-06,Catalogo de deteccoes validado,3,0,1,0,3,120
INI-07,Metricas como codigo,2,0,0,1,2,60
```

```sql
-- Ranking pela pontuação e custo acumulado dentro de um orçamento de referência (R$ 700 mil)
WITH pontuadas AS (
  SELECT id, nome, custo_mil_reais, esforco,
         round((2*reducao_risco + 3*obrigacao + exposicao_atual + 2*habilitador) / esforco, 2) AS pontuacao
  FROM read_csv_auto('iniciativas.csv')
)
SELECT id, nome, pontuacao, custo_mil_reais,
       sum(custo_mil_reais) OVER (ORDER BY pontuacao DESC, custo_mil_reais ROWS UNBOUNDED PRECEDING) AS custo_acumulado,
       CASE WHEN sum(custo_mil_reais) OVER (ORDER BY pontuacao DESC, custo_mil_reais ROWS UNBOUNDED PRECEDING) <= 700
            THEN 'dentro do orcamento' ELSE 'fora do orcamento' END AS situacao
FROM pontuadas
ORDER BY pontuacao DESC, custo_mil_reais;
```

O resultado orienta a conversa: itens "fora do orçamento" são discutidos quanto a **riscos aceitos, adiamento ou financiamento adicional**, e não simplesmente cortados.

## 5. Business case

| Seção | Conteúdo |
|---|---|
| Problema e contexto | Riscos, incidentes, achados e obrigações que motivam o investimento |
| Opções avaliadas | Não agir, solução mínima, solução recomendada e alternativas (construir, comprar ou serviço gerenciado) |
| Custos | Investimento inicial, custos recorrentes (licenças, nuvem e pessoas), custos de mudança e de treinamento |
| Benefícios | Redução de perdas esperadas, custos evitados (incidentes, multas e interrupções), eficiência (horas poupadas), habilitação de negócio (certificações e contratos) |
| Retorno | Comparação de custo e benefício no horizonte, com faixas e premissas |
| Riscos e premissas | Incertezas, dependências e sensibilidade |
| Recomendação | Opção sugerida, marcos e critérios de sucesso |

### Retorno do investimento em segurança (ROSI)

```
ROSI = (reducao_da_perda_anual_esperada - custo_anual_da_solucao) / custo_anual_da_solucao
```

| Elemento | Exemplo ilustrativo |
|---|---|
| Perda anual esperada antes | R$ 4,0 milhões (cenário de vazamento de credenciais, por estimativa estruturada) |
| Perda anual esperada depois | R$ 1,2 milhão |
| Redução | R$ 2,8 milhões |
| Custo anual da solução | R$ 0,9 milhão |
| ROSI | (2,8 − 0,9) / 0,9 ≈ 2,1 |

**Cuidados:** estime a **perda esperada** com metodologia estruturada (por exemplo, Open FAIR), use **faixas** e premissas explícitas, evite precisão ilusória, e complemente com benefícios **não financeiros** (conformidade, reputação e habilitação de negócio). Para controles exigidos por lei ou contrato, o argumento é de **obrigação**, e não de retorno.

## 6. Exemplo prático: portfólio de iniciativas e orçamento

| Item | Situação |
|---|---|
| Iniciativas candidatas | 28, geradas pelas lacunas |
| Orçamento disponível | R$ 3,2 milhões em 24 meses |
| Resultado da priorização | 19 iniciativas financiadas, 6 ganhos rápidos no primeiro trimestre, 5 adiadas com risco aceito formalmente e 4 incorporadas a projetos de produto |
| Decisão do comitê | Priorizar identidade, registros e políticas preventivas; adiar a automação avançada de remediação |
| Riscos aceitos | Documentados, com dono, prazo de revisão e aprovação do comitê de riscos |

## 7. Casos de uso corporativos

- Priorização anual do portfólio de iniciativas de segurança em nuvem.
- Business case para a contratação de uma plataforma de postura ou de um serviço gerenciado de detecção.
- Justificativa de investimento para o conselho, com cenários e riscos aceitos.

## 8. Normas e frameworks relevantes

- ISO 31000:2018 e ISO/IEC 27005:2022 (tratamento de riscos); Open FAIR (quantificação); COBIT 2019 (realização de benefícios)
- NIST SP 800-39 e SP 800-30 (gestão e avaliação de riscos); CIS Controls v8 (priorização por grupos de implementação)
- LGPD e regulação setorial; pastas 04 e 27 deste repositório

## 9. Checklist operacional: priorização e business case

- [ ] Lacunas transformadas em iniciativas com resultado, dono, esforço, custo e dependências
- [ ] Critérios e pesos de priorização aprovados pelo comitê; habilitadores e obrigações tratados à parte
- [ ] Ganhos rápidos identificados e incluídos sem adiar a fundação
- [ ] Orçamento e capacidade considerados; itens fora do orçamento tratados como risco aceito, adiamento ou novo financiamento
- [ ] Business case com opções, custos, benefícios em faixas, premissas e riscos
- [ ] Riscos aceitos documentados, com dono e prazo de revisão
- [ ] Revisão trimestral da priorização

## 10. Referências

- ISO. ISO 31000:2018; ISO/IEC 27005:2022.
- The Open Group. Open FAIR.
- Pastas 04 e 27 deste repositório.
