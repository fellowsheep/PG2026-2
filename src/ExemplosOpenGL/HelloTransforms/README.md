# HelloTransforms

Introduz a **matriz de modelo** (*model*), que posiciona, orienta e dimensiona o objeto na cena. O triângulo aparece no centro da janela, girando continuamente.

## Conceitos abordados

- Os vértices voltam a ser definidos em torno da origem, como um triângulo "unitário" (de -0.5 a 0.5). Quem o coloca na cena são as transformações.
- Composição de **translação, rotação e escala** com GLM (`translate`, `rotate`, `scale`), partindo da matriz identidade.
- **Ordem das transformações:** no código elas são escritas como translação → rotação → escala, mas são aplicadas ao vértice na ordem inversa (escala primeiro).
- O ângulo de rotação vem de `glfwGetTime()`, então a animação depende do tempo, e não da quantidade de quadros.
- No *vertex shader*: `gl_Position = projection * model * vec4(position, 1.0)`.

> 💡 Experimente trocar a ordem das chamadas de `translate`, `rotate` e `scale` e observe a diferença.

## Arquivos

| Arquivo | Descrição |
| ------- | --------- |
| `HelloTransforms.cpp` | Programa completo, com as matrizes de projeção e de modelo. |

## Como executar

Compile pelo CMake, como descrito no [GettingStarted.md](../../../GettingStarted.md). O executável `HelloTransforms` é gerado na pasta `build/`.
