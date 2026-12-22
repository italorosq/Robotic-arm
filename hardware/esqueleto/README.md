# Esqueleto

Base, junta, ombro e tampa. O resto do robo, do ombro ate o punho, esta em [`../braco`](../braco).

## Conteudo atual

- `modelos/`: base conica, junta, ombro e tampa, para imprimir
- `img/`: imagens da montagem
- `corpobase.stl` e `acopladorbase.stl`: primeiros arquivos do projeto, guardados como registro

Resumo com imagens: [fases do desenho no Fusion](../../docs/README.md). Video girando:
[robo_girando.mp4](../../docs/video/robo_girando.mp4).

## Objetivo mecanico

- Garantir rigidez estrutural para reduzir vibracao.
- Garantir alinhamento entre eixo do motor, redutor e junta.
- Permitir manutencao e troca de componentes.

## Checklist de passos

- [ ] Validar orientacao de impressao 3D de cada peca.
- [ ] Definir material e preenchimento de impressao.
- [ ] Validar furos, folgas e interferencias.
- [ ] Montar base com fixacao definitiva.
- [ ] Integrar acoplamento com redutor planetario.
- [ ] Registrar revisao mecanica e ajustes de CAD.

## Base cônica no Fusion

Desenhada no arquivo **Robo 5 eixos**, junto com os dois redutores. Cone aberto por dentro, com 4 hastes horizontais curtas
(212 mm de ponta a ponta) e parafusos de 5 mm na mesa. Cada haste tem uma nervura triangular (`t_nervura`) até a parede do cone.

O redutor de 87 mm senta na placa de cima (12 mm) e é preso **por baixo**, por dentro do cone, com 4 M3x12 que fazem rosca
no plástico do fundo dele (entram 8 mm). Cada parafuso entra por uma coluna curta, que desce só 4 mm abaixo da placa (`h_coluna`). O motor passa pela placa e
fica pendurado no vão do cone, livre para fios e placas. Os fios saem por um recorte na borda. A cobertura do sensor ainda não
tem onde prender. O arquivo para imprimir é `modelos/base_cone.stl`.

Todas as medidas são parâmetros do Fusion (`r_cone`, `z_cone`, `r_haste`, `t_haste`, `t_nervura`, `h_coluna` e outros).
Ainda não foi impressa.

## Ombro, junta e tampa no Fusion

No mesmo arquivo **Robo 5 eixos**, em três peças separadas para imprimir:

| Peça | Arquivo | Tamanho | Como apoiar na mesa |
|---|---|---|---|
| junta (azul) | `modelos/junta_ombro.stl` e `.step` | 87 x 87 x 14 mm | lado das cabeças dos parafusos na mesa |
| ombro (amarelo) | `modelos/ombro.stl` e `.step` | 85 x 95 x 96,5 mm | frente (placa do redutor) na mesa |
| tampa Estrela Polar | `modelos/tampa_ombro.stl` e `.step` | 95 x 95 x 9 mm | lado liso na mesa, estrela para cima |

![Montado](img/ombro_montado.png)
![Por trás, com a placa que prende o redutor](img/ombro_por_tras.png)
![Tampa Estrela Polar](img/tampa_polar.png)

Todos os parafusos são M3x12 e fazem rosca no plástico, sem inserto:

| Onde | Qtd | Entra |
|---|---:|---:|
| cone no fundo do redutor de 87 mm, por baixo | 4 | 8 mm |
| tampa do redutor de 87 mm | 6 | 6 mm |
| junta na saída do redutor de 87 mm | 6 | 3,8 mm |
| ombro na junta | 8 | 8 mm |
| ombro no fundo do redutor de 95 mm | 4 | 8 mm |
| tampa do redutor de 95 mm | 6 | 5 mm |
| tampa Estrela Polar no ombro, por fora | 4 | 8 mm |

Na junta, não use parafuso mais longo: um M3x16 bate nas engrenagens.

Ordem de montagem:

1. Parafuse a junta na saída do redutor de 87 mm, por cima.
2. Assente o ombro na junta e aperte os 8 parafusos por cima, com a chave pelos furos de 7 mm do topo do copo. Isso tem de
   ser feito antes de pôr o motor.
3. Ponha o redutor de 95 mm, já com o motor, pela frente, e aperte os 4 parafusos por trás, por dentro do copo. A chave precisa
   de uns 100 mm.
4. Passe os fios pelo recorte de baixo da tampa Estrela Polar e aperte os 4 parafusos dela por fora. Entre o motor de 60 mm e a
   tampa sobram 25 mm para o sensor e os fios.

Conferido no Fusion: nenhuma interferência com os redutores, o cone e um motor de 42,3 x 60 mm, e chave de 6 mm livre em todos os
parafusos do ombro e da junta.

Giro, também só no Fusion: a base gira 360 graus com 1 mm de folga entre a junta e o anel preto (os fios não entram nessa
conta). A saída do ombro gira livre. Um braço reto de teste, de 60 x 40 mm, só bate apontado para baixo: com 150 mm de alcance,
a até 10 graus da vertical, no cone; com 200 mm, a até 30 graus, no cone ou na mesa. O sensor ainda não tem suporte. Nada foi impresso nem testado com carga.

