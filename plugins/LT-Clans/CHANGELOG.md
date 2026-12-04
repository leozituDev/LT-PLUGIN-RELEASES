# Histórico — LT Clans Free

## 0.9.0-alpha — 03/12/2026

- Novo painel **Atividades do clã** com histórico paginado e missões diárias/semanais.
- Histórico de criação, entrada/aceite, saída, expulsão, transferência de liderança e mudanças dos cargos básicos.
- Administradores com `ltclans.admin` podem consultar o histórico de outro clã por nome/tag.
- Missões compartilhadas para membros únicos ativos, membros aceitos e mensagens de clã; o líder resgata uma vez por ciclo.
- Definições e comandos de recompensa opcionais em `missoes.yml`; somente `%clan%`, `%tag%` e `%lider%` são permitidos. Os exemplos não executam recompensas por padrão.
- Estado salvo separadamente em `historico.yml` e `missoes-progresso.yml`; os arquivos antigos mantêm seus formatos.
- Build e suítes automatizadas passaram; a revisão independente não encontrou bugs relevantes. Homologação manual da GUI, permissões e persistência em Paper ainda pendente.
- JAR Free com versão `0.9.0-alpha`, API `26.3`, conferido no descritor.
- SHA-256 disponível em [`0.9.0-alpha/SHA256SUMS.txt`](0.9.0-alpha/SHA256SUMS.txt).

## 0.8.1-alpha — 03/12/2026

- JAR Free com versão `0.8.1-alpha`, conferida no descritor do arquivo.
- A conclusão de `/clan cargo` sugere apenas ações disponíveis para o jogador e, para o líder elegível, membros do próprio clã, inclusive offline.
- A busca de alvos ignora diferenças entre maiúsculas e minúsculas, exclui o líder e mantém os nomes ordenados.
- Não altera o formato dos dados. Suítes automatizadas passaram; validação manual em servidor Paper ainda pendente.
- SHA-256 disponível em [`0.8.1-alpha/SHA256SUMS.txt`](0.8.1-alpha/SHA256SUMS.txt).

## 0.8.0-alpha — 26/11/2026

- JAR Free com versão `0.8.0-alpha`, conferida no descritor do arquivo.
- Adiciona GUI pública de detalhes do clã com resumo e membros na mesma tela.
- Pré-lançamento Alpha. Faça backup dos dados antes de atualizar e valide no seu ambiente.
- SHA-256 disponível em [`0.8.0-alpha/SHA256SUMS.txt`](0.8.0-alpha/SHA256SUMS.txt).

## 0.2.0-alpha.3 — pré-lançamento anterior

A versão publicada anteriormente continua disponível na [release legada `LTPlugin`](../../releases/tag/LTPlugin).
