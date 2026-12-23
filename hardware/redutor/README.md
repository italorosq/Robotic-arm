# Redutores 28:1 para NEMA 17

Desenho próprio: planetário composto de 28:1, com mancal de esferas de airsoft de 6 mm e graxa branca. O de 87 mm já foi
impresso e montado. Nenhum foi testado com carga.

<img src="fusion/img/7_montado.jpg" width="420" alt="Redutor de 87 mm impresso e montado">

| | 87 mm | 95 mm (ombro) |
|---|---|---|
| Onde vai | base e cotovelo | ombro |
| Torque que o dente aguenta (estimado, PETG) | 7,3 N·m | 9,5 N·m |
| Diâmetro x altura | 87 x 33 mm | 95 x 36 mm |
| Esferas de airsoft de 6 mm | 30 | 34 |
| Furos do fundo, para o cone ou o braço (raio) | 34 mm | 34 mm |
| 6 furos M3 da saída (raio) | 20 mm | 25 mm |

6 peças diferentes por redutor: corpo, tampa, solar, solar livre, planeta duplo (3) e saída. Dois anéis (corpo e tampa)
formam a pista das esferas: com a tampa tirada, as esferas entram por cima, em volta da saída, e 6 M3x12 fecham a tampa.

## Pastas

```text
redutor/
├── modelos/            o que imprimir e abrir no Fusion
│   ├── 87mm/           stl/, redutor_87.f3d, redutor_87.step
│   └── 95mm/           stl/, redutor_95.f3d, redutor_95.step
├── fusion/             desenho editável no Fusion (README com montagem, parâmetros e peças)
└── referencia/         arquivos de terceiros, com crédito
```

## Encaixe padrão nas juntas

O redutor sempre é parafusado nas duas peças da junta. O encaixe é o mesmo nos dois tamanhos, só muda o raio da saída:

- **Fundo do redutor (lado do motor):** placa de 8 mm, com passagem quadrada de 42,8 mm para o motor e 4 furos de 3,4 mm no
  raio de 34 mm (0, 90, 180 e 270 graus). Deixe 4 mm de plástico sob a cabeça: o M3x12 entra 8 mm no fundo do redutor.
- **Saída:** 6 furos de 3,4 mm (30, 90, 150 graus...), no raio de 20 mm (87 mm) ou 25 mm (95 mm). O parafuso pode entrar **no
  máximo 4 mm** na saída: mais que isso, ele bate nas engrenagens. Com M3x12, deixe pouco mais de 8 mm de plástico sob a cabeça.

A base e o ombro já usam esse encaixe ([`../esqueleto`](../esqueleto)). O cotovelo também ([`../braco`](../braco)).

## Imprimir

Kobra 4, bico de 0,4, PETG, camada de 0,2 mm (0,12 a 0,16 mm nas engrenagens), 5 paredes. Quantidade e posição na mesa
estão em [`fusion/README.md`](fusion/README.md). Comece pelas engrenagens, para ajustar a folga dos dentes, e
depois pelo corpo, a tampa e a saída, para testar o giro das esferas.

## Ajustar

- **Folga dos dentes:** travou, suba `folga_dente` de 0,05 em 0,05 mm; frouxo, desça. Fica em
  Modify > Change Parameters, no Fusion.
- **Giro da saída preso ou com jogo:** mude `folga_esfera` (0,05 mm), de 0,05 em 0,05 mm.

## Conferências feitas

- Interferência em 0, 17 e 31 graus de giro: nenhuma. Em 73 graus há um toque de 0,08 mm³, bem abaixo da folga de impressão.
- Esferas: com a tampa tirada, descem por cima, na diagonal, sem tocar em nada (corpo e saída). A tampa não encosta na saída, no corpo nem no solar livre.
- Solar livre: fica preso entre a parte larga dos planetas e o teto da saída, com 0,2 mm de folga; não sai de lá com o redutor fechado.

## Graxa

Graxa branca nas esferas e nos dentes, em camada fina. De preferência uma própria para plástico (silicone ou PTFE): a de lítio
com óleo mineral pode atacar alguns plásticos ao longo do tempo.
