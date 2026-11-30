# HelloTriangle

O "Olá mundo!" da Computação Gráfica com OpenGL moderna: um triângulo azul sobre fundo preto.

## Conceitos abordados

- Criação da janela e do contexto OpenGL 3.3 (*core profile*) com **GLFW**, e carregamento das funções com **GLAD**.
- **Pipeline programável:** um *vertex shader* e um *fragment shader* mínimos, escritos em GLSL dentro do próprio código, compilados e ligados em um programa de shader (`setupShader()`).
- **Geometria:** os 3 vértices vão para a GPU em um **VBO**, e o **VAO** descreve como ler esse buffer (`setupGeometry()`). As coordenadas já estão no espaço normalizado (NDC, de -1 a 1).
- **Variável `uniform`:** a cor do triângulo é enviada do C++ para o *fragment shader* (`inputColor`).
- **Game loop:** tratamento de eventos, limpeza do buffer de cor, *drawcall* (`glDrawArrays(GL_TRIANGLES, ...)`) e troca de buffers. O FPS aparece na barra de título.
- *Callback* de teclado: `ESC` fecha a janela.

## Arquivos

| Arquivo | Descrição |
| ------- | --------- |
| `HelloTriangle.cpp` | Programa completo: inicialização, shaders, geometria e laço principal. |

## Como executar

Compile pelo CMake, como descrito no [GettingStarted.md](../../../GettingStarted.md). O executável `HelloTriangle` é gerado na pasta `build/`.
