Trabalho 3: Método OTSU e Correção de Contraste
Matéria: Processamento Digital de Imagens 
Prof. Franklin Cesar Flores 
Mestrado UEM

Este trabalho tem como objetivo implementar na 1º parte o método OTSU, onde partir de uma imagem em tons de cinza, determinar o valor ideal de um threshold que separe os elementos do fundo e da frente,   atribuindo   a   cor   branca   ou   preta   para   cada   um   deles. E com a imagem resultante, aplicar a correção de contraste linear que tornará possível visualizarmos detalhes que antes, na imagem original, não era possível.

Este trabalho foi dividido em duas partes: trabalho3 e trabalho3_teste

E nele utilizaremos duas bibliotecas: Numpy, para para trabalhar com Arrays; OpenCV (cv2), para trabalhar com a manipulação, processamento, de imagens e Matplotlib, para trabalhar com a exibição de imagens.

-----Trabalho3-----

- Começaremos definindo o calculo do threshold para a imagem que for passada por parâmetro.
Dentro dele iremos calcular o histograma _(cv2.calcHist)_ e normaliza-lo, para então calcular o threshold.

```
def calcular_otsu_threshold(imagem):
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

- Definir a aplicação do threshold, passando por parâmetro a imagem e o threshold. Onde aplicaremos, na cópia da imagem, o preto (valor 0) onde os valores forem menor que o threshold e o branco (1) para os valores maiores que o threshold.

```
def aplicar_threshold(imagem, threshold):
    nova_imagem = np.copy(imagem)

    preto = np.abs(nova_imagem) < threshold
    nova_imagem[preto] = 0
    branco = np.abs(nova_imagem) > threshold
    nova_imagem[branco] = 255

    return nova_imagem
```

- E aplicaremos a correção do contraste linear, passando por parâmetro a imagem original e com o método OTSU aplicado. 

```
def aplicar_correcao_contraste_linear(imagem, imagem_otsu):
    nova_imagem = np.copy(imagem)

    valores = np.where(imagem_otsu == 0)
    correcao_linear = nova_imagem[valores]

    minimo = np.min(correcao_linear)
    maximo = np.max(correcao_linear)

    a = 255

    if (maximo - minimo):
        a = 255 / (maximo - minimo)

    b = -a*minimo
    correcao = np.uint8(a*correcao_linear + b)
    nova_imagem[valores] = correcao

    return nova_imagem
```

-----REFERÊNCIAS-----

http://docs.opencv.org/3.1.0/d1/db7/tutorial_py_histogram_begins.html
https://docs.scipy.org/doc/numpy/reference/generated/numpy.histogram.html
http://wiki.icmc.usp.br/images/b/bb/Otsu_e_derivadas.pdf
http://www2.ic.uff.br/~aconci/OtsuTexto.pdf