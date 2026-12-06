# Roadmap — LT WorldStudio

Este roadmap acompanha a fonte e os JARs da versão 1.6.0-alpha. Os itens estão separados por implementação e validação para indicar com clareza o que já existe no código e o que ainda precisa de trabalho.

## Implementado na 1.6.0-alpha

- Regiões reivindicadas por jogadores, dono por UUID, membros e regras separadas para dono, membro e visitante.
- Cotas de quantidade, volume e membros; recusa de sobreposição com regiões de jogadores e da staff.
- Migração preservando regiões administrativas antigas, arquivos inválidos e cópias de segurança.
- Painel e perfis de mundos, ferramentas de construção e Biblioteca de Builds .lws.
- Integração opcional de snapshots com LTSkyWars; .schem via WorldEdit continua exclusivo e opcional na Advanced.

## Próximas melhorias planejadas

- Criar proteção simplificada de áreas de construção sem exigir configuração manual de uma reivindicação para cada área.
- Definir escopo e precedência explícitos para regras globais, regras por mundo e regras de região.
- Disponibilizar API/evento público e seguro para consultar proteção em integrações opcionais, incluindo LTMinas.
- Evoluir as ferramentas de construção com pincéis, pré-visualizações e histórico auditável com redo.
- Explorar colaboração entre construtores, automações por evento e ferramentas de terreno, biomas, vegetação, estradas, curvas e modelos paramétricos.

## Validação ainda pendente

- Iniciar Standard e Advanced em um Paper 26.3 descartável após a 1.6.0-alpha.
- Exercitar com jogador conectado a GUI, cliques e permissões de região, /mundos setspawn e o filtro de animais.
- Repetir os testes após corrigir eventuais diferenças de comportamento encontradas no servidor Paper.

Nenhum teste desta versão foi feito no servidor FullPvP/PVP. Use um servidor descartável e backups ao validar mudanças de mundos ou regiões.
