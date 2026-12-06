# Riscos do Programa, Dependências e Contingências

> **Objetivo pedagógico:** identificar e gerir os **riscos do próprio programa** de segurança em nuvem (escopo, capacidade, adoção, dependência de fornecedores e mudanças externas), controlar **dependências e premissas**, definir **critérios de parada e de revisão** (*stage gates*), preparar **contingências** (inclusive estratégia de saída de fornecedores) e acompanhar a **realização de benefícios**.

## 1. Riscos comuns do programa

| Categoria | Risco | Sinal de alerta | Resposta típica |
|---|---|---|---|
| Escopo | Expansão sem controle (*scope creep*) e iniciativas "guarda-chuva" | Metas que mudam sem decisão | Escopo por iniciativa, com resultado verificável e controle de mudanças |
| Capacidade | Equipes sobrecarregadas e dependência de poucos especialistas | Atrasos recorrentes e rotatividade | Limitar o trabalho em andamento, capacitar e contratar, parcerias |
| Adoção | Resistência das equipes de produto a controles preventivos | Exceções em excesso e contornos | Caminho pavimentado, modo de teste, comunicação e incentivos |
| Visibilidade | Contas e recursos fora do inventário (*shadow IT*) | Faturas e atividade em contas desconhecidas | Reconciliação com faturamento, criação de contas por processo padrão e políticas |
| Ferramentas | Proliferação de ferramentas e sobreposição | Muitos painéis, custos altos e lacunas de integração | Arquitetura de ferramentas, consolidação e critérios de seleção |
| Fornecedores | Dependência de um fornecedor ou serviço gerenciado | Dificuldade de exportar dados e custos crescentes | Cláusulas de saída, padrões abertos e planos de contingência |
| Orçamento | Corte ou congelamento de recursos | Pedidos adiados | Priorização por risco, ganhos rápidos e riscos aceitos formalmente |
| Regulação | Novos requisitos ou mudança de prazos | Consultas públicas e atualizações normativas | Monitoramento regulatório e margem no cronograma |
| Negócio | Fusões, novas cargas ou novos provedores | Planos de crescimento | Roadmap flexível e integração de segurança desde o início |
| Incidentes | Incidente relevante que desvia a equipe | Alertas e resposta em andamento | Plano de contingência do programa e replanejamento |
| Qualidade dos dados | Métricas pouco confiáveis | Divergência de números | Verificações de qualidade e métricas como código (pasta 27) |
| Técnico | Efeitos colaterais de controles preventivos (interrupções) | Falhas após a imposição | Modo de teste, exceções e validação em etapas (pastas 24 a 26) |

## 2. Registro de riscos do programa

| Campo | Conteúdo (exemplo) |
|---|---|
| Identificador | PRG-007 |
| Risco | Interrupção de pipelines por políticas preventivas impostas sem preparo |
| Causa e consequência | Falta de módulos e de comunicação; paralisação de entregas e perda de confiança |
| Probabilidade e impacto | Média e alto |
| Resposta | Modo de teste por 6 semanas, módulos prontos, comunicação e processo de exceção |
| Dono | Plataforma |
| Gatilho | Mais de 20 violações novas por semana em modo de teste |
| Contingência | Retorno ao modo de teste e prorrogação do prazo |
| Estado e revisão | Em acompanhamento; revisão mensal |

## 3. Dependências e premissas

| Tipo | Exemplo | Tratamento |
|---|---|---|
| Dependência entre iniciativas | Políticas preventivas dependem de inventário e de registros | Registrar no catálogo; verificar no cronograma |
| Dependência de decisões | Escolha de ferramenta de postura; aprovação de orçamento | Prazo para decisão; escalonar ao comitê |
| Dependência de terceiros | Entrega de um fornecedor, auditoria externa ou mudança regulatória | Folga no cronograma e acompanhamento |
| Premissas | "As equipes de produto terão capacidade para migrar credenciais em 4 meses" | Registrar, validar e monitorar; replanejar se falsas |

### Verificação de dependências em DuckDB (exemplo)

`cronograma.csv` (fictício):

```
id,inicio,fim
INI-02,2027-01-04,2027-03-05
INI-03,2027-03-08,2027-05-07
INI-05,2027-04-15,2027-07-15
```

`dependencias.csv` (fictício):

```
id,depende_de
INI-03,INI-02
INI-05,INI-02
INI-05,INI-03
```

```sql
-- Iniciativas que começam antes do término de uma dependência (conflito de cronograma)
SELECT c.id AS iniciativa, d.depende_de, c.inicio AS inicio_da_iniciativa, p.fim AS fim_da_dependencia
FROM read_csv_auto('dependencias.csv') AS d
JOIN read_csv_auto('cronograma.csv') AS c ON c.id = d.id
JOIN read_csv_auto('cronograma.csv') AS p ON p.id = d.depende_de
WHERE CAST(c.inicio AS DATE) < CAST(p.fim AS DATE)
ORDER BY c.id;
```

