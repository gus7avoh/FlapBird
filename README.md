# FlapBird

Jogo inspirado em Flappy Bird, feito em Python com **Pygame**. Guie o pássaro entre os canos e tente bater o seu recorde.

## Funcionalidades

- Tela inicial com a última pontuação e a maior da sessão
- Canos com alturas aleatórias
- Colisão precisa, com máscaras de pixels
- Animação de asas e rotação do pássaro

## Como jogar

| Tecla | Ação |
| --- | --- |
| `Espaço` | Inicia a partida e faz o pássaro voar |

Cada cano ultrapassado vale 1 ponto. A partida termina quando o pássaro bate em um cano, no chão ou no topo da tela.

## Como executar

Pré-requisito: Python 3.

```bash
git clone https://github.com/gus7avoh/FlapBird.git
cd FlapBird
pip install pygame
python main.py
```

Execute o comando dentro da pasta do projeto, porque as imagens e a fonte são carregadas por caminho relativo.

## Estrutura

```text
FlapBird/
├── main.py   # lógica do jogo
├── imgs/     # pássaro, canos, chão e cenários
└── fonts/    # fonte Press Start 2P
```

## Autor

**Gustavo Henrique Alves Maciel** · [GitHub](https://github.com/gus7avoh) · [LinkedIn](https://www.linkedin.com/in/gustavoham/)
