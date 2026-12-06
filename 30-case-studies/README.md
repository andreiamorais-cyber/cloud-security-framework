# 30 Estudos de Caso

## Objetivo

Consolidar o conteúdo do repositório em estudos de caso fictícios, realistas e integrados: analisar incidentes e programas de segurança em nuvem do contexto à análise técnica, das falhas de controle à resposta, e das lições às ações corretivas, ligando cada caso às pastas, aos controles e às métricas do repositório.

## Aviso importante

**Todos os casos são fictícios.** Organizações, pessoas, números, datas e eventos foram inventados para fins de treinamento, inspirados em **padrões** conhecidos de incidentes em nuvem. Qualquer semelhança com fatos reais é coincidência. As referências a incidentes públicos, quando existirem, devem ser **confirmadas nas fontes primárias**.

## Trilha de estudo recomendada

```mermaid
flowchart LR
    A["1. Metodologia"] --> B["2. Caso 1: exposição de dados"]
    B --> C["3. Caso 2: pipeline e cadeia de suprimentos"]
    C --> D["4. Caso 3: aplicação e credenciais de instância"]
    D --> E["5. Caso 4: administrador e backups"]
    E --> F["6. Caso 5: terceiro e regulador"]
    F --> G["7. Caso 6: transformação do programa"]
    G --> H["8. Lições, matriz e checklist final"]
```

## Conteúdo da pasta

| Ordem | Arquivo | Objetivo |
|---|---|---|
| 1 | [fundamentos-e-metodologia-dos-estudos-de-caso.md](fundamentos-e-metodologia-dos-estudos-de-caso.md) | Como analisar um caso, modelo de relatório, rubrica e padrões de incidentes |
| 2 | [caso-1-exposicao-de-dados-por-configuracao.md](caso-1-exposicao-de-dados-por-configuracao.md) | Bucket exposto, ausência de registros e notificação |
| 3 | [caso-2-credenciais-de-pipeline-e-cadeia-de-suprimentos.md](caso-2-credenciais-de-pipeline-e-cadeia-de-suprimentos.md) | Segredos de CI e CD, abuso de recursos e exfiltração |
| 4 | [caso-3-vulnerabilidade-de-aplicacao-e-credenciais-de-instancia.md](caso-3-vulnerabilidade-de-aplicacao-e-credenciais-de-instancia.md) | SSRF, metadados e papel com privilégio excessivo |
| 5 | [caso-4-comprometimento-de-administrador-e-destruicao-de-backups.md](caso-4-comprometimento-de-administrador-e-destruicao-de-backups.md) | Phishing de administrador, persistência e recuperação |
| 6 | [caso-5-incidente-em-terceiro-e-resposta-regulatoria.md](caso-5-incidente-em-terceiro-e-resposta-regulatoria.md) | Token de integração, SaaS e comunicação a autoridades |
| 7 | [caso-6-transformacao-do-programa-de-seguranca-em-nuvem.md](caso-6-transformacao-do-programa-de-seguranca-em-nuvem.md) | Diagnóstico, roadmap, métricas e auditoria em 24 meses |
| 8 | [licoes-transversais-matriz-de-controles-e-checklist-final.md](licoes-transversais-matriz-de-controles-e-checklist-final.md) | Lições, matriz de controles por caso, exercícios e checklist final |

## Como usar esta pasta

- Leia a metodologia e, em seguida, cada caso: primeiro o resumo e a linha do tempo, depois tente responder às perguntas de discussão antes de ler as lições
- Em grupo, atribua papéis (gestão de incidentes, engenharia, jurídico e privacidade, comunicação e auditoria)
- Use as consultas e os dados sintéticos em ambiente de laboratório, sem dados reais

## Relação com outras pastas

- 04, 06, 08, 09 e 10: riscos, identidade, rede, dados e criptografia
- 13, 14 e 17: monitoramento, modelagem de ameaças e postura
- 15, 18 a 21: vulnerabilidades, cargas, contêineres, Kubernetes e DevSecOps
- 22 e 23: resposta a incidentes e forense
- 24 a 26: execução por provedor
- 27 a 29: métricas, roadmap e auditorias

## Referências

- MITRE ATT&CK for Cloud
- NIST SP 800-61 Rev. 3 (resposta a incidentes)
- Pastas 01 a 29 deste repositório
