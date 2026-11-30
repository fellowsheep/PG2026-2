# HelloSprites

Organiza o desenho de objetos texturizados em uma **classe `Sprite`** e monta uma pequena cena 2D: um cenário de cidade ao fundo e um personagem retirado de uma *spritesheet*.

## Conceitos abordados

- **Classe `Sprite`:** encapsula o VAO (um quadrilátero desenhado com `GL_TRIANGLE_STRIP`), a textura, a posição, a escala e o ângulo. O método `desenhar()` monta a matriz *model* e faz a *drawcall*.
- **Spritesheet:** a imagem do personagem tem 4 linhas (animações) e 3 colunas (quadros). As coordenadas de textura do quadrilátero cobrem só um quadro, usando os deslocamentos `ds = 1/nFrames` e `dt = 1/nAnimations`.
- **Transparência:** *blending* ativado com `glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA)`, para que o fundo transparente do PNG não apareça.
- **Pixel art:** filtragem `GL_NEAREST`, para manter os pixels nítidos ao ampliar.
- Inversão da coordenada *t* no *vertex shader* (`1.0 - texc.t`), porque a imagem é carregada de cima para baixo.
- **Ordem de desenho:** o fundo é desenhado antes do personagem.

> 💡 O método `Sprite::atualizar()` está vazio de propósito: é o ponto de partida para animar o personagem, avançando o quadro atual e deslocando as coordenadas de textura com o tempo.

## Arquivos

| Arquivo | Descrição |
| ------- | --------- |
| `HelloSprites.cpp` | Programa principal: shaders, carregamento das texturas e criação dos sprites. |
| `Sprite.h` / `Sprite.cpp` | Classe `Sprite`, com `inicializar()`, `atualizar()` e `desenhar()`. |

## Assets utilizados

- `assets/sprites/pipo-nekonin022.png`: personagem ([Pipoya, itch.io](https://pipoya.itch.io/pipoya-free-rpg-character-sprites-nekonin))
- `assets/backgrounds/City3.png`: cenário ([CraftPix](https://craftpix.net/freebies/free-pixel-art-street-2d-backgrounds/))

## Como executar

Compile pelo CMake, como descrito no [GettingStarted.md](../../../GettingStarted.md). O executável `HelloSprites` é gerado na pasta `build/`.

A imagem é carregada pelo caminho relativo `../assets/...`, então execute o programa **a partir da pasta `build/`**. Se a textura não for encontrada, aparece a mensagem `Nao foi possivel carregar a textura` no terminal.
