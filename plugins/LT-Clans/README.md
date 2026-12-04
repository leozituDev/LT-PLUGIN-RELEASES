<div align="center">

![LT Clans Free](../../assets/banners/lt-clans-free.svg)

# LT Clans Free

**Plugin gratuito de clãs para servidores Minecraft**

[![Versão](https://img.shields.io/badge/vers%C3%A3o-0.9.0--alpha-7c3aed)](0.9.0-alpha/)
![Status](https://img.shields.io/badge/status-pr%C3%A9--lan%C3%A7amento-orange)
![Edição](https://img.shields.io/badge/edi%C3%A7%C3%A3o-Free-22c55e)

**[⬇ Baixar JAR](https://github.com/leozituDev/LT-PLUGIN-RELEASES/raw/refs/heads/main/plugins/LT-Clans/0.9.0-alpha/LTClans-Free-0.9.0-alpha.jar)** · **[SHA-256](0.9.0-alpha/SHA256SUMS.txt)** · **[Histórico](CHANGELOG.md)** · **[Reportar problema](../../issues/new/choose)**

</div>

---

## Sobre

O LT Clans Free permite criar e administrar clãs em um servidor Minecraft. A versão 0.9.0-alpha adiciona um histórico paginado e missões diárias/semanais com progresso compartilhado pelo clã.

> **Pré-lançamento Alpha:** pode conter erros e mudanças. Faça backup da pasta `plugins/LTClans` antes de atualizar. A GUI, as permissões e a persistência ainda precisam de homologação manual no Paper.

## Informações

| Item | Valor |
| --- | --- |
| Versão | `0.9.0-alpha` |
| Edição | Free |
| Nome interno | `LTClans` |
| API declarada | `26.3` |
| Comando | `/clan` (atalhos `/cla`, `/clas`) |
| Permissões principais | `ltclans.jogar`, `ltclans.admin` |

A Free é autocontida e não exige LTClans Pro, Vault ou LTEconomy. Instale apenas um JAR do LTClans por servidor; Free e Pro usam o mesmo nome de plugin e não podem coexistir.

## Histórico do clã

- `/clan historico [página]` abre o histórico do seu clã; o menu **Atividades do clã** também dá acesso à lista paginada.
- Quem tem `ltclans.admin` pode consultar outro clã com `/clan historico <clã|tag> [página]`.
- São registrados criação, entrada/aceite, saída, expulsão, transferência de liderança e alterações dos cargos básicos.
- O padrão mantém até 100 registros por clã e remove registros com mais de 90 dias.

## Missões

- `/clan missoes` abre os objetivos e o progresso compartilhado do clã.
- Membro ativo conta quando entra no servidor naquele dia. Os exemplos pedem 2 membros ativos por dia, 1 membro aceito por semana e 10 mensagens no chat por dia. A semana começa na segunda-feira, no fuso do servidor.
- Mensagens contam até 5 por membro/dia por padrão. Metas, limites e recompensas são configuráveis.
- O líder resgata cada recompensa concluída uma vez por ciclo. Configure comandos confiáveis do console em `plugins/LTClans/missoes.yml`; os exemplos vêm sem recompensas. Placeholders permitidos: `%clan%`, `%tag%` e `%lider%`.
- O histórico e o progresso ficam em `historico.yml` e `missoes-progresso.yml`. Os arquivos antigos do clã mantêm seus formatos.

## Instalação

1. Faça backup da pasta `plugins/LTClans`.
2. Baixe o [JAR Free 0.9.0-alpha](https://github.com/leozituDev/LT-PLUGIN-RELEASES/raw/refs/heads/main/plugins/LT-Clans/0.9.0-alpha/LTClans-Free-0.9.0-alpha.jar).
3. Coloque o arquivo em `plugins/` e inicie o servidor.
4. Consulte `/clan ajuda`, confira o console e homologue os menus e permissões antes de usar em produção.

## English

LT Clans Free is a Minecraft server clan plugin. Version `0.9.0-alpha` adds paginated clan history and shared daily/weekly clan missions. Members can use `/clan historico [page]` and `/clan missoes`; admins with `ltclans.admin` can inspect another clan with `/clan historico <clan|tag> [page]`. The leader claims a configured reward once per cycle. Mission definitions and optional console rewards are configured in `plugins/LTClans/missoes.yml`; the sample missions have no reward commands. This is an Alpha pre-release: back up server data and manually validate menus, permissions and persistence on Paper before production use.

**[Download JAR](https://github.com/leozituDev/LT-PLUGIN-RELEASES/raw/refs/heads/main/plugins/LT-Clans/0.9.0-alpha/LTClans-Free-0.9.0-alpha.jar)** · **[SHA-256](0.9.0-alpha/SHA256SUMS.txt)** · **[Changelog](CHANGELOG.md)**
