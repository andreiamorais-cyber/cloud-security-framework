# Coleta, Automação e Métricas como Código

> **Objetivo pedagógico:** projetar o **pipeline de dados** das métricas (fontes, normalização, armazenamento e consulta), tratar as **definições de métricas como código** (arquivos versionados, validados e revisados), garantir a **qualidade e a rastreabilidade** dos dados, proteger os dados das métricas e automatizar a produção de relatórios.

> **Segurança:** as consultas e os scripts deste arquivo são de **leitura** e usam dados fictícios. Os dados de métricas podem ser sensíveis (por exemplo, listas de recursos expostos): restrinja o acesso e minimize a retenção.

## 1. Arquitetura de referência

```mermaid
flowchart LR
    A["Fontes: APIs de provedores, CSPM, inventário, SIEM, IdP, CI e CD, tickets"] --> B["Coleta agendada (somente leitura)"]
    B --> C["Zona bruta: instantâneos com data e hora, imutáveis"]
    C --> D["Normalização: esquema comum por provedor"]
    D --> E["Armazenamento analítico: Parquet, DuckDB, BigQuery, Athena ou Synapse"]
    E --> F["Métricas como código: definições versionadas e consultas"]
    F --> G["Painéis e relatórios"]
    F --> H["Evidências para auditoria"]
    I["Controle de acesso, qualidade e retenção"] -.-> C
    I -.-> E
```

| Camada | Função | Boas práticas |
|---|---|---|
| Fontes | CSPM (Security Hub, Defender for Cloud e SCC), inventário (Resource Graph, Config e Asset Inventory), IdP, SIEM, CI e CD, ferramentas de tickets | Contas de leitura com **privilégio mínimo**; acesso por federação |
| Coleta | Exportações agendadas e APIs | Idempotente, com carimbo de data e hora e registro de execução |
| Zona bruta | Instantâneos imutáveis | Permitem **reproduzir** números passados e auditar |
| Normalização | Esquema comum (provedor, conta, recurso, tipo, criticidade, dono, controle, severidade, estado, datas) | Mapeamentos documentados entre provedores |
| Armazenamento analítico | Arquivos colunares e motores SQL | Tabelas por domínio e por data |
| Métricas como código | Definições (YAML) e consultas (SQL) | Versionadas, revisadas por pares e testadas |
| Saídas | Painéis, relatórios e evidências | Geradas por pipeline, com versão |

## 2. Esquema comum (exemplo)

| Tabela | Colunas principais |
|---|---|
| `inventario` | `data`, `provedor`, `conta`, `recurso_id`, `tipo`, `criticidade`, `dono`, `classificacao`, `regiao` |
| `achados` | `data`, `provedor`, `conta`, `recurso_id`, `controle`, `severidade`, `estado`, `aberto_em`, `fechado_em`, `dono` |
| `identidades` | `data`, `provedor`, `identidade`, `tipo`, `privilegiada`, `mfa`, `criada_em`, `ultimo_uso`, `expira_em` |
| `vulnerabilidades` | `data`, `ativo`, `cve`, `prioridade`, `kev`, `epss`, `exposto`, `aberta_em`, `corrigida_em` |
| `incidentes` | `id`, `severidade`, `causa_raiz`, `inicio_estimado`, `alerta_em`, `reconhecido_em`, `contido_em`, `resolvido_em` |

A **criticidade** e o **dono** vêm das etiquetas (pasta 15, arquivo 2); sem elas, as métricas não podem ser segmentadas.

## 3. Definição de métricas como código

```yaml
# metricas/IDN-002.yaml
id: IDN-002
nome: Administradores com MFA resistente a phishing
objetivo: Reduzir o risco de comprometimento de contas privilegiadas
tipo: indicador_de_controle
formula: administradores_com_mfa_resistente / total_de_administradores * 100
fonte:
  - provedor_de_identidade
  - inventario_de_contas_privilegiadas
frequencia: semanal
dono: Identidade
meta: 100
limiares:
  verde: ">= 98"
  amarelo: "90 a 97,9"
  vermelho: "< 90"
publico:
  - CISO
  - comite_de_riscos
qualidade:
  atualidade_maxima_horas: 24
  cobertura_minima_pct: 99
revisao: 2027-06-30
```

Cada definição fica em um repositório com **revisão por pares** e **histórico de mudanças**; alterações de fórmula geram **nova versão** e um registro explicando o impacto na série histórica.

### Validador de definições (Python, somente leitura)

```python
#!/usr/bin/env python3
"""Valida as definições de métricas (campos obrigatórios e coerência básica)."""
import sys
from pathlib import Path

import yaml

OBRIGATORIOS = ["id", "nome", "objetivo", "tipo", "formula", "fonte",
                "frequencia", "dono", "meta", "limiares", "qualidade"]
FREQUENCIAS = {"diaria", "semanal", "mensal", "trimestral"}


def validar(caminho: Path) -> list[str]:
    erros = []
    dados = yaml.safe_load(caminho.read_text(encoding="utf-8")) or {}
    for campo in OBRIGATORIOS:
        if campo not in dados:
            erros.append(f"{caminho.name}: campo obrigatório ausente: {campo}")
    if dados.get("frequencia") not in FREQUENCIAS:
        erros.append(f"{caminho.name}: frequência inválida: {dados.get('frequencia')}")
    if dados.get("id") and dados["id"] != caminho.stem:
        erros.append(f"{caminho.name}: o identificador deve coincidir com o nome do arquivo")
    return erros


def main(pasta: str) -> int:
    erros = []
    for arquivo in sorted(Path(pasta).glob("*.yaml")):
        erros.extend(validar(arquivo))
    for erro in erros:
        print(erro)
    print(f"Validação concluída: {len(erros)} erro(s).")
    return 1 if erros else 0


if __name__ == "__main__":
    sys.exit(main(sys.argv[1] if len(sys.argv) > 1 else "metricas"))
```

