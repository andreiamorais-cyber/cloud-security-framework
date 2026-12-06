# Métricas de Identidade e Proteção de Dados

> **Objetivo pedagógico:** medir a segurança de **identidades** (autenticação, privilégios, credenciais e ciclo de vida) e de **dados** (exposição, criptografia, chaves, classificação e backups), com fórmulas, fontes, metas e consultas de exemplo.

## 1. Métricas de identidade

| ID | Métrica | Fórmula | Fonte | Meta típica |
|---|---|---|---|---|
| IDN-001 | Usuários com MFA | Usuários com MFA exigido e registrado ÷ usuários ativos | Provedor de identidade | 100% |
| IDN-002 | Administradores com MFA resistente a phishing | Administradores com chaves FIDO2 ou passkeys ÷ administradores | Provedor de identidade | 100% |
| IDN-003 | Atribuições privilegiadas **permanentes** | Contagem de funções privilegiadas sem elegibilidade temporária (Owner, Administrador, Proprietário) em produção | IAM, PIM, Identity Center | Zero |
| IDN-004 | Usuários locais da nuvem (fora da federação) | Usuários IAM locais ÷ identidades humanas | IAM e contas locais | Zero |
| IDN-005 | Credenciais de longa duração | Chaves de acesso, chaves de contas de serviço e segredos de aplicações sem expiração curta (contagem e idade máxima) | IAM, Entra ID, IAM do Google | Zero em produção |
| IDN-006 | Credenciais antigas ou sem uso | Credenciais com mais de 90 dias sem uso ou sem rotação | Relatórios de credenciais | Zero |
| IDN-007 | Conclusão de revisões de acesso | Revisões concluídas no prazo ÷ revisões agendadas | Ferramenta de governança de identidade | Acima de 95% |
| IDN-008 | Contas órfãs | Contas ativas de pessoas desligadas ou de contratos encerrados | RH e provedor de identidade | Zero |
| IDN-009 | Permissões não usadas | Permissões concedidas e não usadas em 90 dias ÷ permissões concedidas (por identidade privilegiada) | Access Analyzer, recomendadores | Decrescente |
| IDN-010 | Tempo para revogar o acesso no desligamento | Mediana de horas entre o desligamento e a revogação total | RH e identidade | Abaixo de 4 horas |
| IDN-011 | Contas de emergência testadas | Contas de emergência com teste e alerta validados no semestre ÷ total | Registro de testes | 100% |
| IDN-012 | Contas de carga com privilégio amplo | Identidades de carga com funções administrativas ou curingas ÷ total | IAM e análise de políticas | Decrescente |

**Interpretação:** IDN-003, IDN-005 e IDN-012 medem **superfície de ataque**; IDN-001 e IDN-002 medem **cobertura de controle**. Reporte também o universo (quantas identidades existem) para evitar percentuais enganosos.

## 2. Métricas de proteção de dados

| ID | Métrica | Fórmula | Fonte | Meta típica |
|---|---|---|---|---|
| DAT-001 | Recursos de dados expostos publicamente | Buckets, bancos, snapshots e imagens com acesso público ou externo não aprovado (contagem e %) | CSPM, Access Analyzer | Zero |
| DAT-002 | Dados restritos com exposição | Recursos classificados como restritos com exposição pública ou externa | CSPM e classificação | Zero |
| DAT-003 | Cobertura de criptografia em repouso | Recursos de dados criptografados ÷ total (e com chaves do cliente onde exigido) | CSPM | 100% |
| DAT-004 | Cobertura de TLS e de acesso privado | Serviços de dados acessados por rede privada e com TLS mínimo ÷ total | CSPM e políticas | Acima de 98% |
| DAT-005 | Chaves com rotação e dono | Chaves gerenciadas pelo cliente com rotação habilitada e dono ÷ total | KMS, Key Vault | 100% |
| DAT-006 | Eventos de risco em chaves | Agendamentos de exclusão e desabilitações não aprovados | Registros de auditoria | Zero |
| DAT-007 | Cobertura de classificação | Fontes de dados com perfil de sensibilidade ÷ fontes de dados | Macie, Purview e Sensitive Data Protection | Acima de 90% |
| DAT-008 | Segredos fora de cofre | Segredos detectados em código, imagens e configurações (contagem) | Varredura de segredos | Zero |
| DAT-009 | Backups imutáveis em conta de recuperação | Sistemas críticos com backup imutável e isolado ÷ sistemas críticos | Serviços de backup | 100% |
| DAT-010 | Sucesso de restauração | Restaurações testadas bem-sucedidas ÷ restaurações testadas, e dias desde o último teste | Registro de testes | 100% e abaixo de 90 dias |
| DAT-011 | Retenção e exclusão | Dados com política de retenção aplicada ÷ dados com requisito de retenção | Políticas de ciclo de vida | Crescente |
| DAT-012 | Incidentes de dados | Contagem por trimestre, por causa raiz e por classificação | Registro de incidentes | Tendência decrescente |

