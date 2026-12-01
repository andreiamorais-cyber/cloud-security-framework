# Testes de Segurança Contínuos e Validação

> **Objetivo pedagógico:** automatizar os testes de segurança após a construção: usar **DAST** em ambientes de homologação, testar **APIs** a partir de especificações (OpenAPI), escrever **testes de abuso** para os requisitos de segurança (por exemplo, autorização por objeto), aplicar **fuzzing** e testes baseados em propriedades, validar **controles e detecções** em pipeline e em exercícios, e complementar com programas de divulgação de vulnerabilidades e validação em produção controlada.

> **Segurança e autorização:** execute testes **apenas** em ambientes e aplicações **próprios ou autorizados**, de preferência em **homologação**. Testes automatizados podem gerar carga e dados: use dados sintéticos e limites de taxa. Não teste ambientes de terceiros nem produção sem autorização formal (pasta 16, arquivo 2).

## 1. Testes de segurança no ciclo de entrega

| Tipo de teste | O que verifica | Quando | Ferramentas (exemplos) |
|---|---|---|---|
| Testes de unidade e de integração de segurança | Requisitos e casos de abuso (autorização, validação e erros) | A cada *pull request* | Estruturas de teste da linguagem |
| DAST (teste dinâmico) | A aplicação em execução, de fora, em busca de falhas comuns | Após implantar em homologação | OWASP ZAP e Burp Suite |
| Testes de API a partir de especificação | Conformidade com o contrato e falhas de segurança em APIs | Após implantar em homologação | Schemathesis e ZAP (importação de OpenAPI) |
| Fuzzing e testes baseados em propriedades | Entradas inesperadas, falhas de tratamento e travamentos | Contínuo ou periódico | Hypothesis, libFuzzer, AFL++ e fuzzers de API |
| IAST e RASP (instrumentação) | Comportamento em execução e proteção em tempo de execução de aplicações | Em homologação ou produção | Soluções comerciais e de código aberto |
| Testes de infraestrutura | Configuração real dos ambientes | Após implantar | Verificações de postura (pasta 17) |
| Validação de detecções | As detecções disparam para as técnicas relevantes | Periódico e após mudanças | Equipe roxa e emulação (pasta 16, arquivo 5) |
| Testes de intrusão | Explorabilidade e impacto | Anual e antes de lançamentos críticos | Pasta 16 |

## 2. Testes de abuso: transformar requisitos em testes automatizados

Os requisitos de segurança escritos como critérios de aceitação (pasta 14, arquivo 5) devem virar **testes automatizados** que rodam a cada alteração.

```python
# Exemplo ilustrativo (pytest): garante que um cliente não acessa o extrato de outro (autorização em nível de objeto)
# Executar apenas contra um ambiente de homologação próprio, com dados sintéticos
import os
import requests

BASE = os.environ["URL_BASE_HOMOLOGACAO"]            # por exemplo, https://homolog.exemplo.org/api
TOKEN_CLIENTE_A = os.environ["TOKEN_CLIENTE_A_TESTE"] # token de um cliente de teste
ID_EXTRATO_CLIENTE_B = os.environ["ID_EXTRATO_CLIENTE_B_TESTE"]  # extrato que pertence a outro cliente de teste


def cabecalhos(token: str) -> dict:
    return {"Authorization": f"Bearer {token}"}


def test_cliente_nao_acessa_extrato_de_outro_cliente():
    r = requests.get(f"{BASE}/extratos/{ID_EXTRATO_CLIENTE_B}", headers=cabecalhos(TOKEN_CLIENTE_A), timeout=10)
    # Esperado: acesso negado ou recurso inexistente para o solicitante, nunca o conteúdo do outro cliente
    assert r.status_code in (403, 404)


def test_requisicao_sem_token_e_negada():
    r = requests.get(f"{BASE}/extratos/{ID_EXTRATO_CLIENTE_B}", timeout=10)
    assert r.status_code in (401, 403)


def test_identificador_malformado_e_rejeitado():
    r = requests.get(f"{BASE}/extratos/' OR '1'='1", headers=cabecalhos(TOKEN_CLIENTE_A), timeout=10)
    assert r.status_code in (400, 404, 422)
```

As credenciais de teste vêm de **variáveis de ambiente** (fornecidas pelo cofre do pipeline), **nunca** do código. Os testes verificam **o comportamento defensivo** esperado e devem existir para cada requisito de segurança relevante (autorização, expiração de links, limites de taxa e validação).

## 3. DAST em homologação

O **DAST** interage com a aplicação em execução, como um atacante externo faria, procurando falhas como injeção, configurações inseguras de cabeçalhos e exposição de informações.

