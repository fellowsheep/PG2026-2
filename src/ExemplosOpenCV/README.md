# Exemplos OpenCV

Mini exemplos em **Python** de processamento de imagens e visão computacional com a biblioteca **OpenCV**. Cada arquivo `.py` é um exemplo independente e curto, feito para ilustrar um tópico da aula.

## Requisitos

```sh
pip install opencv-python numpy
```

Alguns exemplos precisam de pacotes extras:

| Pacote | Usado em |
| ------ | -------- |
| `opencv-contrib-python` | `facedetect.py` (Haar Cascades, em versões mais recentes do OpenCV) |
| `mediapipe` | `face_blendshapes.py` (Python 3.9 a 3.12) |

## Como executar

Os caminhos das imagens e vídeos são relativos (`../../src/ExemplosOpenCV/...`). Execute os scripts **a partir desta pasta**:

```sh
cd src/ExemplosOpenCV
python HelloOpenCV.py
```

Nos exemplos com imagem estática, a janela fica aberta até alguma tecla ser pressionada. Nos exemplos com vídeo ou webcam, use `q` ou `ESC` para sair.

> ⚠️ `ExemploCamera.py`, `facedetect.py` e `facedetector_atual.py` leem o vídeo `rossana.mp4`, que não está no repositório. Troque o caminho por um vídeo seu ou por `0` para usar a webcam: `cv.VideoCapture(0)`.

---

## Exemplos

### 1. Primeiros passos e acesso aos pixels

Estes exemplos percorrem a imagem **pixel a pixel**, com dois laços `for`, para deixar explícito o que cada operação faz. Lembre-se de que o OpenCV guarda os canais na ordem **BGR**.

| Arquivo | Descrição |
| ------- | --------- |
| `HelloOpenCV.py` | Imprime a versão do OpenCV e abre uma imagem em uma janela (`imread` / `imshow` / `waitKey`). |
| `HelloPixels.py` | Lê os canais B, G e R de cada pixel e os troca de lugar, gerando uma imagem com as cores permutadas. |
| `HelloChannels.py` | Separa os canais R, G e B em três imagens, mostrando cada canal como tons de cinza. |
| `HelloGrayscale.py` | Converte para tons de cinza com **média ponderada** dos canais (0.2125 R + 0.7154 G + 0.0721 B). |
| `HelloNegative.py` | Gera o **negativo** da imagem invertendo cada canal (`valor ^ 255`, equivalente a `255 - valor`). |
| `HelloBinary.py` | **Binarização** por limiar (200) sobre a imagem `bolinhas.png`: pixels acima do limiar viram branco e os demais, preto. |
| `HelloColorization.py` | **Colorização**: aplica um OU bit a bit (`\|`) entre cada pixel e uma cor (vermelho, por padrão). |

### 2. Espaços de cor

| Arquivo | Descrição |
| ------- | --------- |
| `HelloHSV.py` | Gera o espectro de matiz (*hue*) do HSV de 0° a 359°. Mostra que o OpenCV guarda o *hue* de 0 a 179 (ângulo dividido por 2). |
| `HelloCvtColor_Gray.py` | Conversão para tons de cinza com a função pronta `cv.cvtColor(..., COLOR_BGR2GRAY)`, para comparar com o `HelloGrayscale.py`. |
| `HelloCvtColor_HSV.py` | Trabalha no espaço **HSV**: separa os canais (`split`), aumenta a saturação, escurece o brilho (V) e cria um efeito pseudo-sépia fixando o *hue*. |

### 3. Filtros e convolução

| Arquivo | Descrição |
| ------- | --------- |
| `ExemploCorrelacao.py` | **Correlação** com filtro de média (*kernels* 3x3 e 5x5) usando `cv.filter2D`; compara o nível de suavização dos dois tamanhos. |
| `ExemploFiltrosConvolucao.py` | Painel com vários filtros sobre a mesma imagem: média (*blur*), gaussiano, **Sobel** horizontal e vertical, **Canny**, **Laplaciano**, nitidez (*sharpening*) e filtros de máximo e mínimo (**dilatação** e **erosão**). |

### 4. Vídeo e câmera

| Arquivo | Descrição |
| ------- | --------- |
| `HelloVideo.py` | Lê um vídeo de exame médico (ultrassom) quadro a quadro e aplica nitidez e realce de bordas com Laplaciano. Calcula o tempo de espera entre quadros a partir do FPS do vídeo. Há dois vídeos de exemplo na pasta. |
| `ExemploCamera.py` | Laço de captura de vídeo/webcam aplicando suavização gaussiana e detecção de bordas de Canny em tempo real. |

### 5. Interação e composição de imagens

| Arquivo | Descrição |
| ------- | --------- |
| `MouseSticker.py` | "Modo foto": cada clique do mouse cola um *sticker* PNG com transparência sobre a imagem, usando o canal alfa para fazer o *blending* em uma região de interesse (ROI). `c` limpa os stickers e `q` sai. |
| `ExemploComLoop.py` | Esqueleto de programa com **menu no terminal** e laço principal, para servir de base aos trabalhos (as opções estão vazias, para serem preenchidas). |

### 6. Detecção facial

Três gerações de técnicas para encontrar rostos, da clássica à baseada em redes neurais:

| Arquivo | Descrição |
| ------- | --------- |
| `facedetect.py` | Detecção de rostos e olhos com **Haar Cascades** (classificadores em cascata). Os arquivos `.xml` ficam na pasta `haarcascades/`. Mostra o tempo de processamento de cada quadro. |
| `facedetector_atual.py` | Detecção com a rede neural **YuNet** (`cv.FaceDetectorYN`), que retorna a caixa do rosto e 5 pontos de referência (olhos, nariz e cantos da boca). O modelo fica em `onnx/`. |
| `face_blendshapes.py` | Usa o **MediaPipe Face Landmarker** para detectar 478 *landmarks* 3D e extrair os **52 blendshapes** faciais (padrão ARKit) de cada quadro, salvando-os em um arquivo `.txt` separado por `;`. Mostra a malha do rosto e os 5 blendshapes mais ativos na tela. O modelo fica em `mediapipe_landmarks/`. |

> `face_blendshapes.py` aceita os argumentos `--source`, `--out` e `--no-show`. Atenção: no código atual a captura está fixa em `cv2.VideoCapture(1)`, e o argumento `--source` só é usado depois que a linha comentada logo acima for reativada.

---

## Arquivos de apoio

| Arquivo / pasta | Descrição |
| --------------- | --------- |
| `common.py` | Funções auxiliares dos *samples* oficiais do OpenCV (relógio, texto na imagem etc.), usadas pelo `facedetect.py`. |
| `haarcascades/` | Classificadores Haar para rosto frontal e olhos. |
| `onnx/` | Modelo YuNet de detecção facial (`face_detection_yunet_2023mar.onnx`). |
| `mediapipe_landmarks/` | Modelo do MediaPipe Face Landmarker (`face_landmarker.task`). |
| `baboon.png`, `pikachu.jpg`, `bolinhas.png` | Imagens de teste. |
| `sticker.png`, `eyeglasses.png` | *Stickers* com transparência para o `MouseSticker.py`. |
| `Fetal_cataract.ogg`, `Human_Kidney_Ultrasound_Scan.ogg` | Vídeos de exames de ultrassom para o `HelloVideo.py`. |
| `blendshapes.txt` | Exemplo de saída gerada pelo `face_blendshapes.py`. |
