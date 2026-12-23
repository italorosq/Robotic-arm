# Braço e cotovelo

Do ombro até a saída do redutor do cotovelo. O braço é desenhado no arquivo **Braço** do Fusion e entra como componente no
**Robo 5 eixos**: salvou o Braço, é só atualizar o robô. Nada desta pasta foi impresso nem testado com carga.

| Montado | Por trás |
|---|---|
| <img src="img/braco_montado.jpg" width="330" alt="Robô montado até o cotovelo"> | <img src="img/braco_por_tras.jpg" width="330" alt="Robô visto por trás, com a saída do cotovelo"> |

- **Comprimento:** 250 mm do eixo do ombro ao eixo do cotovelo.
- **Tubo:** 48 mm por fora e 40 mm por dentro (parede de 4 mm), com 49 furos sextavados de 7 mm, a 2,4 mm um do outro.
- **Colmeia nas laterais:** com o braço esticado, a flexão puxa em cima e embaixo. Por isso essas faces são lisas.

As medidas são parâmetros do Fusion (`l_braco`, `h_copo`, `l_copo`, `parede_tubo`, `furo_colmeia`, `parede_colmeia`, `folga_tubo`,
`r_rosca`).

## Peças

| Peça (`modelos/`, em `.stl` e `.step`) | Qtd | Tamanho | Como apoiar na mesa |
|---|---:|---|---|
| `pe_do_braco` | 1 | 71 x 91 x 50 mm | face da saída do redutor na mesa, com suporte sob o pescoço |
| `tubo_do_braco` | 1 | 48 x 48 x 155 mm | em pé |
| `copo_do_cotovelo` | 1 | 87 x 114 x 65 mm | placa do redutor na mesa, com suporte sob o pescoço |
| `tampa_87` | 1 | 87 x 87 x 9 mm | lado liso na mesa, estrela para cima |

Tudo em PETG. O cotovelo usa mais um [redutor de 87 mm](../redutor), com motor NEMA 17 de 48 mm. Atrás do motor sobram 17 mm até a
tampa, para o sensor e os fios.

## Parafusos

São 29 (20 M3x12 e 9 M3x10), com rosca no plástico, em furos de 2,8 mm:

| Onde | Parafuso | Qtd | Entra |
|---|---|---:|---:|
| pé do braço na saída do redutor de 95 mm | M3x12 | 6 | 3,8 mm |
| tubo no pé | M3x10 | 5 | 5 mm |
| tubo no copo do cotovelo | M3x10 | 4 | 6 mm |
| copo no fundo do redutor do cotovelo | M3x12 | 4 | 8 mm |
| tampa preta do redutor | M3x12 | 6 | 6 mm |
| tampa Estrela Polar | M3x12 | 4 | 8 mm |

Na saída do redutor, não use parafuso mais longo: ele bate nas engrenagens.

## Ordem de montagem

<img src="img/cotovelo.jpg" width="560" alt="Tubo com colmeia nas laterais e cotovelo com a tampa da estrela">

1. Parafuse o pé na saída do ombro, com a chave pela boca aberta do pé.
2. Encaixe o tubo no pé, com a colmeia virada para os lados, e aperte os 5 parafusos em volta.
3. Passe os fios por dentro do tubo.
4. Encaixe o copo do cotovelo na outra ponta e aperte os 4 parafusos em volta.
5. Ponha o redutor do cotovelo, já fechado e com o motor, e aperte os 4 parafusos por dentro do copo. Depois feche a tampa.

## Conferido no desenho

- Nenhuma peça bate em outra, com o motor no lugar. Os 29 parafusos têm rosca, e uma chave de 6 mm chega nos do tubo, do pé e do copo.
- Os STL são fechados e de um corpo só.
- **Ombro:** gira 120 graus para cada lado. Depois disso o cotovelo toca a mesa. Conta sem fios e sem nada preso no cotovelo.

## Resistência do tubo

Simulação por elementos finitos só do tubo, preso no pé, com 7,8 N·m de flexão e 0,8 N·m de torção no pé. É perto do máximo que o motor
do ombro segura.

| Resultado | Valor |
|---|---:|
| Tensão máxima | cerca de 3 MPa |
| Limite entre camadas do PETG impresso | 16 MPa (folga de 5 vezes) |
| A ponta do tubo desce | 0,4 mm |
| A ponta do tubo inclina | 0,26 grau |
| Peso do tubo | 84 g |

O material foi considerado com 1600 MPa de rigidez e camadas atravessadas ao tubo (impresso em pé). A conta não inclui os encaixes, os
parafusos, a folga dos redutores nem trancos.

## Carga

Com o braço esticado na horizontal, o que já está desenhado pede **2,0 N·m** do ombro, de um limite de 8,9 N·m (motor de 60 mm, com folga para
não perder passo). O peso é estimado, com 65% de material nas peças. Sobram 6,9 N·m para tudo o que vier depois do cotovelo:

| Centro do peso, a partir do ombro | Cabe no máximo |
|---:|---:|
| 300 mm | 2,3 kg |
| 350 mm | 2,0 kg |
| 400 mm | 1,7 kg |
| 450 mm | 1,5 kg |
| 500 mm | 1,4 kg |

O cotovelo tem o próprio limite: 6,1 N·m com motor de 48 mm.

## Falta

- [ ] Imprimir e testar.
- [ ] Antebraço, punho e garra.
- [ ] Suporte do sensor atrás dos motores.
