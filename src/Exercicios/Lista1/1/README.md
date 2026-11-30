# Lista 1 — Exercício 1

Correção/base para o exercício 1 da Lista 1, construída a partir do `HelloTriangle`.

## O que o código faz

- Define **dois triângulos** em um único VBO (6 vértices), lado a lado e unidos pela ponta no centro da tela.
- Desenha a mesma geometria de três formas diferentes, trocando a cor (`uniform`) entre as chamadas:
  - **polígonos preenchidos** em magenta (`GL_TRIANGLES`);
  - **contornos** em amarelo (`GL_LINE_LOOP`, uma chamada para cada triângulo);
  - **vértices** como pontos em ciano (`GL_POINTS`).
- A espessura das linhas e o tamanho dos pontos são definidos com `glLineWidth` e `glPointSize`.

## Conceitos abordados

- Primitivas da OpenGL e o uso dos parâmetros `first` e `count` de `glDrawArrays` para desenhar só uma parte do buffer.
- Várias *drawcalls* sobre o mesmo VAO.

## Arquivos

| Arquivo | Descrição |
| ------- | --------- |
| `1.cpp` | Programa completo. |

## Como executar

Compile pelo CMake, como descrito no [GettingStarted.md](../../../../GettingStarted.md). O executável `1` é gerado na pasta `build/`.
