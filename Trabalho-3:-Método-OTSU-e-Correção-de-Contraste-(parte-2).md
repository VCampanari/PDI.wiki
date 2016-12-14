-----Trabalho3_teste-----

- Começaremos importando a imagem, passando o caminho de onde ela se encontra, exibindo, e posteriormente fechando, a imagem.

```
imagem_cinza = cv2.imread('.\\img trab 3\\mesquita.jpg', cv2.IMREAD_GRAYSCALE)
plt.subplot(1, 3, 1), plt.imshow(imagem_cinza, cmap='gray')
plt.title("Trabalho 3 - Imagem Original"), plt.xticks([]), plt.yticks([])
```

- Calculando e aplicando o threshold

```
threshold = t3.calcular_otsu_threshold(imagem_cinza)
imagem_threshold = t3.aplicar_threshold(imagem_cinza, threshold)
```

- Exibindo imagem com threshold

```
plt.subplot(1, 3, 2), plt.imshow(imagem_threshold, cmap='gray')
plt.title("Trabalho 3 - Imagem Threshold"), plt.xticks([]), plt.yticks([])
```

- Aplicando correção de contraste

```
imagem_corrigida = t3.aplicar_correcao_contraste_linear(imagem_cinza, imagem_threshold)
```

- Enfim, exibindo a imagem final e encerrando.

```
plt.subplot(1, 3, 3), plt.imshow(imagem_corrigida, cmap='gray')
plt.title("Trabalho 3 - Imagem Corrigida"), plt.xticks([]), plt.yticks([])
plt.show()
```

-----RESULTADO-----

![](https://github.com/VCampanari/PDI/blob/master/Trabalho3/mesquisa_resultado.JPG)