```bash
# Varredura básica passiva do OWASP ZAP contra um ambiente de HOMOLOGAÇÃO próprio (confirme as opções na documentação da versão)
docker run --rm -v "$(pwd)":/zap/wrk:rw -t ghcr.io/zaproxy/zaproxy:stable \
  zap-baseline.py -t https://homolog.exemplo.org -r relatorio-zap.html
```

| Aspecto | Orientação |
|---|---|
| Varredura básica (passiva) versus completa (ativa) | A básica observa as respostas sem enviar ataques; a ativa envia requisições maliciosas e **pode alterar dados**: use apenas em homologação com dados de teste |
| Autenticação | Configurar sessões autenticadas para cobrir áreas protegidas, com contas de teste de privilégios diferentes |
| Escopo e limites | Restringir ao ambiente de homologação e a limites de taxa |
| Triagem | Resultados do DAST exigem validação: ajustar regras e suprimir falsos positivos com justificativa |
| Integração | Resultados em formatos padrão (por exemplo, SARIF ou relatórios) no painel central (arquivo 3) |

## 4. Testes de API a partir da especificação

APIs com especificação **OpenAPI** permitem gerar **testes automáticos** de conformidade e de robustez.

```bash
# Testes baseados em propriedades a partir da especificação OpenAPI, contra HOMOLOGAÇÃO (confirme as opções na versão instalada)
schemathesis run https://homolog.exemplo.org/openapi.json \
  --url https://homolog.exemplo.org/api \
  --checks all
```

| O que se verifica | Exemplos |
|---|---|
| Conformidade com o contrato | Respostas que violam o esquema; códigos de status inesperados |
| Robustez | Erros 5xx por entradas inesperadas; falhas de tratamento |
| Segurança | Respostas que revelam detalhes internos; ausência de autenticação em operações que deveriam exigi-la |
| Cobertura | Todas as operações e parâmetros da especificação |

Combine com testes de autorização (item 2) e com revisões de lógica de negócio, que testes automáticos genéricos **não cobrem** bem (por exemplo, abuso de funcionalidades de estorno e de saldo).

## 5. Fuzzing e testes baseados em propriedades

| Técnica | Descrição | Uso |
|---|---|---|
| Fuzzing de código (libFuzzer e AFL++) | Gera entradas aleatórias e mutadas para encontrar travamentos e falhas de memória | Analisadores, decodificadores e bibliotecas em linguagens com gerenciamento manual de memória |
| Testes baseados em propriedades (Hypothesis, QuickCheck e semelhantes) | Verifica propriedades gerais (por exemplo, "nunca retorna dados de outro usuário") sobre muitas entradas geradas | Lógica de negócio e validação |
| Fuzzing de APIs | Mutação de requisições a partir de especificações | APIs REST e GraphQL |
| Integração em CI | Execuções curtas em *pull requests* e longas em horários programados | Controlar o tempo do pipeline |

## 6. Validação de controles e detecções em pipeline e em exercícios

| Validação | Descrição |
|---|---|
| Testes de políticas | Tentar criar um recurso proibido (por exemplo, armazenamento público) em uma conta de teste e confirmar que a política **nega** (pasta 17, arquivo 5) |
| Testes de admissão | Tentar implantar uma imagem não assinada ou um pod privilegiado em homologação e confirmar a **negação** (pastas 19 e 20) |
| Testes de rede | Confirmar que comunicações não autorizadas são bloqueadas (pasta 20, arquivo 5) |
| Testes de detecção como código | Emulação de técnicas em laboratório com validação de alertas (pasta 16, arquivo 5) |
| Equipe roxa recorrente | Ciclos periódicos para as técnicas priorizadas pela modelagem de ameaças |
| Testes de recuperação | Restauração de backups e reversão de implantações |

## 7. Validação em produção (*shift-right*) e divulgação de vulnerabilidades

| Prática | Descrição |
|---|---|
| Monitoramento e detecção em execução | Detecções ligadas às ameaças modeladas (pastas 13 e 18) |
| *Canary tokens* e iscas | Credenciais e arquivos-isca que alertam quando acessados |
| Monitoramento sintético | Verificações contínuas de endpoints, certificados e cabeçalhos de segurança |
| Programa de divulgação de vulnerabilidades (VDP) e de recompensas (*bug bounty*) | Canal formal e regras para pesquisadores externos reportarem falhas, com resposta e correção (ISO/IEC 29147 e 30111) |
| Testes de intrusão periódicos | Verificação independente (pasta 16) |
| Revisão pós-incidente | Cada incidente gera testes e detecções novos |

## 8. Gestão dos resultados

