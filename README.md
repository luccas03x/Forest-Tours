<h1 align="center">🌳 Tour de Florestas</h1>

<p align="center">
  O site de uma agência fictícia de turismo, com um slider que leva você por florestas de cinco lugares do mundo.
</p>

<p align="center">
  <a href="https://luccas03x.github.io/Forest-Tours/"><strong>Acessar o site »</strong></a>
</p>

<p align="center">
  <img alt="Prévia do site: os slides da China, do Japão e da Sérvia, com metade da foto desfocada e o nome do lugar dividido entre as duas metades" src="./readme/banner.jpg" width="100%">
</p>

## 📌 Sobre

Esse é um site feito só com HTML, CSS e JavaScript, sem nenhuma biblioteca de slider. Fiz ele em 2024, acompanhando o vídeo [**How To Create A Website Using HTML CSS & Javascript**](https://www.youtube.com/watch?v=KOJ8RT-NxHg), do canal **Codehal**.

São cinco destinos: **China, Japão, África, Brasil e Sérvia**. Em cada slide, metade da foto fica desfocada e o nome do lugar é dividido no meio. Na parte desfocada, as letras funcionam como um recorte, e dá para ver a floresta nítida por dentro delas.

Para trocar de destino, é só clicar nas setas do canto inferior direito. ⬅️➡️

## ✨ Funcionalidades

- Slider com cinco florestas, que volta para a primeira depois da última
- Nome do lugar com a floresta aparecendo por dentro das letras
- Textos que entram pelos dois lados da tela a cada troca de slide
- Botão "Mais Detalhes", que abre os passeios daquele destino no Tripadvisor
- Efeitos ao passar o mouse nos botões e nas redes sociais

## 🛠️ Tecnologias

- HTML
- CSS
- JavaScript
- Boxicons (ícones)
- Google Fonts (fonte Montserrat)
- Git e GitHub
- GitHub Pages (hospedagem)

## 🧠 O que eu aprendi

- Fazer um slider do zero, guardando o número do slide atual numa variável
- Voltar para o começo quando os slides acabam, e para o último quando se volta do primeiro
- Percorrer os slides com `forEach` e mostrar só o atual com a classe `active`
- Desfocar o que está atrás de um elemento com `backdrop-filter`
- Recortar o texto no fundo desfocado com `mask-clip` e `mask-composite`
- Dar volume às letras juntando várias sombras no `text-shadow`
- Fazer a foto cobrir a tela toda sem distorcer com `object-fit: cover`

## 🙏 Créditos

Esse é um projeto de estudo feito acompanhando o [vídeo](https://www.youtube.com/watch?v=KOJ8RT-NxHg) do **Codehal** no YouTube, de onde veio o layout.

Os ícones são do [Boxicons](https://boxicons.com/) e a fonte Montserrat é do [Google Fonts](https://fonts.google.com/specimen/Montserrat).
