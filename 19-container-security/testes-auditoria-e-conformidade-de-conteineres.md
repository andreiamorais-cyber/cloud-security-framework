# Testes, Auditoria e Conformidade de Contêineres

> **Objetivo pedagógico:** verificar e demonstrar que os contêineres atendem ao padrão de segurança: usar o **CIS Docker Benchmark** e ferramentas de auditoria (Docker Bench for Security, Dockle e Trivy), escrever **política como código para Dockerfiles** com Open Policy Agent e Conftest, detectar **deriva entre a imagem e o contêiner em execução**, planejar testes de escape e de equipe roxa em laboratório, mapear os controles a normas (NIST SP 800-190 e PCI SSC), reunir evidências para auditorias e analisar resultados com DuckDB.

> **Segurança:** execute as verificações em hosts e ambientes **próprios ou autorizados**. Testes de escape devem ocorrer apenas em **laboratório isolado**, com regras de engajamento (pasta 16, arquivo 2).

## 1. O que verificar e com que ferramentas

| Objeto | O que se verifica | Ferramentas e referências |
|---|---|---|
| Dockerfile | Boas práticas e riscos (usuário, base, segredos e instruções inseguras) | Hadolint; política como código (Conftest) |
| Imagem | Vulnerabilidades, segredos, usuário, configurações e itens do CIS | Trivy, Dockle, Grype |
| Daemon e host | Configuração do host, do daemon e de arquivos sensíveis | CIS Docker Benchmark; Docker Bench for Security |
| Contêineres em execução | Privilégios, montagens, rede, usuário e limites | `docker inspect` e verificações de configuração (arquivo 4, item 6) |
| Registros | Acesso, imutabilidade, varredura e retenção | Verificações de leitura (arquivo 3) |
| Cadeia de suprimentos | Assinaturas, atestações e proveniência | cosign, Notation e política de admissão |
| Orquestrador | RBAC, admissão e políticas de rede | CIS Kubernetes Benchmark; Kubescape (pasta 20) |

## 2. CIS Docker Benchmark e Docker Bench for Security

O **CIS Docker Benchmark** reúne recomendações de configuração organizadas em áreas: configuração do host, do daemon, arquivos de configuração, imagens e arquivos de construção, runtime dos contêineres, operações de segurança do Docker e, em versões aplicáveis, *swarm*.

O **Docker Bench for Security** é um script que verifica automaticamente muitas dessas recomendações em um host.

```bash
# Execução do Docker Bench for Security em um host de laboratório ou autorizado (somente leitura; confirme as instruções no repositório oficial)
git clone https://github.com/docker/docker-bench-security.git
cd docker-bench-security
sudo sh docker-bench-security.sh
```

| Resultado do script | Interpretação |
|---|---|
| `PASS` | Atende à recomendação |
| `WARN` | Não atende: avaliar o contexto e corrigir ou documentar a exceção |
| `INFO` | Informação ou verificação manual necessária |
| `NOTE` | Observação |

Os resultados exigem **julgamento**: algumas recomendações não se aplicam a todos os ambientes (por exemplo, quando se usa um serviço gerenciado). Registre as exceções com justificativa.

## 3. Política como código para Dockerfiles (Conftest e Rego)

O **Conftest** aplica políticas escritas em Rego a arquivos de configuração, inclusive Dockerfiles. Cada instrução do Dockerfile é analisada como um item de uma lista (com campos como `Cmd` e `Value`).

```rego
# politicas/dockerfile.rego — exemplo ilustrativo
package main

import rego.v1

# Nega bases com a etiqueta latest
deny contains msg if {
	some i
	input[i].Cmd == "from"
	imagem := input[i].Value[0]
	endswith(imagem, ":latest")
	msg := sprintf("Instrução %d: não use a etiqueta latest (%s); fixe a versão ou o resumo", [i, imagem])
}

# Nega bases sem etiqueta e sem resumo (equivalem a latest)
deny contains msg if {
	some i
	input[i].Cmd == "from"
	imagem := input[i].Value[0]
	imagem != "scratch"
	not contains(imagem, ":")
	not contains(imagem, "@")
	not contains(imagem, "$")
	msg := sprintf("Instrução %d: a base %s não define versão nem resumo", [i, imagem])
}

# Exige a definição de um usuário (evita executar como administrador)
tem_usuario if {
	some i
	input[i].Cmd == "user"
}

deny contains msg if {
	not tem_usuario
	msg := "O Dockerfile não define USER: a imagem executaria como administrador"
}

# Nega segredos óbvios em variáveis de ambiente
deny contains msg if {
	some i
	input[i].Cmd == "env"
	chave := lower(input[i].Value[0])
	some palavra in ["password", "senha", "secret", "token", "apikey"]
	contains(chave, palavra)
	msg := sprintf("Instrução %d: possível segredo em ENV (%s); use segredos do BuildKit ou cofre", [i, input[i].Value[0]])
}
```

