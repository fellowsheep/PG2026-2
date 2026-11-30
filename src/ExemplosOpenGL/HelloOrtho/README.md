# HelloOrtho

Parte do `HelloTriangle` e acrescenta uma **matriz de projeção ortográfica**, para descrever a cena em coordenadas de tela (pixels) em vez de coordenadas normalizadas.

## Conceitos abordados

- Uso da biblioteca **GLM** para criar a matriz `ortho(0, 800, 600, 0, -1, 1)`. Nessa configuração, a origem fica no canto **superior esquerdo** e o eixo *y* cresce para baixo, como nas coordenadas de imagem.
- Envio de uma **matriz 4x4 como `uniform`** (`glUniformMatrix4fv`) e sua aplicação no *vertex shader*: `gl_Position = projection * vec4(position, 1.0)`.
- Os vértices do triângulo agora são definidos em pixels (centrado em 400, 300 e com 400 px de lado).
- O *viewport* é atualizado a cada quadro com o tamanho atual do *framebuffer*.

> 💡 Experimente trocar os parâmetros de `ortho` (por exemplo, inverter `bottom` e `top`) e observe o que acontece com o triângulo. Os exemplos seguintes usam `ortho(0, 800, 0, 600, ...)`, com a origem no canto inferior esquerdo.

## Arquivos

| Arquivo | Descrição |
| ------- | --------- |
| `HelloOrtho.cpp` | Programa completo, com a matriz de projeção ortográfica. |

## Como executar

Compile pelo CMake, como descrito no [GettingStarted.md](../../../GettingStarted.md). O executável `HelloOrtho` é gerado na pasta `build/`.
