# HelloPixels

Mostra como acessar e **modificar os pixels de uma imagem na CPU** antes de enviá-la para a GPU como textura. Aqui, a imagem de água é convertida para tons de cinza.

## Conceitos abordados

- A imagem carregada pela `stb_image` é um vetor de bytes, organizado como **canais intercalados** (R, G, B ou R, G, B, A) linha por linha.
- O laço em `loadTexture()` percorre esse vetor de `nrChannels` em `nrChannels` bytes e substitui R, G e B pela **média aritmética** dos três canais.
- Depois do processamento, a imagem é enviada normalmente com `glTexImage2D`.
- O restante é igual ao `HelloTextures` (coordenadas de textura e `sampler2D`), mas sem a rotação e sem a repetição da textura.

> 💡 Este exemplo faz a ponte com o conteúdo de processamento de imagens (ver `ExemplosOpenCV`). Experimente implementar outros filtros no mesmo laço, como negativo, binarização ou uma média ponderada para o cinza.

## Arquivos

| Arquivo | Descrição |
| ------- | --------- |
| `HelloPixels.cpp` | Programa completo; o processamento dos pixels está em `loadTexture()`. |

## Assets utilizados

- `assets/tex/Water 1k.png`

## Como executar

Compile pelo CMake, como descrito no [GettingStarted.md](../../../GettingStarted.md). O executável `HelloPixels` é gerado na pasta `build/`.

A imagem é carregada pelo caminho relativo `../assets/...`, então execute o programa **a partir da pasta `build/`**. Se a textura não for encontrada, aparece a mensagem `Nao foi possivel carregar a textura` no terminal.
