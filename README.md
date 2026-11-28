# 🏰 Torre Guardiã

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Status-projeto de estudo](https://img.shields.io/badge/Status-projeto%20de%20estudo-blue?style=flat-square)

[![Jogar agora](https://img.shields.io/badge/%E2%96%B6%20Jogar%20agora-2ea44f?style=for-the-badge)](https://johnsilva90.github.io/Torre-Guarda/)

Jogo de **tower defense idle** feito com **HTML, CSS e JavaScript puro** (sem bibliotecas), roda direto no navegador do PC ou do celular.

<p align="center">
  <img src="docs/screenshot.png" alt="Tela do jogo Torre Guardiã" width="320">
</p>

## 🎮 Como jogar

A torre fica no centro e **atira sozinha** nos inimigos que chegam de todos os lados. Sua missão é sobreviver ao máximo de ondas:

- 💰 **Ouro** dos inimigos derrotados compra melhorias: Dano, Cadência, Vida, Regeneração, Alcance e Ouro por abate
- ⭐ Ao subir de **nível**, escolha 1 entre 3 **poderes**: Tiro Múltiplo, Raio Encadeado, Golpe Crítico, Campo Tóxico, Gelo, Explosivo, Vampirismo, Tornado, Ganância, Tiro Perfurante, Escudo, Meteoro, Dragão e Círculo de Fogo
- 🌟 Cada poder sobe de 1 a 4 estrelas e, na 5ª, vira **MESTRE** (estrela vermelha). Ex.: o Dragão vira um dragão gigante em chamas e o Meteoro faz cair 3 meteoros de uma vez (a Ganância é exceção: vai até 5 estrelas normais, com +10% de ouro garantido por estrela)
- 💰 O ouro de cada inimigo aumenta a cada 5 ondas
- 👹 **Chefão** a cada 30 ondas, cada um mais forte que o anterior
- 🎁 **Recompensa do chefão**: ao derrotá-lo, faça 2 escolhas seguidas: um poder que você já tem vai direto para o nível máximo (**MESTRE**) e outro sobe +1 estrela
- 🌊 Ondas infinitas: +5 inimigos a cada 5 ondas
- ⏩ Velocidade 1x / 2x / 3x e recorde salvo no navegador

## ▶️ Rodar localmente

Baixe o repositório e abra o arquivo `index.html` no navegador. Só isso.

## 🧠 O que pratiquei neste projeto

- **Game loop** com `requestAnimationFrame` (atualizar → desenhar, 60x por segundo)
- Desenho 2D com a **Canvas API**
- Manipulação de **listas de objetos** (inimigos, projéteis, efeitos)
- **Funções** para combate, dano, abates e subida de nível
- Balanceamento com crescimento exponencial (`Math.pow`)
- Interface responsiva com HTML/CSS e `localStorage` para o recorde

## 🛠️ Tecnologias

`HTML5` · `CSS3` · `JavaScript (ES6+)` · `Canvas 2D`

---

Desenvolvido por **John Herbet Silva Trindade**, estudante de Análise e Desenvolvimento de Sistemas. Veja mais projetos no [meu perfil](https://github.com/JohnSilva90).