| Prática | Descrição |
|---|---|
| Fluxo único de achados | Resultados de DAST, API, fuzzing e testes de abuso no mesmo painel e fluxo (arquivo 3) |
| Priorização por contexto | Exposição, dados e explorabilidade (pasta 15, arquivo 4) |
| Reprodutibilidade | Cada achado com passos de reprodução e, quando possível, um teste automatizado de regressão |
| Teste de regressão | Toda falha corrigida ganha um teste para evitar o retorno |
| Prazos | Alinhados aos SLAs de vulnerabilidades (pasta 15, arquivo 7) |
| Tempo do pipeline | Testes demorados em horários programados, e não em cada *pull request* |

```mermaid
flowchart TD
    A["Deploy em homologação"] --> B["Testes de abuso e de integração de segurança"]
    A --> C["DAST (passivo, depois ativo em janela controlada)"]
    A --> D["Testes de API a partir da especificação"]
    B --> E["Resultados consolidados e priorizados"]
    C --> E
    D --> E
    E --> F{"Achados novos graves?"}
    F -- "Sim" --> G["Bloquear a promoção e abrir correções com testes de regressão"]
    F -- "Não" --> H["Promover para produção com monitoramento"]
    H --> I["Detecções, iscas, VDP e testes de intrusão periódicos"]
    I --> J["Lições realimentam requisitos, testes e detecções"]
```

## 9. Exemplo prático: testes contínuos em uma plataforma de pagamentos

| Item | Antes | Depois |
|---|---|---|
| Testes de abuso | Nenhum | 64 testes automatizados derivados dos requisitos de segurança (autorização por objeto, expiração de links, limites de taxa e validação), executados a cada *pull request* |
| DAST | Anual, por consultoria | Varredura passiva a cada implantação em homologação e ativa semanal em janela controlada |
| APIs | Sem testes a partir da especificação | Testes baseados em propriedades a partir do OpenAPI, nas 41 operações |
| Fuzzing | Nenhum | Fuzzing de analisadores de arquivos em horários programados; 3 falhas de tratamento encontradas e corrigidas |
| Validação de controles | Manual | 18 testes automáticos de política, de admissão e de rede; 11 detecções validadas em equipe roxa trimestral |
| Divulgação | Sem canal | VDP publicado; 7 relatos válidos no primeiro ano |
| Regressão | Falhas reapareciam | Cada correção ganha um teste; 0 reincidências no período |
| Resultado | Vulnerabilidades encontradas só em testes de intrusão anuais caíram 65%, e a maioria passou a ser detectada antes da produção | |

## 10. Casos de uso corporativos

- Biblioteca de testes de abuso reutilizáveis por tipo de requisito (autorização, autenticação e validação).
- DAST e testes de API padronizados na via pavimentada, com ambientes de homologação preparados.
- Programa de divulgação de vulnerabilidades integrado ao fluxo de correção.

## 11. Normas e frameworks relevantes

- OWASP Web Security Testing Guide, ASVS (verificação) e API Security Top 10; NIST SP 800-218 (PW.8, testes de código executável); NIST SP 800-115
- ISO/IEC 27002:2022 (8.29, testes de segurança em desenvolvimento e aceitação); ISO/IEC 29147 e 30111; NIST SP 800-53 Rev. 5 (SA-11 e CA-8)
- PCI DSS v4.0.1 (6.4 e 11.4); documentação de OWASP ZAP, Schemathesis, Hypothesis e libFuzzer

## 12. Checklist operacional: testes contínuos

- [ ] Requisitos de segurança traduzidos em testes automatizados de abuso, executados a cada alteração
- [ ] DAST (passivo e ativo) e testes de API a partir da especificação em homologação, com dados sintéticos e autorização
- [ ] Fuzzing e testes baseados em propriedades onde fizer sentido, com execuções programadas
- [ ] Testes automáticos de políticas, de admissão, de rede e de detecções
- [ ] Resultados consolidados, priorizados por contexto, com reprodução e prazos
- [ ] Cada falha corrigida com um teste de regressão
- [ ] Programa de divulgação de vulnerabilidades e testes de intrusão periódicos
- [ ] Credenciais de teste fora do código, em cofre do pipeline
- [ ] Revisão semestral da cobertura de testes

## 13. Referências

- OWASP. Web Security Testing Guide; ZAP (zaproxy.org).
- Schemathesis (schemathesis.readthedocs.io); Hypothesis (hypothesis.works); LLVM libFuzzer e AFL++ (documentação).
- ISO/IEC 29147:2018 e ISO/IEC 30111:2019.
- Pastas 14, 15, 16, 17 e 20 deste repositório.
