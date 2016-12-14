-----Trabalho2_teste-----

- Começaremos importando a imagem, passando o caminho de onde ela se encontra, exibindo, e posteriormente fechando, a imagem.

```
imagem_original_bgr = cv2.imread('.\\img trab 2\\02.jpg', cv2.CV_LOAD_IMAGE_COLOR)
util.exibir_imagem("Trabalho 2 - Imagem Original", imagem_original_bgr)
util.fechar_imagem("Trabalho 2 - Imagem Original")
```

- Convertemos a imagem de RGB para HSI através do _(cv2.cvtColor)_, passando como parâmetro a imagem RGB e o comando de conversão. Sendo que temos que converter para o sistema de cores HSI para poder separar a cromaticidade (matiz e saturação) da luminância (intensidade).
E separamos as bandas HSI _(cv2.split)_, passando por parâmetro a imagem RGB.
OBS: Separamos as bandas para poder trabalhar apenas com a matiz e a saturação.

```
imagem_original_hsi = cv2.cvtColor(imagem_original_bgr, cv2.COLOR_BGR2HSV)
matiz_original, saturacao_original, intensidade_original = cv2.split(imagem_original_hsi)
```

- Alteramos o valor da escala da matiz e da saturação, sendo que passamos o valor já normalizado.
Neste trabalho testamos primeiramente com os valores 30 e 32 onde temos um bom resultado mas pouco perceptível ao olho humano. Posteriormente, testamos com 10 e 18, a alteração se tornou mais perceptível embora a imagem tenha ficado mais danificada, com vermelho em excesso já que aproximamos a matiz ao vermelho que é 0.

```
matiz_normalizada = t2.normalizar(matiz_original, t2.ESCALA_MATIZ, 30)
saturacao_normalizada = t2.normalizar(saturacao_original, t2.ESCALA_SATURACAO, 32)
```

- Unimos as bandas HSI novamente através _(cv2.marge)_, passando por parâmetro as 3 bandas.
 E voltamos a imagem de HSI para RGB

```
imagem_normalizada_hsi = cv2.merge((matiz_normalizada, saturacao_normalizada, intensidade_original))
imagem_normalizada_bgr = cv2.cvtColor(imagem_normalizada_hsi, cv2.COLOR_HSV2BGR)
```

- Por fim, exibimos a imagem final e encerramos a janela.

```
util.exibir_imagem("Trabalho 2 - Imagem Normalizada", imagem_normalizada_bgr)
util.fechar_imagem("Trabalho 2 - Imagem Normalizada")
util.fechar_imagens()
```

-----RESULTADOS-----

Imagem original:
![Imagem original](https://github.com/VCampanari/PDI/blob/master/Trabalho2/imagem_original.JPG)

Imagem normalizada 30x32:
![Imagem normalizada 30x32](https://github.com/VCampanari/PDI/blob/master/Trabalho2/imagem_normalizada_30%2C32.JPG)

Imagem normalizada 10x18:
![Imagem normalizada 10x18](https://github.com/VCampanari/PDI/blob/master/Trabalho2/imagem_normalizada_10%2C18.JPG)
