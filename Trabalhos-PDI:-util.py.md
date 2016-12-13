Trabalhos Processamento Digital de Imagens - Mestrado UEM
Prof. Franklin Cesar Flores

O util.py foi criado para servir como biblioteca base para os demais trabalhos da matéria.
Seu objetivo é evitar a repetição de códigos ao exibir o resultado dos códigos.

- A util.py exibi as imagens (cv2.imshow), ajustando a janela (resizeWindow) em suas dimensões (imagem.shape), e se necessário aguardar um tempo durante a exibição (time.sleep).

```python
def exibir_imagem(nome, imagem, duracao=0):
    cv2.namedWindow(nome, cv2.WINDOW_NORMAL)
    cv2.resizeWindow(nome, imagem.shape[1], imagem.shape[0])
    cv2.imshow(nome, imagem)

    # Aguardar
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