```bash
# Avaliar o Dockerfile com as políticas (somente leitura)
conftest test Dockerfile --policy politicas/ --parser dockerfile
```

As políticas são **ilustrativas** e simplificadas (por exemplo, a regra de variáveis de ambiente cobre apenas o primeiro item de `ENV`). Teste com Dockerfiles de exemplo, positivos e negativos, versione as regras e incorpore-as ao pipeline (arquivo 2).

## 4. Deriva entre a imagem e o contêiner em execução

Contêineres devem ser **imutáveis**: o que executa deve ser igual à imagem. Alterações na camada gravável indicam correção manual indevida ou comprometimento.

| Verificação | Descrição |
|---|---|
| `docker diff` | Lista arquivos adicionados, alterados e removidos em relação à imagem |
| Sistema de arquivos somente leitura | Impede alterações; as tentativas geram erros e sinais |
| Comparação de resumos | Confirmar que o resumo da imagem em execução é o aprovado e assinado |
| Detecção em execução | Alertas de gravação de executáveis e de alterações em diretórios críticos (pasta 18) |
| Reimplantação periódica | Substituir contêineres regularmente por imagens conhecidas |

```bash
# Alterações na camada gravável de um contêiner (A = adicionado, C = alterado, D = removido) — somente leitura
docker diff nome-do-conteiner

# Resumo da imagem em uso pelo contêiner, para comparar com o resumo aprovado e assinado — somente leitura
docker inspect --format '{{.Name}} imagem={{.Image}} config={{.Config.Image}}' nome-do-conteiner
```

## 5. Testes de segurança de contêineres

| Teste | Objetivo | Cuidados |
|---|---|---|
| Teste de intrusão de aplicações em contêineres | Verificar o que um atacante alcança a partir de uma falha de aplicação (privilégios, rede, segredos e acesso ao host) | Autorização, escopo e regras (pasta 16, arquivos 2 e 4) |
| Verificação de escape em laboratório | Confirmar, em um ambiente isolado e descartável, que as configurações impedem escapes conhecidos de configuração (por exemplo, a ausência de modo privilegiado e de montagens perigosas) | **Somente laboratório**; sem instruções de exploração; foco em verificar a configuração |
| Equipe roxa para contêineres | Validar as detecções de execução (shell em contêiner, mineração e acesso a metadados) | Pasta 16, arquivo 5; pasta 18, arquivo 3 |
| Testes da cadeia de suprimentos | Tentar implantar uma imagem não assinada ou de registro não aprovado e confirmar que a admissão nega | Em homologação |
| Exercícios de mesa | Cenários de contêiner comprometido e de segredo exposto em imagem | Pasta 22 |
| Reteste | Verificar correções de achados críticos e altos | Pasta 16, arquivo 7 |

## 6. Mapeamento a normas

| Requisito ou norma | Controles de contêineres relacionados |
|---|---|
| NIST SP 800-190 | Todos os arquivos desta pasta, por área de risco (imagens, registros, orquestrador, contêineres e host) |
| CIS Docker Benchmark | Configuração do host, do daemon, das imagens e da execução (arquivos 2, 4 e 5) |
| PCI DSS v4.0.1 e o suplemento do PCI SSC sobre contêineres e orquestração | Segmentação, gestão de vulnerabilidades, controle de acesso, registros e proteção de dados em ambientes de contêineres |
| ISO/IEC 27001:2022 (Anexo A) | 8.9, 8.19, 8.20 a 8.22, 8.25 a 8.29 |
| LGPD (art. 46) e normas setoriais | Medidas técnicas de segurança proporcionais ao risco |
| CSA CCM v4 | IVS, TVM e AIS |

## 7. Evidências para auditorias

| Evidência | Origem |
|---|---|
| Resultados do CIS Docker Benchmark e de ferramentas de imagem | Execuções periódicas com data e escopo |
| Políticas como código e resultados de verificação no pipeline | Repositório e relatórios de pipeline |
| Inventário de imagens com assinatura, SBOM, varredura e idade | Registros e plataforma de segurança |
| Configuração de registros (imutabilidade, acesso e varredura) | Verificações de leitura e exportações |
| Políticas de admissão e relatórios de violações | Orquestrador |
| Relatórios de testes de intrusão e de equipe roxa | Pasta 16 |
| Registros de exceções e de aceitações de risco | Registro único (pasta 04) |
| Registros de incidentes e lições | Pasta 22 |

## 8. Análise de resultados com DuckDB

`inventario_imagens.csv` (fictício):

