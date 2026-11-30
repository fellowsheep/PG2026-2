# HelloTextures

Aplica uma **textura** (imagem de tijolos) ao triângulo que gira no centro da tela.

## Conceitos abordados

- Carregamento da imagem com a biblioteca **`stb_image`** e criação do objeto de textura na OpenGL (`loadTexture()`), tratando imagens RGB e RGBA.
- **Parâmetros de textura:** modo de repetição (`GL_REPEAT`) e filtragem (`GL_LINEAR`), além da geração de *mipmaps*.
- **Coordenadas de textura (s, t)** como um segundo atributo de vértice: o VBO passa a ter 5 valores por vértice (x, y, z, s, t), e o VAO recebe dois `glVertexAttribPointer`.
- No *vertex shader*, as coordenadas são multiplicadas por 5 (`texc * vec2(5.0, 5.0)`). Com `GL_REPEAT`, isso faz a textura se repetir 5 vezes em cada direção.
- No *fragment shader*, a cor vem da amostragem da textura com um `sampler2D` (`texture(texBuffer, texCoord)`).

> 💡 Experimente trocar `GL_REPEAT` por `GL_CLAMP_TO_EDGE` ou `GL_MIRRORED_REPEAT`, e testar as outras texturas da pasta `assets/tex` (há versões em 64 px e em 1k).

## Arquivos

| Arquivo | Descrição |
| ------- | --------- |
| `HelloTextures.cpp` | Programa completo, incluindo a função `loadTexture()`. |

## Assets utilizados

- `assets/tex/Bricks_64.png`

## Como executar

Compile pelo CMake, como descrito no [GettingStarted.md](../../../GettingStarted.md). O executável `HelloTextures` é gerado na pasta `build/`.

A imagem é carregada pelo caminho relativo `../assets/...`, então execute o programa **a partir da pasta `build/`**. Se a textura não for encontrada, aparece a mensagem `Nao foi possivel carregar a textura` no terminal.
