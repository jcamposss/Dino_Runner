# Dino Runner

Jogo 2D no estilo do dinossauro do Chrome, feito em Python com OpenGL. Projeto acadêmico de computação gráfica.

![Cenário do jogo](background.png)

## Como rodar

Requer Python 3.8 ou superior.

```bash
pip install PyOpenGL Pillow
python dino2.py
```

As imagens (`background.png`, `Dino.png`, `Dino2.png`, `cacto.png`, `passaro.png`) precisam estar na mesma pasta do código.

## Controles

| Tecla | Ação |
|---|---|
| Clique | Começar, ou reiniciar após o Game Over |
| ↑ | Pular (desvia do cacto) |
| ↓ | Abaixar (desvia do pássaro) |
| Enter | Pausar, continuar ou reiniciar |

## Regras

- Você começa com 3 vidas; cada colisão tira uma.
- Cada obstáculo evitado soma pontos.
- Os obstáculos ficam mais rápidos com o tempo.

Mais detalhes no arquivo `Informações para execução do jogo 2D.txt`.
