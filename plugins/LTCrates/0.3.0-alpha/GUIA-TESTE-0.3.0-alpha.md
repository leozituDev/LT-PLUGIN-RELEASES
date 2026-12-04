# Guia de verificação — LT Crates 0.3.0-alpha

Use um servidor Paper descartável com uma cópia do `caixas.yml` de teste. Não substitua JAR no servidor de produção.

## Permissões

1. Um jogador sem `ltcrates.editor` executa `/ltcrates editor teste`; confirme a recusa.
2. Um staff com `ltcrates.editor`, mas sem `ltcrates.publicar`, cria e altera o rascunho.
3. O staff sem permissão de publicação tenta confirmar; confirme que a caixa ativa não mudou.
4. Um staff com `ltcrates.publicar`, mas sem `ltcrates.editor`, consulta o rascunho em modo somente leitura e publica pela confirmação.
5. Conceda `ltcrates.publicar` ao editor, valide e confirme a publicação.

## Rascunho e inventário

1. Abra `/ltcrates editor basica` e confirme que a versão publicada não muda.
2. Escolha uma categoria e clique em um item com nome, lore e encantamento no inventário do jogador.
3. Confirme que o item original permaneceu no mesmo lugar e que a cópia aparece no editor.
4. Ajuste quantidade, peso e categoria; confirme que o progresso da categoria não altera o peso.
5. Feche o menu, reinicie o servidor descartável e reabra o rascunho.

## Publicação e concorrência

1. Configure metas que correspondem às recompensas; valide e publique pela confirmação da GUI.
2. Tente publicar com categoria incompleta, peso inválido ou sem recompensa; a confirmação deve ficar bloqueada e explicar o erro.
3. Com um rascunho existente, altere recompensas em `caixas.yml` e tente publicar. Deve aparecer conflito e o rascunho deve continuar salvo.
4. Revise o rascunho e execute `/ltcrates editor atualizar-base <tipo> confirmar`; confirme que a próxima publicação substitui somente a lista de recompensas.
5. Simule falta de permissão de escrita em cópia descartável; a publicação deve falhar sem apagar o rascunho ou corromper `caixas.yml`.
6. Use um tipo com recompensa só de comandos; o editor deve abrir, preservar os comandos e permitir publicar sem exigir ItemStack.
7. Em cópia descartável, corrompa `rascunhos.yml` mantendo um `.bak` válido; ao iniciar, confirme que o backup foi restaurado e o arquivo corrompido foi preservado com sufixo `.corrompido`.
8. Corrompa `rascunhos.yml` sem backup válido; confirme que o editor bloqueia gravações e não substitui o arquivo.
9. Apague `rascunhos.yml` mantendo um `.bak` válido; ao iniciar, confirme que o conteúdo foi restaurado e que o hash do backup não mudou.
10. Tente publicar recompensa com `comandos: [""]` e sem item válido; a validação deve rejeitá-la.
11. Faça uma cópia descartável de recompensa com `item-stack` inválido e `material`/`quantidade` válidos; o editor deve abrir usando os campos legados e salvar um ItemStack serializado novo no rascunho.

## Compatibilidade

1. Abra caixa antiga sem `item-stack` e confira que a recompensa continua igual.
2. Publique um ItemStack com metadados e reinicie o servidor descartável; confirme que nome, lore, encantamentos, atributos e modelo serializáveis persistem.
3. Confira que caixas físicas, chaves, manutenção, visibilidade e progresso da 0.2.0 continuam disponíveis.
4. Confira `plugins/LTCrates/rascunhos.yml`, `caixas.yml.bak`, auditoria e versão no `plugin.yml` do JAR.
5. Abra a prévia pública de um tipo que contém apenas uma recompensa por comando; deve aparecer um bloco de comando com nome amigável, sem revelar o comando executado.
