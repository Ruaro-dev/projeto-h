# Turno da Meia-Noite

Jogo de sobrevivência no navegador: aguente da meia-noite às 6h no escritório da Brinquedoteca Corda & Cia enquanto os bonecos andam pela loja.

Abra `index.html` no navegador para jogar. Não precisa instalar nada.

## Controles
- **Q / E**: abrir e fechar as portas da esquerda e da direita
- **A / D** (segurar): acender a luz da porta
- **Espaço** ou a barra de baixo: subir e descer as câmeras
- **1 a 0**: escolher a câmera (ou clicar no mapa)
- Mouse nas bordas da tela: olhar para os lados

## Personagens
| Nome | Comportamento |
|---|---|
| Tambor | Anda pelo lado oeste e chega na porta esquerda |
| Lanterna | Anda pelo lado leste e chega na porta direita |
| Ventoinha | Fica no Depósito (CAM 04). Avança quando você não olha as câmeras e depois corre pelo Corredor Oeste |
| Relógio | Aparece quando a energia acaba |

Portas, luzes e câmeras gastam energia. Se um boneco entrar enquanto a porta está aberta, os botões daquele lado param de funcionar e ele ataca quando você abaixar as câmeras.

## Personalizar
No começo do `index.html`:
- `CHARS`: nomes e cores dos personagens
- `AI`: dificuldade de cada personagem por noite (0 a 20)
- `PATHS`: caminho de cada personagem pelas salas
- `HOUR_SECONDS`: duração de cada hora
- `drawChar`: o desenho de cada personagem
