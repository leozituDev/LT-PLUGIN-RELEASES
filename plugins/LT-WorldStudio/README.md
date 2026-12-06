<div align="center">

![LT WorldStudio Standard](../../assets/banners/lt-worldstudio-standard.svg)

# LT WorldStudio

**Ferramentas próprias para mundos, construção, regiões e portais**

[![Versão](https://img.shields.io/badge/vers%C3%A3o-1.6.0--alpha-167b91)](1.6.0-alpha/)
![Status](https://img.shields.io/badge/status-pr%C3%A9--lan%C3%A7amento-orange)
![Edições](https://img.shields.io/badge/edi%C3%A7%C3%B5es-Standard%20%7C%20Advanced-167b91)

**[⬇ Standard](https://github.com/leozituDev/LT-PLUGIN-RELEASES/raw/refs/heads/main/plugins/LT-WorldStudio/1.6.0-alpha/LTWorldStudio-Standard-1.6.0-alpha.jar)** · **[⬇ Advanced](https://github.com/leozituDev/LT-PLUGIN-RELEASES/raw/refs/heads/main/plugins/LT-WorldStudio/1.6.0-alpha/LTWorldStudio-Advanced-1.6.0-alpha.jar)** · **[Fonte](1.6.0-alpha/LTWorldStudio-Source-1.6.0-alpha.zip)** · **[SHA-256](1.6.0-alpha/SHA256SUMS.txt)** · **[Histórico](CHANGELOG.md)** · **[Roadmap](ROADMAP.md)** · **[Reportar problema](../../issues/new/choose)**

</div>

---

## Sobre

O LT WorldStudio reúne comandos para mundos, construção, regiões e portais. A versão 1.6.0-alpha acrescenta reivindicações de regiões para jogadores, com dono, membros, permissões separadas, cotas e prevenção de sobreposição. Também inclui painel e perfis de mundos, ferramentas de construção e integração opcional de snapshots com LTSkyWars.

> **Pré-lançamento Alpha:** compatibilidade declarada com Paper 26.3 build 227 e Java 25. A validação automatizada e a compilação passaram; ainda falta validar a inicialização no Paper e os fluxos interativos com jogador. Faça backup dos mundos e dos dados do plugin e use primeiro um servidor descartável.

## Informações

| Item | Valor |
| --- | --- |
| Versão | 1.6.0-alpha |
| Edições | Standard e Advanced |
| Nome interno | LTWorldStudio |
| API declarada | Paper 26.3 |
| Java | 25 |
| Comandos principais | /mundos, /construir, /regiao, /portal, /lobby |
| Dependências obrigatórias | Nenhuma |
| Dependência opcional | WorldEdit na Advanced para recursos .schem |

A Standard inclui os recursos próprios de mundos, construção, regiões e arquivos .lws. A Advanced inclui os recursos Standard, compartilhamento de builds e integração opcional com WorldEdit para arquivos .schem. **Instale apenas uma edição por servidor**, pois ambas usam o mesmo nome e diretório de dados.

## Instalação

1. Desligue o servidor e faça backup dos mundos e de plugins/LTWorldStudio.
2. Escolha e baixe [Standard](https://github.com/leozituDev/LT-PLUGIN-RELEASES/raw/refs/heads/main/plugins/LT-WorldStudio/1.6.0-alpha/LTWorldStudio-Standard-1.6.0-alpha.jar) ou [Advanced](https://github.com/leozituDev/LT-PLUGIN-RELEASES/raw/refs/heads/main/plugins/LT-WorldStudio/1.6.0-alpha/LTWorldStudio-Advanced-1.6.0-alpha.jar). Não instale os dois juntos.
3. Coloque o único JAR escolhido na pasta plugins/ e inicie o servidor de teste.
4. Antes de liberar reivindicações, configure reivindicacoes.habilitado como true e informe os mundos autorizados em reivindicacoes.mundos-permitidos. O padrão continua desativado.
5. Consulte /mundos ajuda, /construir ajuda e /ltworldstudio ajuda.

## Validação registrada para 1.6.0-alpha

- 274 testes passaram; dois testes de links simbólicos foram ignorados por limitações do Windows.
- Standard e Advanced compilaram. A validação de artefatos confirmou versões, identificadores de edição, classes, pacote de fonte e SHA-256.
- Não foi executada inicialização em Paper nem teste interativo com jogador nesta validação. Veja os itens pendentes no [roadmap](ROADMAP.md).

## English

LT WorldStudio provides standalone world, building, region and portal tools. Version 1.6.0-alpha adds player-owned region claims with members, separate access rules, quotas and overlap prevention. It also includes world profiles and an optional LTSkyWars snapshot integration.

Targets Paper 26.3 build 227 and Java 25. Standard has no required dependencies. Advanced adds optional WorldEdit support for .schem files. Install only one edition. Automated tests and builds passed, but Paper startup and interactive player flows still need validation. Back up world and plugin data and test on a disposable server first.

**[Download Standard](https://github.com/leozituDev/LT-PLUGIN-RELEASES/raw/refs/heads/main/plugins/LT-WorldStudio/1.6.0-alpha/LTWorldStudio-Standard-1.6.0-alpha.jar)** · **[Download Advanced](https://github.com/leozituDev/LT-PLUGIN-RELEASES/raw/refs/heads/main/plugins/LT-WorldStudio/1.6.0-alpha/LTWorldStudio-Advanced-1.6.0-alpha.jar)** · **[Source ZIP](1.6.0-alpha/LTWorldStudio-Source-1.6.0-alpha.zip)** · **[Changelog](CHANGELOG.md)** · **[Roadmap](ROADMAP.md)**
