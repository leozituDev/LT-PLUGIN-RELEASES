# Histórico de alterações — LT Crates

## 0.3.0-alpha

- Adicionado editor GUI de recompensas em rascunhos, separados das caixas ativas.
- Adicionada cópia de itens pelo inventário, com metadados serializados e item original preservado.
- Adicionadas categorias, metas de quantidade, progresso visual e ajuste manual de peso/quantidade.
- Adicionada publicação com permissões granulares, validação, confirmação e auditoria.
- Adicionada detecção de mudanças concorrentes e gravação temporária com backup antes de publicar.
- Preservadas recompensas legadas executadas somente por comandos.
- Adicionada recuperação segura de rascunhos a partir de backup; arquivo inválido sem backup deixa o editor bloqueado.
- Mantida a leitura das recompensas antigas de `caixas.yml`.

## 0.2.0-alpha

- Adicionado painel administrativo no jogo para consultar instâncias e tipos.
- O painel permite alternar o modo de interação, manutenção e visibilidade da instância.
- Remoção pelo painel pede confirmação e mantém o progresso dos jogadores.
- Adicionada ferramenta para selecionar dois pontos e gravar/liberar regiões bloqueadas.
- Regiões novas persistem em `config.yml`; regiões antigas sem identificador continuam preservadas.
- Adicionada visibilidade pública/privada e controle individual de jogadores online.
- Administradores podem continuar vendo caixas privadas; ações administrativas são registradas no log.
- Comandos e mensagens da atualização em português brasileiro.

## 0.1.0-alpha

- Primeira versão Alpha com caixas físicas, chaves, recompensas, progresso, manutenção, hologramas, auditoria e backups locais.
