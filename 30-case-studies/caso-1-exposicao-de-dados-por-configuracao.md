# Caso 1: Exposição de Dados por Configuração

> **Objetivo pedagógico:** analisar um incidente de **exposição de dados pessoais por configuração incorreta** em armazenamento em nuvem, com **ausência de registros de acesso**, e discutir identificação do escopo, notificação, causas raiz e prevenção.

> **Caso fictício.** Organizações, números e eventos foram inventados para treinamento.

## 1. Resumo

A **Varejo Aurora**, rede de varejo com e-commerce, expôs por 11 dias um arquivo de exportação com dados de 380 mil clientes em um bucket com acesso público. Um pesquisador de segurança notificou a empresa. Sem registros de acesso a dados, não foi possível determinar quem leu o arquivo.

## 2. Contexto

| Item | Descrição |
|---|---|
| Nuvens | AWS (e-commerce) e Azure (analytics) |
| Dados | Nome, CPF, e-mail, telefone e histórico de compras |
| Contas | 40 contas AWS e 22 assinaturas Azure; sem política organizacional contra acesso público |
| Equipe | Plataforma de 8 pessoas; segurança de 3; sem SOC 24 horas |

## 3. Linha do tempo

```mermaid
flowchart LR
    A["Dia 0: analista de dados exporta CSV para bucket e libera acesso público para parceiro"] --> B["Dia 3: arquivo indexado por buscadores de buckets"]
    B --> C["Dia 11: pesquisador notifica a empresa"]
    C --> D["Dia 11 (2 horas): acesso público removido"]
    D --> E["Dias 11 a 16: análise, sem registros de acesso a dados"]
    E --> F["Dia 16: decisão de notificar titulares e autoridade"]
```

| Marco | Observação |
|---|---|
| Exposição | 11 dias |
| Detecção | Externa (pesquisador): **não** foi detectada pela empresa |
| Contenção | 2 horas após a notificação |
| Escopo | Indeterminado pela ausência de eventos de dados |

## 3.1 Mapeamento ATT&CK for Cloud

| Técnica | Aplicação |
|---|---|
| T1530 Dados de armazenamento em nuvem | Acesso anônimo ao objeto exposto (provável) |
| T1619 Descoberta de objetos de armazenamento | Enumeração de buckets por terceiros |

## 4. Falhas e acertos de controle

| Controle | Estado | Pasta |
|---|---|---|
| Bloqueio de acesso público em nível de conta e política organizacional | **Ausente** | 09, 24 a 26 |
| Classificação de dados e processo de compartilhamento com parceiros | **Ausente** (compartilhamento por link público) | 09 |
| Registros de acesso a dados e eventos de dados | **Desabilitados** | 13 e 25 |
| Detecção de exposição (postura contínua) | Habilitada em 30% das contas | 17 |
| Resposta: contenção rápida após o aviso | **Funcionou** | 22 |
| Canal para pesquisadores (política de divulgação) | **Funcionou**: o aviso chegou à equipe certa | 22 |

## 5. Análise do escopo sem registros de acesso

| Fonte | O que permite | Limitação |
|---|---|---|
| Registros de acesso do servidor do armazenamento | Quem leu o objeto, por IP e horário | Desabilitados |
| Eventos de dados da trilha de auditoria | Operações em objetos | Desabilitados |
| Registros do CDN ou de balanceadores | Acessos intermediados | Não aplicável |
| Métricas de transferência (volume de saída) | Indício de leituras em volume | Não identifica os leitores |
| Resultado | Tratou-se a exposição como **presumivelmente acessada** e notificou-se com base no risco | |

### Análise de dados sintéticos em DuckDB (exemplo de como seria com registros)

`acessos_objeto.csv` (fictício):

```
horario,tipo_requisitante,ip,objeto,bytes
2026-10-12 03:10:00,anonimo,203.0.113.10,exportacao_clientes.csv,52000000
2026-10-12 03:12:00,anonimo,203.0.113.10,exportacao_clientes.csv,52000000
2026-10-15 22:40:00,anonimo,198.51.100.77,exportacao_clientes.csv,52000000
2026-10-16 09:00:00,identidade,10.20.0.8,relatorio_vendas.csv,1200000
```

