Prova, Questão 2 
Matéria: Processamento Digital de Imagens 
Prof. Franklin Cesar Flores 
Mestrado UEM

Esta questão tem como objetivo aplicar a segmentação em uma imagem de grãos de arroz que foi obtidas em condições de iluminação não uniforme. Para que possamos realizar a segmentação da melhor forma, utilizaremos o top-hat (imagem menos sua abertura, que é a erosão da imagem com seu resultado dilatado) e por fim aplicaremos a limiarização.

Este trabalho não dividido igual aos demais trabalhos, pois não houve necessidade de implementação de código, todos os códigos já existiam em determinadas bibliotecas.

Portanto, utilizaremos as bibliotecas: OpenCV (cv2), para trabalhar com a manipulação, processamento, de imagens, Matplotlib, para trabalhar com a exibição de imagens e com o Scipy.ndimage, para gerar top-hat.

-----Prova-----

- Começaremos importando a imagem, passando o caminho de onde ela se encontra.

```
imagem = cv2.imread('.\\Prova\\arroz.tif', cv2.CV_LOAD_IMAGE_GRAYSCALE)
```

- Aplicação do threshold direto na imagem original, para compararmos os resultados da aplicação direta e após a aplicação do top-hat.

```
retorno, imagem_threshold = cv2.threshold(imagem, 30, 255, cv2.THRESH_OTSU)
```

- Criando elemento estruturante circular de tamanho 60x60.

```
elemento_estruturante = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (60, 60))
```

- Realizando a abertura passando a imagem e o elemento estruturante como parâmetro.
Estamos realizando a abertura para poder utiliza-la na aplicação do top-hat.

```
abertura = mm.grey_opening(imagem, structure=elemento_estruturante)
```

- Realizando o Top-Hat
```
tophat = imagem - abertura
```

- Por fim, aplicando o threshold na imagem após ter sido aplicado o Top-Hat

```
retorno, opening_th = cv2.threshold(tophat, 30, 255, cv2.THRESH_OTSU)
```
- Para exibir a imagem em uma formatação especial foi utilizado o plt.subplot.

```
plt.subplot(2, 3, 1), plt.imshow(imagem, cmap='gray')
plt.title('Imagem Original'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 2), plt.imshow(imagem_threshold, cmap='gray')
plt.title('Imagem Threshold'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 4), plt.imshow(abertura, cmap='gray')
plt.title('Imagem Aberta'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 5), plt.imshow(tophat, cmap='gray')
plt.title('Imagem TopHat'), plt.xticks([]), plt.yticks([])
plt.subplot(2, 3, 6), plt.imshow(opening_th, cmap='gray')
plt.title('Imagem Final'), plt.xticks([]), plt.yticks([])
plt.show()
```

-----RESULTADO-----

![](https://github.com/VCampanari/PDI/blob/master/Prova/arroz_resultado.JPG)

-----REFERÊNCIAS-----

http://docs.opencv.org/2.4/modules/imgproc/doc/filtering.html?highlight=morphologyex#Ptr<FilterEngine>%20createLinearFilter(int%20srcType,%20int%20dstType,%20InputArray%20kernel,%20Point%20_anchor,%20double%20delta,%20int%20rowBorderType,%20int%20columnBorderType,%20const%20Scalar&%20borderValue)
http://docs.opencv.org/2.4/doc/tutorials/imgproc/erosion_dilatation/erosion_dilatation.html
https://docs.scipy.org/doc/scipy-0.18.1/reference/generated/scipy.ndimage.black_tophat.html#scipy.ndimage.black_tophat
