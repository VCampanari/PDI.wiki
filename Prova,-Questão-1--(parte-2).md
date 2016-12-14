-----Prova_teste-----

- Começaremos importando a imagem, passando o caminho de onde ela se encontra.

```
imagem = cv2.imread('.\\Prova\\digital.jpeg', cv2.CV_LOAD_IMAGE_GRAYSCALE)
```

OBS: o for e o max serão explicados ao final

- Começaremos aplicando a Transformada de Fourier no domínio da frequência _(np.fft.fft2)_. Traremos o componente de frequência zero (comenponete dc) ao centro da imagem _(np.fft.fftshift)_ e encontraremos o o espectro de fourier através das funções da biblioteca numpy.

```
max = 4
for n in range(1, max):
    fourier = np.fft.fft2(imagem)
    componente_dc = np.fft.fftshift(fourier)
    espectro_fourier = 20 * np.log(np.abs(componente_dc))
```

- Deixaremos a mascara (filtro) a ser aplicado do mesmo tamanho da imagem. E nesta mesma linha de código passaremos o valor para n.

```
    mascara = p.filtro_passa_alta_butterworth((imagem.shape[1], imagem.shape[0]), 50, n)
    componente_dc = mascara * componente_dc
```
- Voltaremos o componente dc e aplicaremos a transformada inversa de Fourier

```
    retorno_componente_dc = np.fft.ifftshift(componente_dc)
    inversa_fourier = np.fft.ifft2(retorno_componente_dc)
    inversa_fourier = np.abs(inversa_fourier)
```

- Por fim, aplicaremos o thresholde obteremos a imagem final.

```
    imagem_final = t3.aplicar_threshold(inversa_fourier, 1)
```

- Para exibir a imagem em uma formatação especial foi utilizado o plt.subplot.
E será utilizado o for para exibir X número de vezes, determinado pela variável max, valores diferentes do filtro e do threshold. Com essa repetição, pudemos enxergar diferentes resultados, onde podemos procurar/testar qual seria o valor do filtro que traz melhores resultados. 

```
    plt.subplot(max, 5, (n-1)*5+1), plt.imshow(imagem, cmap='gray')
    plt.title("Imagem de entrada N:{}".format(n)), plt.xticks([]), plt.yticks([])
    plt.subplot(max, 5, (n-1)*5+2), plt.imshow(espectro_fourier, cmap='gray')
    plt.title('Transformada de Fourier'), plt.xticks([]), plt.yticks([])
    plt.subplot(max, 5, (n-1)*5+3), plt.imshow(mascara, cmap='gray')
    plt.title('Filtro Passa Alta Butterworth'), plt.xticks([]), plt.yticks([])
    plt.subplot(max, 5, (n-1)*5+4), plt.imshow(inversa_fourier, cmap='gray')
    plt.title('Imagem com filtro'), plt.xticks([]), plt.yticks([])
    plt.subplot(max, 5, (n-1)*5+5), plt.imshow(imagem_final, cmap='gray')
    plt.title('Imagem final'), plt.xticks([]), plt.yticks([])
plt.show()
```

-----RESULTADO-----

![](https://github.com/VCampanari/PDI/blob/master/Prova/digital_resultado.JPG)