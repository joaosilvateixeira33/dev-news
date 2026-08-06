📰 DevNews

O DevNews é um portal de notícias sobre tecnologia desenvolvido para praticar os conhecimentos do curso de HTML5 e CSS3 do Curso em Vídeo.

O projeto foi construído seguindo a estratégia Mobile First, começando pelo layout para celulares e adicionando adaptações para tablets e computadores por meio de Media Queries.

O projeto apresenta uma notícia principal em destaque e uma seção com cards de notícias sobre:

Inteligência Artificial

Programação Web

Segurança Digital

Robótica

Mercado de Tecnologia

🚀 Funcionalidades

Layout responsivo com Mobile First

Menu hambúrguer para dispositivos móveis

Alteração do ícone entre menu e close

Menu adaptado para telas maiores

Cards organizados em colunas com inline-block

Imagens responsivas

Cards com largura e altura padronizadas

Uso de Media Queries para diferentes tamanhos de tela

Conteúdo centralizado com margin: auto

Paleta de cores criada com variáveis CSS

🛠️ Tecnologias utilizadas

HTML5

CSS3

JavaScript

Google Material Symbols

Google Fonts

🎨 Fontes

Poppins — utilizada nos títulos

Inter — utilizada nos textos e demais elementos

🎨 Paleta de cores

:root {
    --color-background: #0F172A;
    --color-card: #1E293B;
    --color-primary: #2563EB;
    --color-emphasis: #22D3EE;
    --color-secondary: #8B5CF6;
    --color-text: #F8FAFC;
    --color-text-2: #CBD5E1;
}

📱 Responsividade

O projeto foi desenvolvido seguindo a abordagem Mobile First:

Celulares: notícias organizadas em uma coluna

Tablets: notícias posicionadas lado a lado

Computadores: múltiplos cards por linha

Telas maiores: conteúdo limitado e centralizado

Os cards foram organizados sem utilizar Flexbox ou CSS Grid. Para isso, foram utilizados:

display: inline-block;
vertical-align: top;
width: calc(...);

📂 Estrutura do projeto

dev-news/
├── imagens/
│   ├── noticia-principal.avif
│   ├── card1.webp
│   ├── card2.webp
│   ├── card3.jpg
│   ├── card4.webp
│   ├── card5.webp
│   └── card6.jpg
├── styles/
│   ├── mobile.css
│   └── media-queries.css
├── index.html
└── README.md

💻 Como executar o projeto

Faça o download ou clone este repositório:

git clone URL-DO-SEU-REPOSITORIO

Entre na pasta do projeto:

cd dev-news

Abra o arquivo index.html no navegador.

Também é possível utilizar a extensão Live Server no Visual Studio Code.

🧠 Conceitos praticados

Durante o desenvolvimento foram praticados:

HTML semântico

Variáveis CSS

Seletores CSS

Pseudoclasses

calc()

nth-child()

inline-block

object-fit

margin: auto

Media Queries

Mobile First

Manipulação do DOM

Eventos de clique e redimensionamento da tela

📌 Exemplo do menu responsivo

const items = document.querySelector("#items");
const burguer = document.querySelector("#burguer");

function clickMenu() {
    if (items.style.display === "block") {
        items.style.display = "none";
        burguer.textContent = "menu";
    } else {
        items.style.display = "block";
        burguer.textContent = "close";
    }
}

function changedSize() {
    if (window.innerWidth >= 768) {
        items.style.display = "block";
    } else {
        items.style.display = "none";
        burguer.textContent = "menu";
    }
}

🔮 Melhorias futuras

Criar páginas individuais para cada notícia

Adicionar uma barra de pesquisa

Criar filtros por categoria

Adicionar modo escuro e modo claro

Melhorar a acessibilidade do menu

Publicar o projeto no GitHub Pages

Consumir notícias por meio de uma API

👨‍💻 Autor

Desenvolvido por João Silva.

⭐ Este projeto foi criado para fins de estudo e prática de desenvolvimento Front-end.
