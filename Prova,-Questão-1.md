Prova, Questão 1
Matéria: Processamento Digital de Imagens
Prof. Franklin Cesar Flores
Mestrado UEM

Esta questão tem como objetivo aplicar a Transformada de Fourier no domínio da frequência, aplicar o filtro passa-alta Butterworth, e aplicar a limiarização para auxiliar a visualização e reconhecimento digital e humano de digitais.

Este trabalho foi dividido em duas partes: prova e prova_teste

E nele utilizaremos duas bibliotecas: Numpy, para trabalhar com Arrays; OpenCV (cv2), para trabalhar com a manipulação, processamento, de imagens, Matplotlib, para trabalhar com a exibição de imagens e com o Trabalho3, para aplicar o threshold.

-----Prova-----

def filtro_passa_baixa_butterworth(tamanho, d0, n):
    w, h = tamanho[0], tamanho[1]
    (u, v) = np.meshgrid(range(h), range(w))
    d = np.sqrt((u - h / 2) ** 2 + (v - w / 2) ** 2)

    return 1 / (1 + d / d0 ** 2 * n)


def filtro_passa_alta_butterworth(tamanho, d0, n):
    filtro = filtro_passa_baixa_butterworth(tamanho, d0, n)

    filtro = 1 - filtro

    return filtro