```
imagem,equipe,ambiente,data_build,assinada,sbom,criticas_corrigiveis,usuario_administrador
extratos/api:4.2,Pagamentos,producao,2026-11-20,sim,sim,0,nao
extratos/relatorios:2.1,Dados,producao,2026-08-05,nao,nao,3,sim
portal/web:7.0,Portal,producao,2026-11-10,sim,sim,1,nao
legado/conciliacao:1.0,Operacoes,producao,2026-03-02,nao,nao,6,sim
```

```sql
-- Imagens em produção fora do padrão: idade acima de 30 dias, sem assinatura, sem SBOM, com críticas corrigíveis ou executando como administrador
-- Data de referência: 2026-11-27 (use os limites da sua política)
SELECT imagem, equipe,
       date_diff('day', CAST(data_build AS DATE), DATE '2026-11-27') AS idade_dias,
       CASE WHEN date_diff('day', CAST(data_build AS DATE), DATE '2026-11-27') > 30 THEN 'idade acima do limite' END AS alerta_idade,
       CASE WHEN assinada = 'nao' THEN 'sem assinatura' END AS alerta_assinatura,
       CASE WHEN sbom = 'nao' THEN 'sem SBOM' END AS alerta_sbom,
       CASE WHEN criticas_corrigiveis > 0 THEN 'criticas corrigiveis: ' || criticas_corrigiveis END AS alerta_vuln,
       CASE WHEN usuario_administrador = 'sim' THEN 'executa como administrador' END AS alerta_usuario
FROM read_csv_auto('inventario_imagens.csv')
WHERE ambiente = 'producao'
  AND (date_diff('day', CAST(data_build AS DATE), DATE '2026-11-27') > 30
       OR assinada = 'nao' OR sbom = 'nao' OR criticas_corrigiveis > 0 OR usuario_administrador = 'sim')
ORDER BY idade_dias DESC;
```

## 9. Exemplo prático: auditoria de segurança de contêineres

| Etapa | Resultado |
|---|---|
| Escopo | 48 hosts com Docker, 340 imagens e 2 registros |
| CIS Docker Benchmark | Pontuação média de 64% de itens aprovados; falhas frequentes: daemon sem registros centralizados, grupo `docker` amplo e `icc` habilitado |
| Imagens | 41% de bases públicas sem verificação; 63% como administrador; 9 com segredos em camadas |
| Dockerfiles | 58% sem `USER`; 22% com `latest` (verificação por política como código) |
| Execução | 11 contêineres privilegiados e 4 com o socket montado |
| Ações | Correção dos hosts por imagem padrão e por gestão de configuração; política de Dockerfile no pipeline; admissão e política de execução; rotação de segredos expostos |
| Reteste (90 dias) | Pontuação de 64% para 93%; 0 privilegiados; 0 sockets montados; 0 segredos em camadas novas |
| Evidências | Relatórios do benchmark, resultados do pipeline, inventário de imagens e registros de exceções arquivados para a auditoria | |

## 10. Casos de uso corporativos

- Auditorias periódicas de hosts e de imagens com o CIS Docker Benchmark, integradas ao registro de achados.
- Biblioteca de políticas como código para Dockerfiles, imagens e manifestos.
- Dossiê de evidências de segurança de contêineres para clientes e reguladores.

## 11. Normas e frameworks relevantes

- CIS Docker Benchmark; NIST SP 800-190; PCI SSC, Information Supplement: Guidance for Containers and Container Orchestration Tools
- NIST SP 800-53A Rev. 5 (avaliação de controles); ISO/IEC 27007:2020; ISO/IEC 27002:2022 (5.35 e 5.36)
- Open Policy Agent e Conftest; Hadolint; Docker Bench for Security; Trivy e Dockle

## 12. Checklist operacional: testes, auditoria e conformidade

- [ ] CIS Docker Benchmark executado periodicamente em hosts e em daemons, com tratamento dos desvios e exceções justificadas
- [ ] Hadolint, Trivy, Dockle e política como código aplicados a Dockerfiles e imagens no pipeline
- [ ] Verificação de deriva entre imagens e contêineres em execução; sistema de arquivos somente leitura
- [ ] Testes de intrusão, de equipe roxa e da cadeia de suprimentos para contêineres, com autorização e em ambientes adequados
- [ ] Mapeamento dos controles a normas e requisitos aplicáveis
- [ ] Inventário de imagens com assinatura, SBOM, varredura e idade, e análise periódica
- [ ] Evidências arquivadas com data e escopo; exceções e aceitações registradas
- [ ] Reteste de achados críticos e altos
- [ ] Revisão semestral do programa de testes

## 13. Referências

- CIS. CIS Docker Benchmark; Docker Bench for Security (github.com/docker/docker-bench-security).
- Open Policy Agent (openpolicyagent.org) e Conftest (conftest.dev).
- PCI Security Standards Council. Information Supplement: Guidance for Containers and Container Orchestration Tools. 2022.
- Ross, R. et al. NIST SP 800-53A Rev. 5. 2022.
- Pastas 16, 18 e 20 deste repositório.
