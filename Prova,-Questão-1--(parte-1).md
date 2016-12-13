Prova, Questão 1
Matéria: Processamento Digital de Imagens
Prof. Franklin Cesar Flores
Mestrado UEM

Esta questão tem como objetivo aplicar a Transformada de Fourier no domínio da frequência, aplicar o filtro passa-alta Butterworth, e aplicar a limiarização para auxiliar a visualização e reconhecimento digital e humano de digitais.

Este trabalho foi dividido em duas partes: prova e prova_teste

E nele utilizaremos duas bibliotecas: Numpy, para trabalhar com Arrays; OpenCV (cv2), para trabalhar com a manipulação, processamento, de imagens, Matplotlib, para trabalhar com a exibição de imagens e com o Trabalho3, para aplicar o threshold.

-----Prova-----

- Começaremos definindo o filtro passa baixa, passando como parâmetro o tamanho do filtro, a frequência de corte e o valor da ordem do filtro.

```
def filtro_passa_baixa_butterworth(tamanho, d0, n):
    w, h = tamanho[0], tamanho[1]
    (u, v) = np.meshgrid(range(h), range(w))
    d = np.sqrt((u - h / 2) ** 2 + (v - w / 2) ** 2)

    return 1 / (1 + d / d0 ** 2 * n)
```

- Posteriormente o definiremos o passa alto, utilizando o passa baixa, apenas alterando o seu retorno.

```
def filtro_passa_alta_butterworth(tamanho, d0, n):
    filtro = filtro_passa_baixa_butterworth(tamanho, d0, n)

    filtro = 1 - filtro

    return filtro
```

-----REFERÊNCIAS-----

http://iris.sel.eesc.usp.br/sel5895/Aula%207%20-%20Processamento%20do%20Dominio%20da%20Frequencia.pdf
http://docs.opencv.org/3.0-beta/doc/py_tutorials/py_imgproc/py_transforms/py_fourier_transform/py_fourier_transform.html
http://adessowiki.fee.unicamp.br/adesso/wiki/ia636-2009/lionisEX09/edit/