# piano-treino-musicas

Catálogo de músicas do Piano Treino. O app lê `catalogo.json` e baixa daqui só a música que a pessoa abrir
(endereço: `https://raw.githubusercontent.com/psilva7342-star/piano-treino-musicas/main/`).

Cada música tem o MIDI (`<id>.mid`) e um arquivo mono Opus por instrumento (`<id>_<canal>.webm`: voz,
bateria, baixo, guitarra, teclado, outros), cada instrumento no seu próprio canal.

Não edite à mão: use `flutter/tool/publicar_catalogo.py` do repositório piano-treino.
