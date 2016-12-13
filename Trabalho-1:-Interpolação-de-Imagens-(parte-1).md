Trabalho 1: Interpolação de Imagens

Matéria: Processamento Digital de Imagens

Prof. Franklin Cesar Flores

Mestrado UEM

Este trabalho tem como objetivo realizar a interpolação de imagens. Ou seja, vamos alterar a resolução da imagem, reduzi-la e aumenta-la, a partir da criação de pixels em cima dos pixels já existentes na imagem original.

Este trabalho foi dividido em duas partes: trabalho1 e trabalho1_teste

E nele utilizaremos duas bibliotecas: Numpy, para para trabalhar com Arrays; OpenCV (cv2), para trabalhar com a manipulação, processamento, de imagens e Util, com as operações para exibir imagens.


-----Trabalho1-----

- No trabalho1 definimos a função que irá reduzir a resolução da imagem.
A função amost_down está passando dois parâmetros, o primeiro é o array (a imagem de entrada) e o segundo é o número de pixels (tanto no eixo y como no x) que removeremos.
A saída desta função é o array com os pixels removidos. Sendo que isto é possível devido a remoção realizada de duas em duas linhas e de duas em duas colunas ([::n, ::n]).
OBS: Este processo de reduzir a resolução da imagem através dos pixels e seus vizinhos é chamado de quantização.

```
def amost_down(imagem, n):
    return imagem[::n, ::n]
```

- Definimos também a função que irá aumentar a resolução da imagem.
A função amost_up também está passando o array e o número de pixels. Mas o seu retorno é diferente. Utilizamos a função repeat da numpy para repetir, ou seja duplicar os elementos da matriz. Para isso passamos os parâmetros: o array, o número de vezes que será repetido, e o eixo que será repetido. No caso do terceiro parâmetro usamos o "axis=" pela definição indicada na documentação da biblioteca numpy, sendo axis=0 o eixo X e axis=1 o eixo y.

```
def amost_up(imagem, n):
    return np.repeat((np.repeat(imagem, n, axis=0)), n, axis=1)
```


-----REFERÊNCIAS-----

https://wiki.python.org/moin/
https://docs.scipy.org/doc/numpy/reference/generated/numpy.repeat.html?highlight=repeat#numpy.repeat
http://docs.opencv.org/3.0-beta/doc/py_tutorials/py_gui/py_image_display/py_image_display.html