```sql
-- Leituras anônimas do objeto exposto, por origem (quantidade, volume e janela de tempo)
SELECT ip, count(*) AS leituras, sum(bytes) AS bytes_totais,
       min(horario) AS primeira, max(horario) AS ultima
FROM read_csv_auto('acessos_objeto.csv')
WHERE tipo_requisitante = 'anonimo' AND objeto = 'exportacao_clientes.csv'
GROUP BY ip
ORDER BY leituras DESC;
```

Com registros, seria possível **determinar quantas origens leram o arquivo** e reduzir a incerteza da avaliação de risco.

## 6. Aspectos legais e de comunicação

| Tema | Ação |
|---|---|
| Avaliação do incidente | O encarregado (DPO), o jurídico e a segurança avaliaram risco ou dano relevante aos titulares |
| Comunicação à ANPD e aos titulares | Feita dentro do prazo regulatório (confirmar o prazo e o formato vigentes, por exemplo, na Res. CD/ANPD 15/2024) |
| Conteúdo da comunicação | Natureza dos dados, titulares afetados, medidas adotadas, riscos e orientações aos titulares |
| Registro do incidente | Documentação das decisões, das evidências e do raciocínio sobre o risco |
| Comunicação a parceiros e à imprensa | Roteiro aprovado, com porta-voz definido |

## 7. Impacto (fictício)

| Dimensão | Valor |
|---|---|
| Titulares potencialmente afetados | 380.000 |
| Custos diretos (resposta, comunicação, consultoria jurídica e monitoramento) | R$ 1,8 milhão |
| Impacto reputacional | Reclamações e perda de confiança; acompanhamento regulatório |
| Duração da exposição | 11 dias |

## 8. Causas raiz

| Porquê | Resposta |
|---|---|
| Por que o dado ficou público? | O analista liberou acesso público para compartilhar com um parceiro |
| Por que foi possível? | Não havia bloqueio de acesso público imposto pela organização |
| Por que não havia? | A governança de contas e de políticas não cobria todas as contas (pasta 24 a 26) |
| Por que o parceiro recebia dados por link público? | Não existia um processo seguro e fácil de compartilhamento |
| Por que a empresa não detectou? | Postura contínua parcial e sem alertas de exposição de dados restritos; registros desabilitados |

**Causa raiz:** ausência de **barreiras preventivas organizacionais**, de **caminho seguro de compartilhamento** e de **visibilidade** sobre dados restritos.

## 9. Ações corretivas

| Ação | Pasta | Indicador |
|---|---|---|
| Bloqueio de acesso público por política organizacional em todas as contas | 24 a 26 | DAT-001 = 0 |
| Processo de compartilhamento com parceiros (URLs de curta duração, identidades federadas e pontos de acesso) | 09 | Compartilhamentos por link público = 0 |
| Registros de acesso a dados em buckets classificados como restritos | 13 | DET-001 e cobertura de eventos de dados |
| Postura contínua em 100% das contas e alertas de exposição de dados restritos | 17 | POS-001 = 100% |
| Classificação de dados e proteção por classificação | 09 e 10 | DAT-007 acima de 90% |
| Revisão do canal de divulgação de vulnerabilidades e tempos de resposta | 22 | MTTA e MTTC dentro das metas |

## 10. Lições

- A prevenção organizacional (políticas) é mais eficaz que a correção caso a caso.
- Sem **registros de acesso a dados**, o escopo de um incidente fica incerto e o risco precisa ser presumido.
- Um **caminho seguro de compartilhamento** reduz a tentação de soluções inseguras.
- Canais para **pesquisadores** têm valor: respostas rápidas limitam a exposição.

## 11. Perguntas para discussão

1. Que controles preventivos teriam impedido a exposição, e em que ordem os implantaria?
2. Como estimar a probabilidade de acesso por terceiros sem registros? Que decisão de notificação você recomendaria?
3. Que evidências a empresa deveria preservar nas primeiras 24 horas?
4. Como oferecer um caminho seguro de compartilhamento que as equipes realmente usem?
5. Que indicadores comprovariam a melhoria em 6 meses?

## 12. Normas e frameworks relevantes

- MITRE ATT&CK for Cloud; CIS Benchmarks; benchmarks dos provedores (pastas 24 a 26); NIST SP 800-61 Rev. 3
- ISO/IEC 27001:2022 e 27018:2019; LGPD (arts. 46 a 48); pastas 09, 13, 17, 22 e 27 deste repositório
