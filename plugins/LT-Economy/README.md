# LT Economy Free — 0.4.2-SNAPSHOT

Plugin de economia gratuito para Paper, em pré-lançamento Snapshot. A carteira interna opcional `PREMIUM` é uma moeda do jogo; ela não é uma edição comercial do plugin.

## Estado desta versão

- Alvo declarado: Paper 26.3 build 227 e Java 25.
- Vault, PlaceholderAPI e LTClans são integrações opcionais. Os recursos de cofres vinculados a clãs precisam do LTClans.
- O JAR foi conferido com a fonte local 0.4.2-SNAPSHOT. O `main` público de `leozituDev/Plug-ins-Independentes` ainda está na 0.4.1-SNAPSHOT; a fonte 0.4.2 não foi sincronizada a esse branch.
- A homologação em um servidor Paper real continua pendente. Maven não está instalado neste ambiente e os testes do projeto não foram repetidos nesta publicação.

Use uma cópia descartável do servidor, faça backup dos dados e confira todos os módulos antes de considerar uma atualização. Não migre saldos importantes com esta Snapshot.

## Recursos

- Carteira por UUID, consulta de saldo, transferências e administração.
- Ranking `/baltop` e extrato paginado com filtros.
- Banco individual, loja com caixa de entregas e mercado entre jogadores.
- Cofres com governança de clã quando LTClans está instalado.
- `EconomiaAPI`, `EconomiaRankingAPI` e `LojaEconomiaAPI` via `ServicesManager`.
- Diário idempotente de operações, livro financeiro append-only, reconciliação e backups validados.

## Instalação de teste

1. Desligue uma cópia de teste do Paper e faça backup de `plugins/LTEconomy`.
2. Coloque `LTEconomy-0.4.2-SNAPSHOT.jar` em `plugins/`, mantendo somente um JAR do LTEconomy.
3. Inicie o servidor de teste e revise o console antes de habilitar os módulos.
4. Valide `/saldo`, `/pagar`, `/economia diagnostico` e os recursos usados no servidor.

## Integridade

SHA-256: `0620fcb4d7ed4f22579631e94ebcc2db511f195db6f36fc39d364f321fdc2a6a`

O artefato tem 182.070 bytes. Compare o hash do arquivo baixado com este valor antes de instalar.

## Comandos principais

`/saldo`, `/pagar`, `/baltop`, `/extrato`, `/banco`, `/loja`, `/mercado`, `/cofre` e `/economia`.