Execução: `python validar_metricas.py metricas/` (requer `pip install pyyaml`). Integre ao pipeline do repositório de métricas, como verificação obrigatória de cada alteração.

## 4. Consultas e verificações de qualidade (DuckDB)

```sql
-- Qualidade: atualidade das fontes (última data de coleta por fonte) e alerta de dado obsoleto
SELECT fonte, max(data) AS ultima_coleta,
       date_diff('hour', max(CAST(data AS TIMESTAMP)), TIMESTAMP '2026-11-30 12:00:00') AS horas_de_atraso
FROM read_csv_auto('coletas.csv')
GROUP BY fonte
HAVING horas_de_atraso > 24;

-- Cobertura: contas do inventário sem nenhum achado avaliado (possível lacuna de avaliação)
SELECT i.provedor, i.conta
FROM (SELECT DISTINCT provedor, conta FROM read_csv_auto('inventario.csv')) AS i
LEFT JOIN (SELECT DISTINCT provedor, conta FROM read_csv_auto('achados.csv')) AS a
  ON i.provedor = a.provedor AND i.conta = a.conta
WHERE a.conta IS NULL;

-- Série mensal: conformidade por provedor (tendência)
SELECT date_trunc('month', CAST(data AS DATE)) AS mes, provedor,
       round(100.0 * count(*) FILTER (WHERE estado = 'PASSED') / count(*), 1) AS conformidade_pct
FROM read_csv_auto('achados.csv')
GROUP BY mes, provedor
ORDER BY mes, provedor;
```

## 5. Automação, retenção e proteção dos dados

| Tema | Prática |
|---|---|
| Agendamento | Coleta e cálculo por pipeline (por exemplo, diário e semanal), com registro de execução e alertas de falha |
| Reprodutibilidade | Versão do código, das definições e dos dados bruta em cada relatório |
| Retenção | Séries históricas conforme a política (por exemplo, 24 a 36 meses); dados brutos sensíveis com retenção menor |
| Controle de acesso | Papéis separados para produção, leitura de painéis e administração; dados de recursos expostos com acesso restrito |
| Minimização | Evitar dados pessoais nas métricas; agregar por equipe e por classificação quando possível (LGPD) |
| Evidências de auditoria | Armazenar consultas, resultados e versões por período, com integridade (hash) |
| Tratamento de lacunas | Marcar valores ausentes como "sem dados" e **nunca** como conformes |
| Testes | Testes de unidade das consultas com dados sintéticos e comparação com cálculos manuais |

## 6. Exemplo prático: do manual ao automatizado

| Item | Antes | Depois |
|---|---|---|
| Coleta | Planilhas preenchidas manualmente por equipe, mensalmente | Exportações automáticas de 3 provedores, diárias |
| Definições | Conhecimento tácito; cada equipe calculava de um jeito | 46 métricas em YAML, com dono, fonte e fórmula; validador no pipeline |
| Tempo de produção do relatório mensal | 11 dias úteis | 1 dia útil |
| Divergências entre números | Frequentes | Fonte única; divergências tratadas por revisão de definições |
| Auditoria | Evidências dispersas | Consultas, versões e resultados arquivados por período |
| Resultado | Confiança nos números, tendências comparáveis e liberação de tempo da equipe para ações | |

## 7. Casos de uso corporativos

- Repositório de métricas como código, com revisão, testes e relatórios gerados por pipeline.
- Esquema comum entre provedores para comparar Azure, AWS e Google Cloud.
- Painel de qualidade dos dados (atualidade, cobertura e lacunas).

## 8. Normas e frameworks relevantes

- ISO/IEC 27004:2016 (atributos e qualidade das medidas); ISO/IEC 27001:2022 (informação documentada e 9.1)
- NIST SP 800-55; NIST SP 800-53 Rev. 5 (AU, CA-7 e SI-12); COBIT 2019
- LGPD (minimização e segurança); pastas 12, 13, 17 e 21 deste repositório

## 9. Checklist operacional: coleta e métricas como código

- [ ] Fontes com contas de leitura de privilégio mínimo e coleta idempotente
- [ ] Zona bruta imutável, esquema comum e mapeamentos documentados
- [ ] Definições em YAML versionadas, revisadas e validadas no pipeline
- [ ] Verificações de qualidade (atualidade, cobertura e lacunas) automáticas, com alertas
- [ ] Lacunas tratadas como "sem dados", e não como conformidade
- [ ] Controle de acesso, minimização e retenção dos dados de métricas
- [ ] Evidências por período, com versão e integridade
- [ ] Revisão semestral do pipeline e das definições

## 10. Referências

- ISO/IEC. ISO/IEC 27004:2016.
- NIST. SP 800-55; SP 800-53 Rev. 5.
- Pastas 12, 13, 17, 21 e 24 a 26 deste repositório.
