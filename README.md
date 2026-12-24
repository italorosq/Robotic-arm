# Projeto Braco Robotico em Malha Fechada

Projeto de um braco robotico controlado por multiplos ESP32 e supervisao por visao computacional.
O sistema usa malha fechada: a camera observa, o software calcula erro/acao e os ESP32 executam e retornam telemetria.

<img src="docs/img/fase5_braco_dobrado.jpg" width="560" alt="Robo no Fusion, ate o cotovelo">

O robo no Fusion ate o cotovelo, com os redutores 28:1 do projeto. O primeiro redutor ja foi impresso e montado:

<img src="docs/img/fase7_montado.jpg" width="360" alt="Redutor de 87 mm impresso e montado">

![Base e ombro girando no Fusion](docs/video/robo_girando.gif)

**Por onde comecar**

- [Fases do projeto](docs/README.md): o que ja esta feito, com imagens, fotos e video
- [Redutores 28:1](hardware/redutor/README.md): arquivos para imprimir e montagem
- [Base, ombro e tampa](hardware/esqueleto/README.md): pecas, parafusos e ordem de montagem
- [Braco e cotovelo](hardware/braco/README.md): pecas, parafusos, montagem, resistencia e carga
- [Eletronica](hardware/eletronica/README.md): esquemas, pinos e ordem de teste

## Objetivos do projeto

- Controlar juntas do braco com resposta previsivel e repetivel.
- Implementar comunicacao entre nos ESP32 com baixa latencia.
- Fechar a malha com visao computacional para corrigir desvio de alvo/pose.
- Documentar hardware e software para facilitar evolucao do time.

## Arquitetura de alto nivel

1. Camera captura cena e envia frames para o modulo de visao.
2. Visao computacional detecta alvo/pose e calcula comando de movimento.
3. No mestre ESP32 recebe comando e distribui setpoints para nos atuadores.
4. Nos atuadores controlam motores e enviam telemetria de volta.
5. Supervisor consolida estado e ajusta comando no proximo ciclo.

## Estrutura do repositorio

```text
.
├── docs/                   fases do projeto, imagens, fotos e video
├── codigo/                 firmware dos ESP32 e visao computacional
├── hardware/
│   ├── braco/              braco de 250 mm e cotovelo
│   ├── eletronica/         esquemas, pinos, compras e ordem de teste
│   ├── esqueleto/          base conica, junta, ombro e tampa, no Fusion
│   └── redutor/            redutores 28:1 de 87 e 95 mm (modelos e desenho no Fusion)
└── README.md
```

## Estado atual

Em 23/12/2026. Nada foi testado com carga.

| Parte | Situacao |
|---|---|
| Redutores 28:1 de 87 e 95 mm | desenhados no Fusion, com STL; o de 87 mm foi impresso e montado; falta corrigir o furo do solar |
| Base, junta, ombro e tampa | desenhados no Fusion, com STL; base e ombro ja giram no desenho |
| Braco e cotovelo | desenhados no Fusion, com STL; giram no desenho |
| Antebraco, punho e garra | a desenhar |
| Eletronica | esquemas completos (24 V, 5 V, 6 V, ESP32, TB6600, MT6835); um motor ja gira na bancada, com TMC2130 |
| Firmware e visao computacional | nao comecados |

## Lista BOM (resumo)

### BOM de hardware

- ESP32 DevKit (mestre + atuadores)
- Drivers de motor (ponte H ou driver de passo)
- Motores (DC com encoder ou stepper)
- Fonte de alimentacao separada para logica e potencia
- Conversores e protecoes (fusivel, TVS, capacitor de bulk)
- Camera (USB no host ou modulo dedicado)
- Estrutura mecanica, fixadores e redutor planetario

Detalhamento completo em hardware/eletronica/README.md.

### BOM de software

- Firmware ESP32 (Arduino ou ESP-IDF)
- Protocolo de comunicacao entre nos (ESP-NOW ou Wi-Fi local)
- OpenCV para visao computacional
- Python para supervisao e controle de alto nivel
- Serializacao de mensagens (JSON simples ou formato binario leve)

Detalhamento completo em codigo/README.md.

## Checklist de passos

- [ ] Definir topologia final de nos ESP32 (mestre e atuadores).
- [ ] Definir mapa de pinos e alimentacao por modulo.
- [ ] Montar prototipo eletrico minimo de 1 junta.
- [ ] Implementar protocolo de mensagens (comando, telemetria, heartbeat).
- [ ] Implementar controle local do atuador (posicao/velocidade).
- [ ] Implementar pipeline inicial de visao (detectar alvo e estimar erro).
- [ ] Integrar visao -> no mestre -> no atuador.
- [ ] Medir latencia fim a fim e estabilidade da malha.
- [ ] Validar fail-safe (perda de frame, perda de comunicacao, sobrecorrente).
- [ ] Documentar resultados de bancada e proxima iteracao.

## Como contribuir

1. Atualize a documentacao da pasta impactada.
2. Registre decisoes tecnicas e limites conhecidos.
3. Mantenha checklist e status sempre atualizados.

