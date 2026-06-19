# 🏀 Prancheta Tática — Basquete

**🇧🇷 Português** · [🇺🇸 English](README.en.md)

Quadro tático de basquete que roda 100% no navegador. Posicione os dois times e a bola, arraste as peças pela quadra, grave quadros e reproduza a jogada animada — tudo em um único arquivo HTML, sem instalação, sem servidor e sem internet.

![Demonstração da prancheta tática em ação](example/example.gif)

---

## ✨ Funcionalidades

- **5 jogadores por time + 1 bola** — limites fixos, como no basquete de verdade (5×5).
- **Arraste livre** — mova qualquer peça com o **mouse** ou com o **toque** (mobile). No celular, basta segurar o dedo na peça, deslizar e soltar onde quiser.
- **Gravação de jogada** — posicione as peças e grave um quadro; mova de novo, grave outro. A jogada vai sendo montada quadro a quadro.
- **Reprodução animada** — no play, as peças se movem suavemente de um quadro ao próximo por **interpolação linear**.
- **Controle de velocidade** (0.5× a 2×) e **repetição em loop**.
- **Linha do tempo** com seek e lista de quadros (clicável e removível).
- **Quadra com marcações realistas** — linha de 3 pontos (com os trechos retos dos cantos + arco centrado na cesta), garrafão proporcional, círculos de lance livre, tabela e aro.
- **Responsivo** — menu lateral retrátil e botão de gravar próximo à quadra, pensado para uso no celular.

---

## 🛠️ Tecnologias

- **HTML + CSS + JavaScript (Vanilla)** — sem frameworks.
- **Quadra desenhada em SVG** — geração dinâmica dos elementos via `createElementNS`.
- **Arquivo único** (`prancheta-basquete.html`) — todo o CSS e JS estão embutidos.
- **Zero dependências externas** — funciona **offline**, sem nenhuma chamada de rede.

---

## ▶️ Como usar

Não precisa de build, npm ou servidor. Basta:

1. Baixar o arquivo `prancheta-basquete.html`.
2. Abrir no navegador (duplo clique se estiver no pc).

E está pronto pra usar.

---

## 🧩 Desafios técnicos enfrentados

Os pontos que deram mais trabalho — e como foram resolvidos:

- **Geometria da quadra em SVG (linha de 3 pontos):** a primeira versão era um arco puro de uma linha de fundo à outra, parecendo uma área de futsal. A versão real exigiu reconstruir a linha de 3 oficial: dois **trechos retos nos cantos** que viram um **arco centrado na cesta**, calculando o ponto onde a reta encontra o arco com `√(r² − dy²)` e desenhando as duas metades espelhadas com o `sweep-flag` correto.

- **Bug de scroll com muitos quadros (flexbox):** com 50+ quadros gravados, o `justify-content: center` do container cortava o topo da área rolável — dava pra descer, mas não voltar a subir até a quadra. Corrigido com `justify-content: safe center` (centraliza quando cabe, alinha ao topo quando transborda) e limitando a altura da lista de quadros, que passou a rolar dentro da própria caixa.

- **Arraste por toque no mobile:** ao arrastar uma peça no celular, a página rolava/dava zoom junto. A solução foi chamar `preventDefault()` no `touchmove` **apenas enquanto** uma peça está sendo arrastada, mantendo o gesto fluido sem travar a navegação normal.

- **Proporção da quadra:** o garrafão estava mais largo do que comprido (invertido em relação ao real); ajustado para a proporção correta (mais comprido que largo).

- **Regras do domínio:** garantir os limites de 5 jogadores por time e 1 bola, com feedback ao usuário ao tentar ultrapassar.

---

## 🚧 Melhorias futuras

- **📱 Virar um aplicativo de celular:** evoluir da página web para um app instalável (Android/iOS) — começando como PWA e, depois, um app nativo. **Visão:** se tornar a ferramenta principal dos técnicos para montar, salvar e compartilhar jogadas direto da beira da quadra.
- **Persistir jogadas:** salvar/exportar as jogadas (localStorage ou arquivo) para reabrir e levar para os jogos.
- **Otimizar o render:** hoje as peças são recriadas a cada movimento; dá pra atualizar apenas a posição da peça arrastada.
- **Embutir a fonte:** incluir a tipografia no próprio arquivo para um visual idêntico em qualquer aparelho, mantendo o projeto offline.

---

Feito com JavaScript puro. 🏀
