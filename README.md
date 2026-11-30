# Processamento Gráfico 2026/2

Este repositório contém exemplos e códigos utilizados na disciplina de **Processamento Gráfico: Fundamentos** do curso Ciência da Computação da Unisinos. Ele é estruturado para facilitar a organização dos arquivos e a compilação dos projetos utilizando CMake.

## 📂 Estrutura do Repositório

```plaintext
📂 PG2026-2/
├── 📂 include/                    # Cabeçalhos e bibliotecas de terceiros
│   └── 📂 glad/                   # Cabeçalhos da GLAD (OpenGL Loader)
│       ├── glad.h
│       └── 📂 KHR/                # Diretório com cabeçalhos da Khronos (GLAD)
│           └── khrplatform.h
├── 📂 Common/                     # Código reutilizável entre os projetos
│   └── glad.c                     # Implementação da GLAD
├── 📂 assets/                     # Imagens usadas pelos exemplos OpenGL
│   ├── 📂 backgrounds/            # Cenários 2D em pixel art
│   ├── 📂 sprites/                # Spritesheets de personagens
│   └── 📂 tex/                    # Texturas (tijolo, grama, lava, água...)
├── 📂 src/                        # Código-fonte dos exemplos e exercícios
│   ├── 📂 ExemplosOpenGL/         # Exemplos de OpenGL moderna dados em aula
│   │   ├── 📂 HelloTriangle/      # O "Olá mundo!" do OpenGL
│   │   ├── 📂 HelloOrtho/         # Projeção ortográfica
│   │   ├── 📂 HelloTransforms/    # Transformações geométricas (matriz model)
│   │   ├── 📂 HelloTextures/      # Mapeamento de texturas
│   │   ├── 📂 HelloPixels/        # Processamento dos pixels da textura na CPU
│   │   └── 📂 HelloSprites/       # Sprites e spritesheets
│   ├── 📂 ExemplosOpenCV/         # Exemplos de processamento de imagens e visão computacional (Python)
│   └── 📂 Exercicios/             # Correções e/ou base para alguns exercícios
│       ├── 📂 Lista1/
│       │   ├── 📂 1/
│       │   └── 📂 3/
│       └── 📂 Lista2/
│           └── 📂 6/
├── 📂 misc/                       # Materiais de apoio
│   ├── 📂 Exemplo_OpenGL_Java/    # Exemplo de resolução da Lista 1 em Java (LWJGL)
│   ├── Template_README_Projeto.md
│   └── Template_README_Repositorio.md
├── 📂 build/                      # Diretório gerado pelo CMake (não incluído no repositório)
├── 📄 CMakelists.txt              # Configuração do CMake para compilar os projetos
├── 📄 README.md                   # Este arquivo, com a documentação do repositório
├── 📄 GettingStarted.md           # Tutorial detalhado sobre como compilar usando o CMake
└── 📄 setPath.bat                 # Atalho para ajustar o PATH (compilador e CMake) e abrir o VS Code
```

Siga as instruções detalhadas em [GettingStarted.md](GettingStarted.md) para configurar e compilar o projeto.

## 🗂️ Projetos

Cada diretório de projeto tem seu próprio `README.md` com mais detalhes.

### Exemplos OpenGL (C++)

Os exemplos formam uma sequência: cada um parte do anterior e acrescenta um conceito novo. Todos usam OpenGL 3.3+ (perfil *core*), GLFW, GLM e `stb_image`, e são compilados pelo CMake (um executável por diretório).

| Projeto | Descrição breve |
| ------- | --------------- |
| [`HelloTriangle`](src/ExemplosOpenGL/HelloTriangle) | Primeiro triângulo: janela com GLFW, shaders, VBO/VAO e uma *drawcall*. |
| [`HelloOrtho`](src/ExemplosOpenGL/HelloOrtho) | Projeção ortográfica com GLM para trabalhar em coordenadas de tela (pixels). |
| [`HelloTransforms`](src/ExemplosOpenGL/HelloTransforms) | Matriz *model* com translação, rotação e escala; triângulo girando com o tempo. |
| [`HelloTextures`](src/ExemplosOpenGL/HelloTextures) | Carregamento de imagem com `stb_image`, coordenadas de textura e repetição (`GL_REPEAT`). |
| [`HelloPixels`](src/ExemplosOpenGL/HelloPixels) | Manipulação dos pixels da imagem na CPU (conversão para tons de cinza) antes de enviá-la à GPU. |
| [`HelloSprites`](src/ExemplosOpenGL/HelloSprites) | Classe `Sprite`, *spritesheet*, cenário de fundo e transparência (*blending*). |

