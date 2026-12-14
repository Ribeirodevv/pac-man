# Pac-Man

Recriação do clássico Pac-Man em JavaScript puro com HTML5 Canvas, sem dependências externas.

## Tecnologias
- HTML5
- CSS3
- JavaScript
- Canvas 2D

## Como jogar
Abra `index.html` em um navegador moderno.

**Controles**
- Setas ou WASD: movimentar o Pac-Man.
- Espaço: pausar ou retomar.
- Enter: reiniciar após o fim da partida ou conclusão da fase.

## Recursos
- Labirinto com pílulas e superpílulas.
- Quatro fantasmas com comportamentos distintos.
- Modos de perseguição e dispersão.
- Túnel lateral, vidas, pontuação e fases.
- HUD com estado da partida.

## Estrutura
```text
.
├── index.html # Canvas, HUD e mensagens
├── style.css  # Layout e apresentação
└── game.js    # Simulação, regras, IA e renderização
```

## Arquitetura
O tabuleiro é organizado em tiles. As entidades mantêm coordenadas de grade e progresso de movimento para permanecer alinhadas aos corredores.

## Personalização
- O mapa e seus códigos estão definidos em `game.js`.
- A lógica de escolha de alvos dos fantasmas está centralizada nas funções de comportamento de cada fantasma.

## Testes
Não há suíte automatizada. Teste manualmente movimento, colisões, pontuação, pausa, vidas e reinício.
