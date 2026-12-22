# Fases do desenho no Fusion

O que já está desenhado no Fusion, na ordem em que foi feito. Tudo fica no arquivo **Robo 5 eixos**.

![Base e ombro girando](video/robo_girando.gif)

[Vídeo em qualidade maior (MP4)](video/robo_girando.mp4)

> **Situação em 22/12/2026:** desenhado e conferido no Fusion. Nenhuma peça foi impressa, montada ou testada com carga.

| Fase | Quando | O que ficou pronto |
|---|---|---|
| [1. Redutores](#1-redutores) | 18 a 22/12/2026 | redutores 28:1 de 87 e 95 mm |
| [2. Base cônica](#2-base-cônica) | 20 e 21/12/2026 | cone que prende o robô na mesa |
| [3. Junta e ombro](#3-junta-e-ombro) | 22/12/2026 | duas peças que ligam os dois redutores |
| [4. Tampa Estrela Polar](#4-tampa-estrela-polar) | 22/12/2026 | fecha a traseira do ombro |
| [5. Movimento](#5-movimento) | 22/12/2026 | juntas de giro da base e do ombro |

As peças são presas entre si com M3x12, que fazem rosca direto no plástico. O motor usa M3x6, e a base vai na mesa com
parafusos de 5 mm.

## 1. Redutores

Planetário composto de 28:1 para motor NEMA 17. A saída gira sobre esferas de airsoft de 6 mm, com graxa branca.

| Fechado | Sem a tampa | Engrenagens |
|---|---|---|
| ![Redutor fechado](img/fase1_redutor_fechado.jpg) | ![Redutor sem a tampa, com as esferas](img/fase1_redutor_sem_tampa.jpg) | ![Engrenagens do redutor](img/fase1_redutor_engrenagens.jpg) |

| | 87 mm | 95 mm |
|---|---|---|
| Onde vai agora | base | ombro |
| Diâmetro x altura | 87 x 33 mm | 95 x 36 mm |
| Esferas | 30 | 34 |
| Torque que o dente aguenta (estimado, PETG) | 7,3 N·m | 9,5 N·m |

- São 6 peças diferentes. Com a tampa preta tirada, as esferas entram por cima.
- A tampa e a saída verde têm 6 parafusos cada. O fundo tem 4 furos para prender o redutor na peça de trás.

Peças para imprimir: [`modelos`](../hardware/redutor/modelos). Montagem e parâmetros: [`fusion`](../hardware/redutor/fusion).

## 2. Base cônica

<img src="img/fase2_base_por_baixo.jpg" width="520" alt="Base vista por baixo, com os 4 parafusos do redutor">

- Cone aberto por dentro, com 4 hastes curtas com nervura, de 212 mm de ponta a ponta.
- O redutor de 87 mm senta em cima e é preso por baixo com 4 parafusos. A chave entra reto por dentro do cone.
- O motor fica pendurado no vão, e os fios saem por um recorte na borda.

## 3. Junta e ombro

| Montado | Por trás, com a placa do redutor |
|---|---|
| <img src="img/fase3_ombro_montado.jpg" width="360" alt="Base, junta e ombro montados"> | <img src="img/fase3_placa_do_redutor.jpg" width="307" alt="Ombro por trás"> |

- **Junta azul:** presa na saída do redutor da base com 6 parafusos.
- **Ombro amarelo:** apoiado na junta e preso com 8 parafusos, apertados por cima pelos furos do copo.
- **Redutor de 95 mm:** preso numa placa dentro do ombro com 4 parafusos, apertados por trás.

## 4. Tampa Estrela Polar

| Tampa | No robô |
|---|---|
| <img src="img/fase4_tampa_polar.jpg" width="420" alt="Tampa com a Estrela Polar em relevo"> | <img src="img/fase4_tampa_no_robo.jpg" width="298" alt="Tampa montada no ombro"> |

- Fecha a traseira do ombro com 4 parafusos por fora e tem um recorte embaixo para os fios.
- Sobram 25 mm entre a tampa e um motor de 60 mm, para o sensor e os fios.

## 5. Movimento

A base e a saída do ombro giram no Fusion com as próprias engrenagens dos redutores, em 28:1, como no vídeo do começo.

- A base dá a volta completa, com 1 mm de folga entre a junta azul e o anel preto.
- Nas 3 posições conferidas nenhuma peça bateu. Houve só um toque de 0,05 mm³ entre dentes, menor que a folga de impressão.
- Os fios não entraram nessa conferência.

Medidas, parafusos, ordem de montagem e como animar: [`hardware/esqueleto`](../hardware/esqueleto).

## O que falta no Fusion

- [ ] Suporte do sensor atrás dos motores.
- [ ] Cotovelo, punho e garra, com o [encaixe padrão das juntas](../hardware/redutor/README.md#encaixe-padrão-nas-juntas).
