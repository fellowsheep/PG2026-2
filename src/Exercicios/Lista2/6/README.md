# Lista 2 — Exercício 6

Correção/base para o exercício 6 da Lista 2: **cada clique do botão esquerdo do mouse cria um novo triângulo** na posição clicada.

## O que o código faz

- Usa uma única geometria (um triângulo unitário) e guarda os triângulos criados em um `vector<TriangleInfo>`, com posição, dimensão e cor de cada um.
- O *callback* de mouse (`mouse_button_callback`) lê a posição do cursor com `glfwGetCursorPos` e adiciona um triângulo de 100 x 100 px.
- A coordenada *y* do mouse é invertida (`600 - ypos`), porque a GLFW mede a partir do topo da janela e a projeção ortográfica usada tem a origem embaixo.
- As cores se alternam ciclicamente entre seis opções (vermelho, verde, azul, amarelo, magenta e ciano).
- A cada quadro, todos os triângulos são desenhados com sua própria matriz *model* (translação, rotação pelo tempo e escala). Por isso todos giram juntos.

## Conceitos abordados

- **Instanciação por transformações:** a mesma geometria desenhada várias vezes, cada uma com um *model* e uma cor diferentes.
- Tratamento de eventos de mouse com GLFW.
- Conversão entre as coordenadas da janela e as coordenadas do mundo.

## Arquivos

| Arquivo | Descrição |
| ------- | --------- |
| `6.cpp` | Programa completo. |

## Como executar

Compile pelo CMake, como descrito no [GettingStarted.md](../../../../GettingStarted.md). O executável `6` é gerado na pasta `build/`.