### Exercícios (C++)

| Projeto | Descrição breve |
| ------- | --------------- |
| [`Lista1/1`](src/Exercicios/Lista1/1) | Dois triângulos desenhados como polígono preenchido, contorno (`GL_LINE_LOOP`) e pontos (`GL_POINTS`). |
| [`Lista1/3`](src/Exercicios/Lista1/3) | Cor por vértice: segundo atributo no VBO, interpolado pelo pipeline. |
| [`Lista2/6`](src/Exercicios/Lista2/6) | Cada clique do mouse cria um triângulo na posição clicada, com cores alternadas. |

### Exemplos OpenCV (Python)

| Projeto | Descrição breve |
| ------- | --------------- |
| [`ExemplosOpenCV`](src/ExemplosOpenCV) | Exemplos de processamento de imagens e visão computacional utilizando a biblioteca OpenCV. |

### Materiais de apoio

| Projeto | Descrição breve |
| ------- | --------------- |
| [`Exemplo_OpenGL_Java`](misc/Exemplo_OpenGL_Java) | Resolução da Lista 1 em Java (LWJGL + JOML), feita por um estudante, para quem quiser usar Java na disciplina. |

---

## ⚠️ **IMPORTANTE: Baixar a GLAD Manualmente**
Para que o projeto funcione corretamente, pode ser necessário **baixar a GLAD manualmente** utilizando o **GLAD Generator**.

### 🔗 **Acesse o web service do GLAD**:
👉 [GLAD Generator](https://glad.dav1d.de/)

### ⚙️ **Configuração necessária:**
- **API:** OpenGL  
- **Version:** 3.3+ (ou superior compatível com sua máquina)  
- **Profile:** Core  
- **Language:** C/C++  

### 📥 **Baixe e extraia os arquivos:**
Após a geração, extraia os arquivos baixados e coloque-os nos diretórios correspondentes:
- Copie **`glad.h`** para `include/glad/`
- Copie **`khrplatform.h`** para `include/glad/KHR/`
- Copie **`glad.c`** para `common/`

🚨 **Sem esses arquivos, a compilação falhará!** É necessário colocar esses arquivos nos diretórios corretos, conforme a orientação acima.

---

## 📚 Sugestão de Estrutura para seu próprio repositório

Recomendamos que você crie um repositório próprio, estruturado com subdiretórios dentro de `src`, para organizar suas atividades da disciplina:

```
📁 PG2026-2/
├── 📁 src/
│   ├── 📁 Exemplos/
│   │   └── ...
│   └── 📁 Exercicios/
│       ├── 📁 Lista1/
│       │   ├── 📁 Ex1/
│       │   │   └── main.cpp
│       │   ├── 📁 Ex2/
│       │   │   └── main.cpp
│       │   ├── 📁 Ex3/
│       │   │   └── main.cpp
│       │   └── README.md
│       ├── 📁 Lista2/
│       │   ├── 📁 Ex1/
│       │   │   └── main.cpp
│       │   ├── 📁 Ex2/
│       │   │   └── main.cpp
│       │   ├── 📁 Ex3/
│       │   │   └── main.cpp
│       │   └── README.md
│       ├── 📁 TrabalhoGrauA/
│       │   ├── main.cpp
│       │   ├── Object.cpp
│       │   ├── Object.h
│       │   ├── Shader.cpp
│       │   ├── Shader.h
│       │   └── README.md
│       └── ...
├── 📁 include/ # Cabeçalhos comuns (se necessário)
├── 📁 common/  # Arquivos comuns (como glad.c)
├── 📄 CMakeLists.txt
└── 📄 README.md
```
> Você pode alterar a estrutura dos diretórios, mas sempre que o fizer, adicione-os corretamente no CMakelists.txt.
> Cada diretório dentro de `src/` pode conter um arquivo `README.md` com informações específicas sobre a atividade ou exercício implementado.

Consulte os seguintes materiais para ajuda adicional:
- [Exemplo de README.md de repositório](misc/Template_README_Repositorio.md)
- [Exemplo de README.md para cada projeto](misc/Template_README_Projeto.md)
