<div align="center">

# 🍄 SUPER COMBINATÓRIA

**Quiz de Análise Combinatória em estilo plataforma retrô 8-bit**

Um jogo educativo para a sala de aula: 10 fases, 10 perguntas, resolução passo a passo e muita moeda.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Web Audio API](https://img.shields.io/badge/Web%20Audio%20API-8E44FF?style=for-the-badge)

### [▶ JOGAR AGORA](https://leonardodamascenodev.github.io/supermario-combinatoria/)

![Tela inicial](docs/tela-inicial.png)

</div>

---

## 📖 Sobre o projeto

**Super Combinatória** é um quiz interativo sobre **Análise Combinatória** (nível Ensino Médio) inspirado nos jogos de plataforma clássicos. A turma acompanha o herói **Pixo** por um mundo de 10 fases. Cada fase é uma pergunta, e cada resposta vira uma animação: pular no bloco **?** e pegar a moeda, ou tomar dano e perder uma vida.

O jogo foi pensado para ser **projetado em sala de aula**: cores vibrantes, alto contraste, botões grandes e textos legíveis à distância.

Tudo fica em **um único arquivo HTML**: não precisa instalar nada nem rodar servidor. Os sons e a música são gerados em tempo real pelo navegador com a Web Audio API, sem nenhum arquivo de áudio.

## 🎬 Gameplay

<div align="center">

![Gameplay: acerto com moeda, transição pelo cano e erro com dano](docs/gameplay.gif)

*Acerto com moeda → entrada no cano → mapa → nova fase → erro com dano e resolução*

</div>

## 👥 Grupo

| Integrante |
|---|
| Integrante 1 | Leonardo Correia Damasceno |
| Integrante 2 | Vitor dos Santos Gonçalves da Silva |
| Integrante 3 | Heloisa Gigliott Sorocca |
| Integrante 4 | Ana Vitória Napoli Sigole |

## 🎮 Como jogar

1. Abra o jogo e clique em **▶ START / JOGAR**.
2. O herói aparece no **mapa** e entra na fase.
3. Leia a pergunta e escolha uma das **4 alternativas** em até **60 segundos**.
4. Veja a **resolução passo a passo** e clique em **PRÓXIMA FASE**.
5. Depois das 10 fases, o herói chega ao **castelo** e aparece o placar final.

### ⌨️ Atalhos (ótimos para o professor no projetor)

| Tecla | Ação |
|:---:|---|
| `1` `2` `3` `4` ou `A` `B` `C` `D` | Responder |
| `Enter` / `Espaço` | Começar / avançar |
| `P` ou `Esc` | Pausar o cronômetro |
| `M` | Liga/desliga a música |
| `S` | Liga/desliga os efeitos sonoros |
| `F` | Tela cheia |

## ✨ Funcionalidades

- 🏠 **Tela inicial animada** com nuvens, canos, blocos **?**, logo colorido e o nome do grupo
- 🗺️ **Mapa de progressão** com 10 fases (1-1 até o Castelo Final na 1-10), marcando acertos ✔ e erros ✖
- 🎬 **Transições animadas**: o herói corre, sobe no cano verde e entra nele, com transição em círculo e a tela "FASE 1-X"
- 📊 **Barra no topo (HUD)** com grupo, pontos, moedas, vidas, fase e **cronômetro de 60s**, com alerta visual e sonoro nos últimos 10 segundos
- 🔀 **Alternativas embaralhadas** a cada partida
- ✅ **Acertou?** O herói pula, bate no bloco **?** e sai uma moeda. A pontuação é de 1000 pontos mais um bônus de tempo
- ❌ **Errou ou o tempo acabou?** Animação de dano, a tela pisca e o jogo mostra a resposta certa
- 📝 **Resolução passo a passo** depois de toda pergunta, com uma dica sobre o erro mais comum
- 💚 **1UP**: ganha 1 vida extra a cada 3 acertos seguidos
- 🌅 **Cenário que muda** ao longo do jogo: dia → pôr do sol → noite → castelo
- 🏰 **Final no castelo**: o herói abaixa a bandeira, entra no castelo, e o jogo solta fogos, confete e uma fanfarra
- 🏆 **Placar final** com estrelas, classificação, aproveitamento e o resultado de cada fase
- ⏸️ **Pausa**, para o professor explicar no meio da pergunta
- ✏️ **Editor de nomes** dentro do jogo (fica salvo no navegador)
- 📱 **Responsivo**: funciona em projetor 16:9, 4:3, notebook e celular

## 📚 Conteúdo pedagógico

10 perguntas inéditas, da mais fácil para a mais difícil, cobrindo os quatro pilares da Análise Combinatória:

| Fase | Tema | Assunto |
|:---:|---|---|
| 1-1 | Princípio Fundamental da Contagem | Montagem de combos |
| 1-2 | Princípio Fundamental da Contagem | Senhas com restrição (1º dígito ≠ 0) |
| 1-3 | Permutação | Anagramas que começam por vogal |
| 1-4 | Permutação com repetição | Anagramas de BANANA |
| 1-5 | Arranjo | Pódio de uma corrida |
| 1-6 | Combinação | Escolha de equipe |
| 1-7 | Combinação + PFC | Comissão com meninas e meninos |
| 1-8 | Permutação | Pessoas sempre juntas (método do bloco) |
| 1-9 | Combinação | Diagonais de um octógono |
| 1-10 🏰 | Combinação | "Pelo menos um" (complementar) |

### 🏅 Classificações

| Acertos | Título |
|:---:|---|
| 10 | ⭐⭐⭐ Mestre da Combinatória |
| 8–9 | ⭐⭐⭐ Guardião dos Arranjos |
| 6–7 | ⭐⭐ Explorador das Permutações |
| 4–5 | ⭐ Aprendiz do Fatorial |
| 0–3 | Recruta do Reino da Contagem |

## 📸 Capturas de tela

| Pergunta | Resolução |
|:---:|:---:|
| ![Pergunta](docs/pergunta.png) | ![Resolução](docs/resolucao.png) |
| **Mapa de fases** | **Placar final** |
| ![Mapa](docs/mapa.png) | ![Placar final](docs/placar-final.png) |

## 🚀 Como executar

**Opção 1: direto no navegador**

Baixe o `index.html` e dê dois cliques. Pronto!

**Opção 2: clonando o repositório**

```bash
git clone https://github.com/leonardodamascenodev/supermario-combinatoria.git
cd supermario-combinatoria
# abra o index.html no navegador
```

**Opção 3: GitHub Pages**

Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`. O jogo fica disponível em `https://leonardodamascenodev.github.io/supermario-combinatoria/`.

> 💡 **Dica:** com internet, o jogo carrega as fontes pixeladas (Google Fonts) e o efeito de confete. Sem internet ele funciona normalmente, só que com uma fonte alternativa e fogos mais simples.

## 🛠️ Personalização

Todo o conteúdo editável fica no começo do `<script>`, dentro do `index.html`:

```js
const CONFIG = {
  gameName: "SUPER COMBINATÓRIA",
  groupName: "GRUPO 1",
  members: ["Integrante 1", "Integrante 2", "Integrante 3", "Integrante 4"],
  timePerQuestion: 60,   // segundos por pergunta
  startLives: 5
};
```

Para **trocar ou criar perguntas**, edite o array `QUESTIONS`. A **primeira alternativa é sempre a correta**, e o jogo embaralha as opções sozinho:

```js
{ tag: "comb",                       // pfc | perm | arr | comb
  q: "Texto da pergunta...",
  options: ["correta", "errada 1", "errada 2", "errada 3"],
  steps: ["Passo 1...", "Passo 2...", "Resposta final."],
  tip: "Dica sobre o erro mais comum."
}
```

## 🧩 Tecnologias

| Tecnologia | Uso |
|---|---|
| **HTML5 + CSS3** | Estrutura, cenários, blocos, canos e animações com keyframes |
| **JavaScript puro** | Lógica do jogo, cronômetro, pontuação e fluxo das telas |
| **Web Animations API** | Pulo, corrida, entrada no cano, bandeira e transição em círculo |
| **SVG** | Personagem em pixel art, gerado a partir de uma matriz de caracteres |
| **Web Audio API** | Efeitos sonoros e música 8-bit sintetizados em tempo real |
| [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) e [Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans) | Fontes retrô (Google Fonts) |
| [canvas-confetti](https://github.com/catdad/canvas-confetti) | Confete da tela final |

### 🔊 Como funciona o som

Nenhum arquivo de áudio é usado. Cada som é sintetizado com **osciladores** (ondas quadrada, triangular e dente-de-serra) e **ruído branco**, com envelope de volume e variação de frequência. A música de fundo usa um **sequenciador com agendamento antecipado** (*lookahead scheduling*), que mantém o ritmo estável mesmo durante as animações.

## 📁 Estrutura

```
supermario-combinatoria/
├── index.html        # o jogo completo (HTML + CSS + JS)
├── README.md
├── .nojekyll         # GitHub Pages serve os arquivos como estão
└── docs/             # imagens usadas no README
    ├── gameplay.gif
    ├── tela-inicial.png
    ├── pergunta.png
    ├── resolucao.png
    ├── mapa.png
    └── placar-final.png
```

## ⚠️ Aviso

Projeto escolar, sem fins lucrativos, **inspirado** no estilo dos jogos de plataforma clássicos. O personagem, a música, os efeitos sonoros e os gráficos são **originais**. O projeto não tem vínculo nem afiliação com a Nintendo ou qualquer marca registrada.

---

<div align="center">

Feito com ☕ e muito fatorial por **Grupo 1**

[github.com/leonardodamascenodev](https://github.com/leonardodamascenodev)

</div>
