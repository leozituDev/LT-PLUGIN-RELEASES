# Histórico — LT WorldStudio

## 1.6.0-alpha — 06/12/2026

### Adicionado
- Reivindicações de região com dono por UUID, membros e permissões separadas para membros e visitantes.
- Cotas configuráveis e bloqueio de sobreposição com regiões existentes.
- Comandos para reivindicar, listar, consultar, gerenciar membros, ajustar acesso, transferir e abandonar regiões.

### Alterado
- Migração segura para o schema 3; regiões antigas permanecem administradas pela staff e sem dono inferido.
- Standard e Advanced recebem os mesmos recursos de regiões; WorldEdit continua opcional apenas na Advanced para recursos .schem.
- Reivindicações de jogadores ficam desativadas por padrão e precisam de mundos permitidos explicitamente configurados.

### Validação
- 274 testes passaram; dois testes de links simbólicos foram ignorados pelas limitações do Windows.
- Standard e Advanced compilaram e a validação de artefatos conferiu metadados e hashes.
- Inicialização no Paper 26.3 e testes interativos com jogador ainda estão pendentes.
- SHA-256 dos dois JARs e do ZIP da fonte: [1.6.0-alpha/SHA256SUMS.txt](1.6.0-alpha/SHA256SUMS.txt).

## 1.4.3-alpha — 26/11/2026

- Prioriza dimensão Paper válida ao carregar mundo quando há pasta legada homônima.
- Protege a pasta legada durante o carregamento e recupera o nome original após interrupções.
- Recusa candidatos inválidos/duplicados sem sobrescrever os diretórios existentes.
- Inclui os recursos Standard da Biblioteca de Builds e regras de regiões.
- SHA-256 disponível em [1.4.3-alpha/SHA256SUMS.txt](1.4.3-alpha/SHA256SUMS.txt).
