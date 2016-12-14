-----Trabalho1_teste-----

- Começaremos importando a imagem, passando o caminho de onde ela se encontra.
Pegando o tamanho da imagem com o comando .shape. Este comando retorna a altura (0) ou a largura (1) da imagem em pixels. Neste caso, estamos atribuindo para variável altura a altura máxima da imagem.
E exibindo, e posteriormente fechando, a imagem.

```
imagem = cv2.imread('.\\img trab 1\\01.jpg', cv2.CV_LOAD_IMAGE_GRAYSCALE)
altura = imagem.shape[0]
util.exibir_imagem("Trabalho 1 - Imagem Original", imagem)
util.fechar_imagem("Trabalho 1 - Imagem Original")
```
- Para aplicarmos o amost_up e o amost_down, faremos um for percorrendo do primeiro pixel até o último pixel da imagem.
Aplicaremos o amost_down para eliminar os pixels, diminuindo o seu tamanho, e posteriormente o amost_up para preencher a imagem novamente, de forma que ela fique, aos olhos humanos, com a resolução semelhante a imagem original.
OBS: Durante as execuções, será utilizado o time.sleep (definido em util.py) para que possamos observar os pixels se alterando.

```
for i in range(1, altura):
    imagem2 = t1.amost_up(t1.amost_down(imagem, i), i)
    util.exibir_imagem("Trabalho 1 - Diminuindo Resolução", imagem2, 0.1)

util.fechar_imagem("Trabalho 1 - Diminuindo Resolução")

for i in reversed(range(1, altura)):
    imagem2 = t1.amost_up(t1.amost_down(imagem, i), i)
    util.exibir_imagem("Trabalho 1 - Aumentando Resolução", imagem2, 0.1)
```

- Por fim, encerramos a janela.
```
util.fechar_imagem("Trabalho 1 - Aumentando Resolução")
util.fechar_imagens()
```

-----RESULTADO-----

![](https://github.com/VCampanari/PDI/blob/master/Trabalho1/trabalho1.gif)