No exemplo, INI-05 começa antes do término de INI-03: o resultado indica um **conflito** a resolver (adiar o início ou dividir o escopo).

## 4. Critérios de parada e revisão (*stage gates*)

| Ponto de decisão | Critérios (exemplos) | Decisões possíveis |
|---|---|---|
| Fim da onda | Critérios de saída atingidos (arquivo 4); riscos do programa sob controle | Avançar, avançar com ressalvas ou repetir parte da onda |
| Antes de impor controle preventivo | Violações em modo de teste abaixo do limite; módulos e comunicação prontos | Impor, adiar ou impor parcialmente |
| Revisão trimestral | Marcos, orçamento, riscos e benefícios | Replanejar, redirecionar ou interromper iniciativas |
| Mudança relevante de contexto | Incidente grave, mudança regulatória ou de estratégia | Replanejamento extraordinário |

**Critérios de interrupção** de uma iniciativa (por exemplo, benefício abaixo do esperado, custo acima do limite aprovado ou alternativa melhor) devem ser definidos **antes** do início, para evitar a escalada irracional do compromisso.

## 5. Contingências e estratégia de saída

| Cenário | Contingência |
|---|---|
| Falha ou indisponibilidade de uma ferramenta de segurança | Controles preventivos nativos do provedor mantidos; registros em armazenamento independente; plano de substituição |
| Fornecedor de serviço gerenciado deixa de atender | Cláusulas de transição, acesso e propriedade dos dados e das regras de detecção; documentação dos playbooks |
| Perda de pessoas-chave | Documentação, rodízio, capacitação cruzada e parceiros qualificados |
| Corte de orçamento | Lista priorizada de itens essenciais e de riscos aceitos pré-aprovados |
| Mudança regulatória | Mapeamento regulatório contínuo e reserva de capacidade |
| Incidente que desvia a equipe | Plano de replanejamento e equipe de reserva para iniciativas críticas |
| Concentração em um provedor de nuvem | Plano de recuperação em ambiente isolado e avaliação de portabilidade para cargas críticas (pasta 05) |

## 6. Realização de benefícios

| Elemento | Descrição |
|---|---|
| Benefícios previstos | Definidos no business case, em termos de risco e de indicadores (pasta 27) |
| Dono do benefício | Executivo responsável por obtê-lo, e não apenas a equipe que entrega |
| Medição | Antes e depois, com os mesmos critérios e fontes |
| Revisão pós-implementação | 3 a 6 meses após a entrega: o benefício foi atingido? |
| Lições aprendidas | Registradas e incorporadas ao próximo ciclo |

## 7. Exemplo prático: replanejamento por risco do programa

| Situação | Ação |
|---|---|
| A onda 2 corria o risco de atraso por falta de engenheiros de plataforma | Replanejamento com iniciativas habilitadoras primeiro; contratação de parceiro para a migração de credenciais; adiamento da automação avançada |
| Violações em modo de teste acima do limite (PRG-007) | Imposição adiada em 6 semanas; módulos de IaC e comunicação ampliados |
| Resultado | Onda 2 concluída com 5 semanas de atraso, sem interrupções de produção, e com os riscos aceitos formalmente |

## 8. Casos de uso corporativos

- Registro de riscos do programa revisado mensalmente pelo comitê diretor.
- Pontos de decisão formais no fim de cada onda e antes de controles preventivos.
- Cláusulas de saída e planos de contingência para fornecedores críticos.

## 9. Normas e frameworks relevantes

- ISO 31000:2018 e ISO/IEC 27005:2022; ISO 22301 (continuidade); ISO/IEC 27036 (fornecedores)
- NIST SP 800-39 e SP 800-161; COBIT 2019 (realização de benefícios e gestão de riscos)
- PMBOK e práticas de gestão de programas; pastas 04 e 27 deste repositório

## 10. Checklist operacional: riscos, dependências e contingências

- [ ] Registro de riscos do programa com donos, gatilhos, respostas e contingências
- [ ] Dependências e premissas registradas e verificadas no cronograma
- [ ] Pontos de decisão e critérios de saída e de interrupção definidos antes do início
- [ ] Estratégia de saída e contingências para fornecedores e ferramentas críticas
- [ ] Plano para perda de pessoas-chave e corte de orçamento
- [ ] Benefícios com dono, medição e revisão pós-implementação
- [ ] Revisão mensal dos riscos e trimestral do plano

## 11. Referências

- ISO. ISO 31000:2018; ISO 22301.
- NIST. SP 800-161 (riscos da cadeia de suprimentos).
- Pastas 04, 05 e 27 deste repositório.
