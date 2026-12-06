# LT Cosmetics — Downloads

Downloads oficiais do LTCosmetics e dos resource packs para Minecraft Java.

## Versão atual — 0.4.0-alpha

O resource pack adiciona os 18 modelos estáticos do catálogo: nove acessórios de cabeça e nove itens decorativos. O plugin oferece o pacote opcionalmente; jogadores que não aceitarem continuam vendo os modelos padrão.

- [Baixar LTCosmetics 0.4.0-alpha (JAR)](https://raw.githubusercontent.com/leozituDev/LT-PLUGIN-RELEASES/main/plugins/LT-Cosmetics/0.4.0-alpha/LTCosmetics-0.4.0-alpha.jar)
- [Baixar resource pack 26.3 (ZIP)](https://raw.githubusercontent.com/leozituDev/LT-PLUGIN-RELEASES/main/plugins/LT-Cosmetics/0.4.0-alpha/LTCosmetics-ResourcePack-26.3-0.4.0-alpha.zip)
- SHA-1 do resource pack: `b57e2b1f5cac3ec84c95878d2f601406e7ec4461`.
- SHA-256 do resource pack: `6ab1191c6166df6a7aefa233bb2a586b2c600075b95219f172bcbba9df7a74c2`.
- SHA-256 do JAR: `1137598d1277fb4c16c4bd9394208a02441e382a5df5a21fcb3169cec54cb816`.

Para servir o pacote pelo Paper, configure as propriedades abaixo e reinicie o servidor:

```properties
resource-pack=https://raw.githubusercontent.com/leozituDev/LT-PLUGIN-RELEASES/main/plugins/LT-Cosmetics/0.4.0-alpha/LTCosmetics-ResourcePack-26.3-0.4.0-alpha.zip
resource-pack-sha1=b57e2b1f5cac3ec84c95878d2f601406e7ec4461
require-resource-pack=false
```

O convite é opcional. Jogadores que recusarem o pacote não verão os modelos personalizados.

## Histórico — versão 0.3.3-alpha

Resource pack Java para os modelos 3D das espadas Angelical e Demoníaca do LTCosmetics 0.3.3-alpha.

## Download

[Baixar LTCosmetics-ResourcePack-26.3-0.3.3-alpha.zip](https://raw.githubusercontent.com/leozituDev/LT-PLUGIN-RELEASES/main/plugins/LT-Cosmetics/0.3.3-alpha/LTCosmetics-ResourcePack-26.3-0.3.3-alpha.zip)

- Compatibilidade do pacote: Minecraft Java 26.3.
- Compatibilidade do plugin correspondente: LTCosmetics 0.3.3-alpha.
- SHA-1: `374f08f163bfe48b37deecc15428837e6cd3294a`.
- SHA-256: `C7F70A7F2A64300749B5DEF860AD85D8434E7AF9E0557FADD0DCA74688D93CF5`.

## Instalação individual

Baixe o ZIP e adicione-o em **Opções → Pacotes de recursos** no Minecraft Java. Não extraia os arquivos do ZIP.

## Download automático no Paper

Adicione estas linhas ao `server.properties` e reinicie o servidor:

```properties
resource-pack=https://raw.githubusercontent.com/leozituDev/LT-PLUGIN-RELEASES/main/plugins/LT-Cosmetics/0.3.3-alpha/LTCosmetics-ResourcePack-26.3-0.3.3-alpha.zip
resource-pack-sha1=374f08f163bfe48b37deecc15428837e6cd3294a
require-resource-pack=false
```

Com `require-resource-pack=false`, cada jogador recebe o convite e pode aceitar ou recusar. Quem aceitar verá os modelos personalizados. Se recusar ou não instalar o pacote, o cliente exibirá os itens com os modelos padrão.

No LTCosmetics 0.3.3-alpha, a espada cosmética é enviada aos observadores; o jogador que a equipa continua vendo o item real para evitar duplicação visual no próprio inventário.