## 3. Análise em DuckDB (exemplo)

`credenciais.csv` (fictício):

```
identidade,tipo,provedor,privilegiada,criada_em,ultimo_uso,expira_em
ci-deploy,chave_de_acesso,aws,sim,2024-03-01,2026-11-20,
sa-api,chave_de_conta_de_servico,gcp,sim,2025-01-10,2026-05-02,
app-relatorios,segredo_de_aplicacao,azure,nao,2026-08-01,2026-11-25,2027-02-01
usuario-legado,chave_de_acesso,aws,nao,2023-06-10,2025-01-15,
```

```sql
-- Credenciais de longa duração (sem expiração) e idade, por provedor e privilégio
SELECT provedor, privilegiada, count(*) AS quantidade,
       max(date_diff('day', CAST(criada_em AS DATE), DATE '2026-11-30')) AS maior_idade_dias
FROM read_csv_auto('credenciais.csv')
WHERE expira_em IS NULL
GROUP BY provedor, privilegiada
ORDER BY privilegiada DESC, quantidade DESC;

-- Credenciais sem uso há mais de 90 dias (candidatas à remoção)
SELECT identidade, tipo, provedor, ultimo_uso,
       date_diff('day', CAST(ultimo_uso AS DATE), DATE '2026-11-30') AS dias_sem_uso
FROM read_csv_auto('credenciais.csv')
WHERE date_diff('day', CAST(ultimo_uso AS DATE), DATE '2026-11-30') > 90
ORDER BY dias_sem_uso DESC;
```

## 4. Exemplo prático: leitura dos indicadores

| Indicador | Valor | Leitura |
|---|---|---|
| IDN-001 | 99,2% (universo de 4.810 usuários) | Bom, mas 38 usuários sem MFA: priorizar por privilégio |
| IDN-003 | 11 permanentes em produção | Superfície de privilégio acima da meta; migrar para acesso temporário |
| IDN-005 | 17 chaves de longa duração, 5 privilegiadas | Prioridade: eliminar as 5 privilegiadas por federação |
| DAT-001 | 2 buckets expostos | Verificar classificação (DAT-002) e tratar em horas |
| DAT-010 | 100% de sucesso, último teste há 140 dias | Resultado bom, mas KRI em amarelo: agendar novo teste |
| Decisão | Plano de 30 dias: eliminar chaves privilegiadas, migrar as 11 atribuições permanentes e agendar o teste de restauração | |

## 5. Casos de uso corporativos

- Painel de identidade com cobertura de MFA, privilégios permanentes e credenciais de longa duração por provedor.
- KRIs de dados críticos expostos e de restauração para o comitê de riscos.
- Relatório trimestral de revisões de acesso e de desligamentos.

## 6. Normas e frameworks relevantes

- CIS Controls v8 (controles 3, 5, 6 e 11); NIST CSF 2.0 (PR.AA e PR.DS); ISO/IEC 27002:2022 (5.15 a 5.18, 8.2, 8.5, 8.13 e 8.24)
- NIST SP 800-53 Rev. 5 (AC, IA, SC e CP); NIST SP 800-63B
- LGPD (art. 46); PCI DSS v4.0.1 (requisitos 3, 7 e 8); pastas 06, 09, 10 e 24 a 26 deste repositório

## 7. Checklist operacional: identidade e dados

- [ ] Cobertura de MFA e de MFA resistente a phishing medida por universo de usuários
- [ ] Privilégios permanentes, credenciais de longa duração e contas de carga com privilégio amplo acompanhados
- [ ] Revisões de acesso, desligamentos e contas órfãs medidos
- [ ] Exposição de dados (inclusive restritos), criptografia, acesso privado e rotação de chaves medidos
- [ ] Cobertura de classificação e segredos fora de cofre acompanhados
- [ ] Backups imutáveis e testes de restauração com KRI de envelhecimento
- [ ] Revisão trimestral das metas e dos limiares

## 8. Referências

- CIS. CIS Controls v8.
- NIST. SP 800-53 Rev. 5; SP 800-63B; Cybersecurity Framework 2.0.
- Pastas 06, 09, 10 e 24 a 26 deste repositório.
