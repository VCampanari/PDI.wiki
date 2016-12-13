Trabalho 3: Método OTSU e Correção de Contraste
Matéria: Processamento Digital de Imagens 
Prof. Franklin Cesar Flores 
Mestrado UEM

Este trabalho tem como objetivo implementar na 1º parte o método OTSU, onde a partir de uma imagem em tons de cinza, determinar o valor ideal de um threshold que separe os elementos do fundo e da frente,   atribuindo   a   cor   branca   ou   preta   para   cada   um   deles. E com a imagem resultante, aplicar a correção de contraste linear que tornará possível visualizarmos detalhes que antes, na imagem original, não era possível.

Este trabalho foi dividido em duas partes: trabalho3 e trabalho3_teste

E nele utilizaremos duas bibliotecas: Numpy, para para trabalhar com Arrays; OpenCV (cv2), para trabalhar com a manipulação, processamento, de imagens e Util, com as operações para exibir imagens.

-----Trabalho3-----


```
def calcular_otsu_threshold(imagem):
    # Normalizando histograma
    histograma = cv2.calcHist([imagem], [0], None, [256], [0, 256])
    histograma_normalizado = histograma.ravel() / histograma.max()
    Q = histograma_normalizado.cumsum()

    bins = np.arange(256)

    fn_min = np.inf
    threshold = -1

    for i in range(0, 255):
        p1, p2 = np.hsplit(histograma_normalizado, [i])
        q1, q2 = Q[i], Q[255] - Q[i]
        b1, b2 = np.hsplit(bins, [i])

        m1, m2 = np.sum(p1 * b1) / q1, np.sum(p2 * b2) / q2
        v1, v2 = np.sum(((b1 - m1) ** 2) * p1) / q1, np.sum(((b2 - m2) ** 2) * p2) / q2

        fn = v1 * q1 + v2 * q2

        if fn < fn_min:
            fn_min = fn
            threshold = i

    return threshold
```