# Pac-Man

Recriação do clássico Pac-Man em JavaScript puro com HTML5 Canvas, sem dependências externas.

## Tecnologias
- HTML5
- CSS3
- JavaScript
- Canvas 2D

## Como executar
1. Clone ou baixe este repositório.
2. Abra o arquivo `index.html` em um navegador moderno.

Não é necessário instalar dependências nem iniciar um servidor local.

## Controles
- **Setas ou WASD:** movimentar o Pac-Man.
- **Espaço:** pausar ou continuar.
- **Botões na tela:** movimentar e pausar em celulares e tablets.
- **Enter:** iniciar uma nova partida após Game Over ou avançar para a próxima fase após vencer.

## Recursos
- Labirinto com pílulas e superpílulas.
- Quatro fantasmas com alvos e comportamentos distintos.
- Alternância entre modos de perseguição e dispersão.
- Modo assustado com tempo limitado.
- Túnel lateral, colisões, vidas e pontuação.
- Progressão de fases com restauração das pílulas.
- Interface adaptável para telas menores.
- Mensagens de estado acessíveis com região `aria-live`.

## Estrutura
```text
.
├── index.html # Estrutura, HUD, Canvas e controles por toque
├── style.css  # Layout responsivo e apresentação
└── game.js    # Simulação, regras, IA, entrada e renderização
```

## Arquitetura
O tabuleiro é organizado em tiles. As entidades mantêm coordenadas de grade e progresso de movimento para permanecer alinhadas aos corredores. O desenho é realizado no Canvas 2D e atualizado pelo ciclo de animação do navegador.

O mapa original é preservado como referência para que cada nova fase restaure corretamente as pílulas. A pontuação e as vidas são mantidas ao avançar de fase.

## Personalização
- O mapa e seus códigos estão definidos em `game.js`.
- Os alvos e comportamentos dos fantasmas estão centralizados nas funções de IA.
- As cores, dimensões visuais e pontos de quebra responsivos ficam em `style.css`.

## Verificações
Ainda não existe suíte automatizada no projeto. Antes de publicar, valide manualmente:
1. Movimento pelas setas, WASD e controles por toque.
2. Bloqueio de paredes, túneis e colisões com fantasmas.
3. Coleta de pílulas e superpílulas e atualização da pontuação.
4. Pausa e retomada pelo teclado e pelo botão.
5. Perda de vida, Game Over e reinício.
6. Vitória, avanço de fase e restauração das pílulas.
7. Exibição em telas estreitas e navegação por foco do teclado.

## Histórico de modernização
As melhorias são desenvolvidas na branch `portfolio/improvements-2026-12`. A branch `main` é preservada até autorização explícita para integração.
