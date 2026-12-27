# Projetos Web

Sites e mini jogos que fiz estudando front-end em 2022: páginas institucionais em HTML e CSS, landing pages com Bootstrap e jogos simples em JavaScript. Vários são exercícios de cursos online refeitos por mim.

![Alguns dos projetos](docs/images/capa.png)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-4-7952B3?logo=bootstrap&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)

## Índice

| Pasta | Projeto | Tipo |
|---|---|---|
| [Proj01](Proj01/) | Site da faculdade fictícia UNES, com páginas Home, Quem somos e Contato | HTML e CSS |
| [Proj02](Proj02/) | Site de uma modelo, com Biografia, Campanhas e Contato | HTML e CSS |
| [Proj03](Proj03/) | TecBlog: blog de tecnologia com posts, barra lateral e categorias | HTML e CSS |
| [Proj04](Proj04/) | Tela de login com foto de fundo | HTML e CSS |
| [Proj05](Proj05/) | Notícias Cidade: portal de notícias com menu de editorias e páginas Brasil, Internacional e Fotos | HTML e CSS |
| [Proj06](Proj06/) | Chalé Hotel: página de hotel com destaques de apartamento, restaurante e piscina | HTML e CSS |
| [Proj07](Proj07/) | Página com efeito parallax em seis fotos | HTML e CSS |
| [Proj08](Proj08/) | Página pessoal de desenvolvedora com ilustrações | HTML e CSS |
| [Proj09](Proj09/) | Museu Nacional: página com vídeo do YouTube, mapa do Google e formulário de visita | HTML e CSS |
| [Proj10](Proj10/) | TinDog: landing page de um "Tinder para cachorros" | Bootstrap 4 |
| [Proj11](Proj11/) | Finans: landing page de app de finanças pessoais | Bootstrap 4 |
| [Proj12 - PIG GAME](Proj12%20-%20PIG%20GAME/) | Pig Game: dois jogadores rolam o dado e acumulam pontos; tirar 1 zera a rodada e passa a vez; vence quem chega a 100 | JavaScript |
| [Proj13](Proj13/) | Dicee: cada recarga sorteia um dado por jogador e mostra quem venceu | JavaScript |
| [Proj14 -GUESS MY NUMBER](Proj14%20-GUESS%20MY%20NUMBER/) | Guess My Number: adivinhe o número de 1 a 20 com pontuação e recorde | JavaScript |
| [Proj15 - LangGuessr](Proj15%20-%20LangGuessr/) | Script de terminal que tenta descobrir o idioma de um texto com `franc` e `langs` | Node.js |
| [Proj16 - Drum Kit](Proj16%20-%20Drum%20Kit/) | Bateria no navegador: clique ou aperte W, A, S, D, J, K, L para tocar cada peça | JavaScript |

## Telas

### Sites em HTML e CSS

| | |
|---|---|
| ![UNES](docs/images/proj01.png) **Proj01** · UNES | ![Anna Bella](docs/images/proj02.png) **Proj02** · Site de modelo |
| ![TecBlog](docs/images/proj03.png) **Proj03** · TecBlog | ![Login](docs/images/proj04.png) **Proj04** · Tela de login |
| ![Notícias Cidade](docs/images/proj05.png) **Proj05** · Notícias Cidade | ![Chalé Hotel](docs/images/proj06.png) **Proj06** · Chalé Hotel |
| ![Parallax](docs/images/proj07.png) **Proj07** · Parallax | ![Página pessoal](docs/images/proj08.png) **Proj08** · Página pessoal |

**Proj09** · Museu Nacional

![Museu Nacional](docs/images/proj09.png)

### Landing pages com Bootstrap

| | |
|---|---|
| ![TinDog](docs/images/proj10.png) **Proj10** · TinDog | ![Finans](docs/images/proj11.png) **Proj11** · Finans |

### Jogos em JavaScript

| | |
|---|---|
| ![Pig Game](docs/images/proj12.png) **Proj12** · Pig Game no meio de uma partida | ![Dicee](docs/images/proj13.png) **Proj13** · Dicee |
| ![Guess My Number](docs/images/proj14.png) **Proj14** · Guess My Number | ![Drum Kit](docs/images/proj16.png) **Proj16** · Drum Kit |

## Como abrir

Os projetos 01 a 14 e o 16 são páginas estáticas: abra o `index.html` (no Proj13, o `dicee.html`) no navegador. Bootstrap, fontes, ícones, vídeo e mapa vêm de CDN, então é preciso internet.

O vídeo do YouTube no Proj09 só carrega quando a página é servida por HTTP. Um jeito rápido:

```bash
git clone https://github.com/felipearian/Projetos_Web.git
cd Projetos_Web
python -m http.server 8000
# abra http://localhost:8000/Proj09/
```

O Proj15 roda no terminal (a pasta `node_modules` já está no repositório):

```bash
cd "Proj15 - LangGuessr"
node index.js
```

O texto analisado está fixo no `index.js`. Com a frase em inglês que está lá hoje, o `franc` devolve o código `zyb`, que o `langs` não conhece, e o script para com erro. Trocando por um texto mais longo, por exemplo em português, ele responde o idioma.
