# Lista 1 — Exercício 3

Correção/base para o exercício 3 da Lista 1: os mesmos dois triângulos do exercício 1, agora com **uma cor diferente em cada vértice**.

## O que o código faz

- Cada vértice do VBO passa a ter 6 valores: posição (x, y, z) e cor (r, g, b).
- O VAO descreve **dois atributos** (`location = 0` para posição e `location = 1` para cor), com *stride* de 6 floats e *offset* de 3 floats para a cor.
- O *vertex shader* repassa a cor para o *fragment shader* por uma variável `out`/`in`, em vez de usar um `uniform`.
- O resultado é um **degradê**: o *rasterizador* interpola as cores dos vértices em cada fragmento do triângulo.

## Conceitos abordados

- Múltiplos atributos de vértice em um mesmo buffer (*interleaved*).
- Comunicação entre os estágios do pipeline (variáveis `out` → `in`).
- Interpolação de atributos durante a rasterização.

## Arquivos

| Arquivo | Descrição |
| ------- | --------- |
| `3.cpp` | Programa completo. |

## Como executar

Compile pelo CMake, como descrito no [GettingStarted.md](../../../../GettingStarted.md). O executável `3` é gerado na pasta `build/`.
