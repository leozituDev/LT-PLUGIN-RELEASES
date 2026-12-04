<div align="center">

# LT Crates Free

**Caixas físicas configuráveis para servidores Minecraft · LT Plugins**

[![Versão](https://img.shields.io/badge/vers%C3%A3o-0.3.0--alpha-7c3aed)](0.3.0-alpha/)
![Status](https://img.shields.io/badge/status-pr%C3%A9--lan%C3%A7amento-orange)
![Edição](https://img.shields.io/badge/edi%C3%A7%C3%A3o-Free-22c55e)

**[⬇ Baixar JAR](https://github.com/leozituDev/LT-PLUGIN-RELEASES/raw/refs/heads/main/plugins/LTCrates/0.3.0-alpha/LTCrates-0.3.0-alpha.jar)** · **[SHA-256](0.3.0-alpha/SHA256SUMS.txt)** · **[Notas da versão](CHANGELOG.md)** · **[Guia de teste](0.3.0-alpha/GUIA-TESTE-0.3.0-alpha.md)**

</div>

> **Pré-lançamento Alpha:** faça backup antes de atualizar. A compilação e verificações de persistência foram feitas em Paper descartável; a prévia GUI ainda não foi conferida visualmente com um cliente Minecraft.

---
Plugin independente da LT Plugins para caixas físicas configuráveis. O idioma padrão é português brasileiro. O plugin não exige outros plugins LT.

## Alpha 0.3.0

- Editor GUI de recompensas com rascunhos separados das caixas ativas.
- Cópia de item do inventário sem consumir o item original, preservando os metadados serializáveis pela Paper API.
- Categorias personalizáveis com metas de quantidade e progresso separado dos pesos.
- Ajuste de quantidade e peso, troca de categoria e remoção com confirmação.
- Publicação explícita por permissão separada, após validação e confirmação em outra tela.
- Detecção de alteração concorrente nas recompensas; o rascunho fica preservado para revisão.
- Formato legado de caixas.yml continua aceito; alterações publicadas recebem o ItemStack serializado e mantêm campos antigos.
- Recompensas que executam somente comandos continuam compatíveis e podem ser revistas sem um ItemStack.
- Se rascunhos.yml estiver inválido ou ausente, o editor tenta recuperar um backup válido; sem backup válido, bloqueia gravações.

## Comandos

- `/ltcrates ajuda` — comandos principais.
- `/ltcrates editor` — ajuda do editor.
- `/ltcrates editor <tipo>` — abre um rascunho existente ou cria uma cópia do tipo publicado.
- `/ltcrates editor criar <tipo> [modelo]` — cria um novo rascunho vazio ou baseado em outro tipo.
- `/ltcrates editor listar` — lista rascunhos ainda não publicados.
- `/ltcrates editor publicar <tipo>` — abre a tela de validação e confirmação.
- `/ltcrates editor categoria <tipo> adicionar <id> <meta> [nome]` — cria categoria; meta zero não define quantidade esperada.
- `/ltcrates editor categoria <tipo> meta <id> <quantidade>` — altera a meta da categoria.
- `/ltcrates editor categoria <tipo> remover <id> confirmar` — remove categoria sem recompensas associadas.
- `/ltcrates editor atualizar-base <tipo> confirmar` — reconhece uma edição concorrente; a publicação substituirá a lista atual de recompensas.
- `/ltcrates editor descartar <tipo> confirmar` — descarta o rascunho.

No editor, clique em uma recompensa para alterar peso, quantidade, categoria ou removê-la. Para adicionar uma recompensa, abra Categorias, escolha a categoria ativa e clique com o botão esquerdo em um item do seu inventário.

Para publicar, a staff precisa abrir a confirmação e escolher **Confirmar publicação**. Se a tela listar erros, corrija o rascunho primeiro. As metas de categoria maiores que zero precisam corresponder ao total de itens daquela categoria. Pesos devem ser positivos.

## Permissões

- `ltcrates.abrir` e `ltcrates.ver` — abrir ou visualizar caixas publicadas.
- `ltcrates.editor` — criar, alterar e descartar rascunhos. Padrão: OP.
- `ltcrates.publicar` — consultar rascunhos e publicar os validados. Sem `ltcrates.editor`, o acesso fica somente leitura. Padrão: OP.
- `ltcrates.admin` — acesso administrativo existente; herda `ltcrates.editor` e `ltcrates.publicar`.

Permissões são independentes dos nomes de cargos. O dono do servidor pode atribuí-las aos grupos que quiser.

## Arquivos de dados

- `caixas.yml` contém apenas tipos ativos, usados por jogadores.
- `rascunhos.yml` contém definições em edição. Rascunhos não podem ser abertos em caixas físicas.
- `instancias.yml`, `jogadores.yml` e `manutencoes.yml` mantêm os dados existentes da 0.2.0.
- Antes de salvar mudanças, o plugin cria cópia `.bak` e grava por arquivo temporário; uma falha mantém a versão anterior.

Tipos antigos continuam usando `material`, `quantidade`, `nome`, `peso` e `comandos`. Recompensas que só executam comandos continuam válidas. A publicação adiciona o ItemStack serializado para guardar meta, encantamentos, atributos, modelo e dados que a API consiga serializar. Recompensas antigas sem esse campo continuam funcionando.

## Limites desta versão

O editor manual de pesos faz parte da 0.3.0-alpha. O modo assistido de pesos, condições, limites por jogador, duplicação controlada, caixas de risco e animações ficam para etapas posteriores. O YAML continua disponível para configuração avançada.

## Build

Use Java 25 e Paper API 26.3. Com Maven instalado, execute `mvn package`. No ambiente Windows local, também é possível executar `./compilar.ps1`; use `-PaperApiPath` e `-LibrariesPath` para informar as dependências quando elas não estiverem na pasta de teste configurada. O JAR de entrega é versionado em `Plugins Atualizados/LTCrates/0.3.0-alpha/LTCrates-0.3.0-alpha.jar`.

## English

LT Crates Free is an independent Paper plugin for configurable physical crates. Version 0.3.0-alpha adds an in-game reward editor with drafts, categories, item copying, validation and explicit publication. It keeps existing crate files compatible. This is an Alpha pre-release; back up server data and manually verify the GUI before production use.
