Trabalho 2: Chroma Subsampling
Matéria: Processamento Digital de Imagens
Prof. Franklin Cesar Flores
Mestrado UEM

Este trabalho tem como objetivo aplicar o método Chorma Subsampling. Este método é um esquema de codificação de amostragem de imagens, nele separamos a cromaticidade da luminância, baseado no fato da visão humana que ter a menor capacidade de diferenciar cores do que luminosidades.

Este trabalho foi dividido em duas partes: trabalho2 e trabalho2_teste

E nele utilizaremos duas bibliotecas: Numpy, para para trabalhar com Arrays; OpenCV (cv2), para trabalhar com a manipulação, processamento, de imagens e Util, com as operações para exibir imagens.

-----Trabalho2-----

- Começamos definindo a escala  da matiz e da saturação. Sendo que, de acordo com a documentação da OpenCV, a escala da matiz vai de 0 a 179 e a da saturação de 0 a 255.


```
ESCALA_MATIZ = 180
ESCALA_SATURACAO = 256
```

- E definimos a normalização da escala, passando por parâmetro o valor inicial, a escala original e a escala normalizada.
também definimos o tamanho do passo que terá a escala normalizada, transformando em um número inteiro de 8 bits _(np.unit8)_ o resultado da divisão da escala original pela normalizada.
Em seguida obtemos o passo,  resultado da divisão do valor inicial pelo tamanho do passo.
Por fim temos o valor normalizado, resultado da multiplicação do passo pelo tamanho do passo.
Tendo como saída o valor normalizado.


```
def normalizar(valor, escala_original, escala_normalizada):
    tamanho_passo = np.uint8(escala_original / escala_normalizada)
    passo = np.uint8(valor / tamanho_passo)
    valor_normalizado = np.uint8(passo * tamanho_passo)

    return valor_normalizado
```

-----REFERÊNCIAS-----

http://docs.opencv.org/3.1.0/df/d9d/tutorial_py_colorspaces.html
http://docs.opencv.org/3.1.0/d3/df2/tutorial_py_basic_ops.html
https://docs.scipy.org/doc/numpy/user/basics.types.html