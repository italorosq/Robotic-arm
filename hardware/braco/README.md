# Braço e punho

Do ombro até a saída do último redutor, desenhado no arquivo **Robo 5 eixos** do Fusion. Nada foi impresso nem testado com carga.

| Montado | Por trás |
|---|---|
| <img src="img/braco_montado.jpg" width="330" alt="Robô montado, braço em pé"> | <img src="img/braco_por_tras.jpg" width="330" alt="Robô montado, visto por trás"> |

- **Braço:** 250 mm do eixo do ombro ao eixo do cotovelo.
- **Antebraço:** 200 mm do eixo do cotovelo ao eixo do punho.
- **Tubos:** 60 mm de diâmetro, parede de 3 mm, com colmeia nos dois lados. As faces de cima e de baixo (com o
  braço esticado) e as pontas são lisas, para aguentar a flexão e os parafusos.
- **Alcance:** 515 mm do eixo do ombro até a saída do último redutor, onde vai a garra.

As medidas são parâmetros do Fusion (`l_braco`, `l_antebraco`, `r_tubo`, `t_tubo`, `h_pe`, `h_copo`, `folga_tubo`).

## Peças

| Peça (`modelos/`, em `.stl` e `.step`) | Qtd | Tamanho | Como apoiar na mesa |
|---|---:|---|---|
| `pe_do_braco` | 1 | 64 x 72 x 101 mm | face da saída do redutor na mesa, com suporte sob o pescoço |
| `tubo_do_braco` | 1 | 60 x 60 x 155 mm | em pé |
| `copo_do_cotovelo` | 1 | 73 x 87 x 114 mm | placa do redutor na mesa, com suporte sob o pescoço |
| `pe_do_antebraco` | 1 | 64 x 72 x 101 mm | como o pé do braço |
| `tubo_do_antebraco` | 1 | 60 x 60 x 105 mm | em pé |
| `copo_do_punho` | 1 | 62 x 87 x 114 mm | como o copo do cotovelo |
| `copo_do_giro` | 1 | 95 x 87 x 62 mm | placa do redutor na mesa, com suporte sob o pescoço |
| `tampa_87` | 3 | 87 x 87 x 9 mm | lado liso na mesa, estrela para cima |

Os pés parecem iguais, mas o do braço tem os 6 furos no raio de 25 mm (redutor de 95 mm) e o do antebraço no de 20 mm (redutor
de 87 mm). Tudo é em PETG. Além delas, são mais 3 [redutores de 87 mm](../redutor): cotovelo, punho e giro.

| Junta | Redutor | Motor NEMA 17 | Livre atrás do motor |
|---|---|---|---:|
| cotovelo | 87 mm | 48 mm | 25 mm |
| punho | 87 mm | 23 mm | 39 mm |
| giro | 87 mm | 23 mm | 39 mm |

## Parafusos

No braço e no punho é tudo M3x12, com rosca no plástico, sem inserto. São 84:

| Onde | Qtd | Entra |
|---|---:|---:|
| pé do braço na saída do redutor de 95 mm | 6 | 3,8 mm |
| pé do antebraço e copo do giro nas saídas de 87 mm, 6 em cada | 12 | 3,8 mm |
| pontas dos dois tubos, 6 em cada | 24 | 9 mm |
| copos no fundo dos redutores, 4 em cada | 12 | 8 mm |
| tampa preta dos 3 redutores | 18 | 6 mm |
| tampas Estrela Polar, 4 em cada | 12 | 8 mm |

Nas saídas dos redutores, não use parafuso mais longo: ele bate nas engrenagens.

## Ordem de montagem

![Cotovelo](img/cotovelo.jpg)

1. Parafuse o pé do braço na saída do ombro, com a chave pela boca aberta do pé.
2. Encaixe o tubo no pé e aperte os 6 parafusos em volta. Faça o mesmo com o copo do cotovelo, na outra ponta.
3. Passe os fios por dentro do tubo. A passagem tem 34 mm.
4. Ponha o redutor do cotovelo, já fechado e com o motor, e aperte os 4 parafusos por dentro do copo. Depois feche a tampa.
5. Repita com o pé do antebraço, o tubo e o copo do punho.
6. Parafuse o copo do giro na saída do punho **antes** de pôr o motor nele: a chave entra pelos furos do lado de fora.

<img src="img/punho.jpg" width="560" alt="Punho e giro">

## Conferido no desenho

- Nenhuma peça bate em outra, com os motores no lugar. Os 84 parafusos têm rosca e a chave de 6 mm chega em todos, na ordem acima.
- Os STL são fechados e de um corpo só.
- Giro de cada eixo, com os outros retos:

| Eixo | Gira | O que limita |
|---|---|---|
| ombro | -105 a 105 graus | o antebraço e o punho tocam a mesa |
| cotovelo | -155 a 155 graus | o copo do giro encosta no braço |
| punho | sem limite | os fios |
| giro | sem limite | os fios |

O giro foi conferido de 5 em 5 graus, sem os fios e sem nada preso na ponta. Com o cotovelo a 150 graus e o punho dobrado 90 graus para
o mesmo lado, o copo do giro bate no braço: esse limite tem de entrar no programa. A garra vai diminuir esses giros.

## Carga

Conta com o braço todo esticado na horizontal, com o peso das peças novas estimado para PETG com 65% de material:

| Peso na ponta | Ombro | Cotovelo | Punho |
|---:|---:|---:|---:|
| nada | 7,2 N·m | 2,2 N·m | 0,1 N·m |
| 100 g | 7,8 N·m | 2,5 N·m | 0,3 N·m |
| 200 g | 8,4 N·m | 2,9 N·m | 0,4 N·m |
| 300 g | 9,0 N·m | 3,2 N·m | 0,6 N·m |
| 500 g | 10,2 N·m | 4,0 N·m | 0,9 N·m |
| **limite do motor** | **8,9 N·m** | **6,1 N·m** | **1,9 N·m** |

O peso na ponta é a garra **mais** o objeto, a 100 mm da saída do último redutor. Esticado, o ombro é quem limita: cerca de **280 g** ao
todo. Para mais que isso, trabalhe com o braço dobrado ou ponha mola ou contrapeso no ombro. O limite usa motor de 60 mm no ombro, 48 mm
no cotovelo e 23 mm no punho, com folga para não perder passo. Falta medir com peças impressas.

## Falta

- [ ] Imprimir e testar.
- [ ] Suporte do sensor atrás dos motores.
- [ ] Garra.
