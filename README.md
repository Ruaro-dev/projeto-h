# Turno da Meia-Noite

Jogo de sobrevivência no navegador: aguente da meia-noite às 6h no escritório da Brinquedoteca Corda & Cia enquanto os bonecos andam pela loja.

Abra `index.html` no navegador para jogar. Não precisa instalar nada.

São 3 noites: Noite 1, Noite 2 e a Noite Especial. No menu, **Escolher Noite** deixa jogar qualquer uma e mostra os animatronics dela antes de começar.

## Controles
- **Q / E**: abrir e fechar as portas da esquerda e da direita
- **A / D** (segurar): acender a luz da porta
- **Espaço** ou a barra de baixo: subir e descer as câmeras
- **1 a 0**: escolher a câmera (ou clicar no mapa)
- Mouse nas bordas da tela: olhar para os lados
- **Esc / P**: pausar (o jogo também pausa sozinho se você trocar de aba)
- **M**: ligar/desligar o som
- **F**: tela cheia
- Funciona com toque: toque nos botões e segure o dedo nas bordas para olhar para os lados

## Personagens
| Nome | Comportamento |
|---|---|
| Alex | Anda pelo lado oeste e chega na porta esquerda |
| Samuel | Anda pelo lado leste (Banheiros e Cozinha, onde faz barulho de panelas) e chega na porta direita |
| Ruaro | Fica no Depósito (CAM 04). Avança quando você não olha as câmeras e depois corre pelo Corredor Oeste |
| Michel | Só sai da vitrine depois dos outros dois e só anda com as câmeras abaixadas (dá uma risada a cada passo). Vai pelo lado leste até o Canto Leste e entra pela porta direita se ela estiver aberta enquanto você olha outra câmera. Quando a energia acaba, a cabeça dele aparece piscando na porta esquerda |

**Noite 3 (especial):** só o Alex e o Michel estão ligados, com visual novo e bem mais rápidos.

Portas, luzes e câmeras gastam energia. Se um boneco entrar enquanto a porta está aberta, os botões daquele lado param de funcionar e ele ataca quando você abaixar as câmeras.

## Personalizar
No começo do `index.html`:
- `CHARS`: nomes e cores dos personagens
- `AI`: dificuldade de cada personagem por noite (0 a 20)
- `PATHS`: caminho de cada personagem pelas salas
- `HOUR_SECONDS`: duração de cada hora
- `drawChar`: o desenho de cada personagem
- Imagens das noites 2 e 3: em `personagens.js`, com o mesmo nome + `2` ou `3` (ex: `alex2`, `alex3_porta`)
