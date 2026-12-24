# Fases do projeto

O que já está feito, na ordem em que foi feito. O desenho fica no arquivo **Robo 5 eixos** do Fusion.

<img src="img/fase5_braco_dobrado.jpg" width="560" alt="Robô com o braço inclinado">

![Base e ombro girando](video/robo_girando.gif)

[Vídeo em qualidade maior (MP4)](video/robo_girando.mp4)

> **Situação em 23/12/2026:** desenhado e conferido no Fusion até o cotovelo. O redutor de 87 mm já foi impresso
> e montado, e o motor já gira na bancada. Nada foi testado com carga.

| Fase | Quando | O que ficou pronto |
|---|---|---|
| [1. Redutores](#1-redutores) | 18 a 22/12/2026 | redutores 28:1 de 87 e 95 mm |
| [2. Base cônica](#2-base-cônica) | 20 e 21/12/2026 | cone que prende o robô na mesa |
| [3. Junta e ombro](#3-junta-e-ombro) | 22/12/2026 | duas peças que ligam os dois redutores |
| [4. Tampa Estrela Polar](#4-tampa-estrela-polar) | 22/12/2026 | fecha a traseira do ombro |
| [5. Braço e cotovelo](#5-braço-e-cotovelo) | 22/12/2026 | braço de 250 mm, com tubo de 48 mm |
| [6. Movimento](#6-movimento) | 22/12/2026 | base, ombro e cotovelo giram no desenho |
| [7. Primeiro redutor montado](#7-primeiro-redutor-montado) | 22/12/2026 | redutor de 87 mm impresso e montado |
| [8. Primeiro teste na bancada](#8-primeiro-teste-na-bancada) | 23/12/2026 | motor girando; solar a corrigir |

As peças são presas entre si com M3x12 (M3x10 no tubo), que fazem rosca direto no plástico. O motor usa M3x6, e a base vai na mesa com
parafusos de 5 mm.

## 1. Redutores

Planetário composto de 28:1 para motor NEMA 17. A saída gira sobre esferas de airsoft de 6 mm, com graxa branca.

| Fechado | Sem a tampa | Engrenagens |
|---|---|---|
| ![Redutor fechado](img/fase1_redutor_fechado.jpg) | ![Redutor sem a tampa, com as esferas](img/fase1_redutor_sem_tampa.jpg) | ![Engrenagens do redutor](img/fase1_redutor_engrenagens.jpg) |

| | 87 mm | 95 mm |
|---|---|---|
| Onde vai agora | base e cotovelo | ombro |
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

## 5. Braço e cotovelo

| Robô montado | Cotovelo |
|---|---|
| <img src="img/fase5_braco_montado.jpg" width="300" alt="Robô montado até o cotovelo"> | <img src="img/fase5_cotovelo.jpg" width="460" alt="Tubo em colmeia e cotovelo, com a tampa da estrela"> |

- **Medida:** 250 mm do eixo do ombro ao eixo do cotovelo.
- **Tubo:** 48 mm de diâmetro e parede de 4 mm. Encaixa nas duas pontas e é preso com 9 parafusos M3x10 em volta.
- **Colmeia nas laterais:** as faces de cima e de baixo, que mais sofrem com o braço esticado, são lisas. Na simulação, a tensão no tubo
  ficou 5 vezes abaixo do limite entre camadas do PETG.
- **Pé:** parafusa na saída do redutor do ombro. **Copo:** guarda o motor e segura o redutor do cotovelo.

## 6. Movimento

Base, ombro e cotovelo giram no Fusion com as próprias engrenagens dos redutores, em 28:1. O vídeo mostra a base e o ombro.

- A base dá a volta completa, com 1 mm de folga entre a junta azul e o anel preto.
- Na base e no ombro, nas 3 posições conferidas, nenhuma peça bateu. Houve só um toque de 0,05 mm³ entre dentes, menor que a folga de impressão.
- O ombro gira 120 graus para cada lado, com o braço até o cotovelo. Limites e carga: [`hardware/braco`](../hardware/braco).
- Os fios não entraram nessa conferência.

Medidas, parafusos, ordem de montagem e como animar: [`hardware/esqueleto`](../hardware/esqueleto).

## 7. Primeiro redutor montado

| Esferas no lugar | Fechado, com o motor |
|---|---|
| <img src="img/fase7_esferas.jpg" width="400" alt="Redutor impresso, aberto, com as esferas em volta da saída"> | <img src="img/fase7_montado.jpg" width="400" alt="Redutor impresso e fechado com 6 parafusos"> |

O redutor de 87 mm foi impresso e montado com motor, esferas e parafusos. O que mudou depois disso:

- **Furos de rosca:** com 2,5 mm o M3 não entrava para abrir a rosca. Passaram a 2,8 mm em todas as peças, e os do anel ganharam uma entrada de
  3,2 mm para o parafuso começar reto.
- **Engrenagens:** o corpo e os planetas ganharam marcas que mostram a posição de montagem.

Passo a passo, com fotos: [`hardware/redutor/fusion`](../hardware/redutor/fusion/README.md#montagem).

## 8. Primeiro teste na bancada

<img src="img/fase8_bancada.jpg" width="520" alt="Redutor aberto, com as engrenagens à vista, ligado ao driver e ao Wemos D1 mini na protoboard">

O redutor de 87 mm aberto, com o motor, o driver TMC2130 e um Wemos D1 mini na protoboard. Alimentação de 12 V e corrente de 0,67 A RMS.

| Teste | Resultado |
|---|---|
| Motor sozinho, 1 minuto a 30 rpm, nos dois sentidos | girou suave; motor e driver no máximo mornos |
| Motor a 90 rpm, cerca de 15 segundos | sem avisos do driver |
| Motor no redutor aberto | o eixo patinou no solar, e os planetas não giraram |

**Por que patinou:** com 5,5 mm de diâmetro e o lado chato a 2,25 mm do centro, o furo do solar deixa o eixo de 5 mm girar dentro dele.
A correção é só no solar de baixo:

- furo de 5,3 mm, com o lado chato a 2,05 mm do centro;
- alívio redondo de 5,5 mm no lado do motor, porque o lado chato do eixo não começa na face do motor.

O solar livre, em cima, continua solto no eixo: ele gira a 0,75 da velocidade do motor, e preso travaria o redutor.

Ligação do driver: [`hardware/eletronica`](../hardware/eletronica/README.md#ligacao-do-teste-de-bancada).

## O que falta

- [ ] Corrigir o furo do solar, imprimir e repetir o teste com o redutor fechado.
- [ ] Suporte do sensor atrás dos motores.
- [ ] Antebraço, punho e garra.
