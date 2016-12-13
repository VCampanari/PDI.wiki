Trabalhos Processamento Digital de Imagens - Mestrado UEM
Prof. Franklin Cesar Flores

O util.py foi criado para servir como biblioteca base para os demais trabalhos da matéria.
Seu objetivo é evitar a repetição de códigos ao exibir o resultado dos códigos.

- A util.py exibi as imagens _(cv2.imshow)_, ajustando a janela _(resizeWindow)_ em suas dimensões _(imagem.shape)_, e se necessário aguardar um tempo durante a exibição _(time.sleep)_.

```python
def exibir_imagem(nome, imagem, duracao=0):
    cv2.namedWindow(nome, cv2.WINDOW_NORMAL)
    cv2.resizeWindow(nome, imagem.shape[1], imagem.shape[0])
    cv2.imshow(nome, imagem)

    if duracao:
        cv2.waitKey(5)
        time.sleep(duracao)
    else:
        cv2.waitKey(0)
```

- E destrói a janela após o usuário clicar em alguma tecla.

```
def fechar_imagem(nome):
    cv2.destroyWindow(nome)


def fechar_imagens():
    cv2.destroyAllWindows()
```