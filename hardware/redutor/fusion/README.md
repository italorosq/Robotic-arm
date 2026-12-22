# Redutores 28:1 no Fusion

Desenho próprio, com esboços, linha do tempo e parâmetros. No seu Fusion, projeto Admin Project:

| Documento | Onde vai | Cópia local |
|---|---|---|
| **Redutor 28-1 87 mm dois aneis** | base, cotovelo e punho | [`../modelos/87mm`](../modelos/87mm) |
| **Redutor 28-1 95 mm dois aneis** | ombro | [`../modelos/95mm`](../modelos/95mm) |

Os dois estão inseridos, como referências, no documento **Robo 5 eixos**, onde o robô vai ser montado.

Ainda não foram impressos nem testados com carga.

![Fechado](img/1_fechado.png)
![Sem a tampa, com as esferas à mostra](img/2_sem_tampa.png)
![Engrenagens](img/3_engrenagens.png)

## Peças para imprimir

| Peça | Qtd | Como apoiar na mesa |
|---|---:|---|
| corpo | 1 | lado do motor na mesa |
| tampa | 1 | lado das cabeças dos parafusos na mesa |
| solar | 1 | de cabeça para baixo (dentes na mesa) |
| solar_livre | 1 | deitado |
| planeta_duplo | 3 | engrenagem maior na mesa |
| saida | 1 | face dos furos na mesa |

Comprar: motor NEMA 17 (eixo de 5 mm), esferas de airsoft de 6 mm (30 no de 87, 34 no de 95), 4 M3x6 (motor; mais longo pode
bater no fundo do furo), 6 M3x12 (tampa), 4 M3x12 (fundo, para prender no cone ou no braço) e 6 M3x12 (saída). Não leva inserto: o M3 faz a rosca no plástico,
em furos de 2,5 mm. No fundo o furo tem 10 mm; na saída, 4,2 mm, então ali o parafuso entra no máximo 4 mm. Aperte com a mão e
evite tirar e pôr muitas vezes.

O furo em D do solar tem 5,5 mm nos dois tamanhos, para o eixo de 5 mm do motor.

## Montagem

1. Prenda o corpo no motor com os 4 M3x6, por dentro e por cima.
2. Encaixe o solar no eixo, com o lado chato no chanfro, a 3 mm da face do motor.
3. Ponha os 3 planetas, com a engrenagem maior para baixo, e o solar livre no meio deles. Graxa para plástico nos dentes.
4. Encaixe a saída, girando de leve até os dentes entrarem. Ela prende o solar livre.
5. Passe graxa na pista do corpo e solte as esferas por cima, em volta da saída: 30 no de 87 mm, 34 no de 95 mm. Ponha cada
   uma um pouco para fora e empurre para dentro, até assentar na pista. Elas ficam uma ao lado da outra, com folga no total.
6. Ponha a tampa e os 6 M3x12. A saída tem de girar sem travar e sem jogo.

## Parâmetros

Em **Modify > Change Parameters**. Os mais úteis:

| Parâmetro | O que muda |
|---|---|
| `folga_dente` (0,10 mm) | travou, aumente de 0,05 em 0,05; frouxo, diminua. Nunca menos de 0,02 |
| `folga_esfera` (0,05 mm) | aperto do giro da saída |
| `r_corpo`, `r_paraf`, `r_sai` | diâmetro de fora e posição dos furos |
| `z1`, `z2`, `zc`, `topo` | alturas |

`modulo` e número de dentes não mudam por ali: é preciso redesenhar os flancos.

Mude pouco de cada vez. Alguns valores dependem uns dos outros: por exemplo, `zc` precisa ficar pelo menos 3,4 mm acima
de `z1 + 0,5`.

