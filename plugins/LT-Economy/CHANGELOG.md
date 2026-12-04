# Histórico de alterações

## 0.4.2-SNAPSHOT — base segura de persistência

- `balances.yml` registra um diário idempotente das mutações de saldo no mesmo snapshot da carteira comum.
- `livro-financeiro-v1.csv` atua como projeção append-only, com identificadores estáveis e reconciliação na inicialização.
- `/extrato` usa o livro canônico e recorre ao `transacoes.csv` legado somente quando o livro ainda não existe.
- Backups de `balances.yml` e `premium.yml` são gravados em arquivo temporário, validados e substituídos atomicamente.
- `/economia resumo`, `/economia auditoria` e `/economia diagnostico` mostram pendências de projeção.
- `EconomiaAPI` não teve sua assinatura alterada; Vault, PlaceholderAPI e LTClans continuam opcionais.
- Esta Snapshot não foi homologada em servidor Paper real e não teve a suíte Maven repetida nesta publicação.
