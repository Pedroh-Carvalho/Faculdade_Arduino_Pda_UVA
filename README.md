# Arduino — Comunicação Serial entre Dois Arduino (AVA3 / PDA)

Atividade prática acadêmica desenvolvida na Universidade Veiga de Almeida (UVA) utilizando o Tinkercad. O projeto demonstra a comunicação serial entre dois Arduino Uno: ao pressionar o botão em uma placa, um LED na outra placa é acionado.

## Funcionamento

O circuito é composto por dois Arduino Uno conectados pela comunicação serial:

1. O usuário pressiona o botão ligado a uma das placas.
2. O Arduino transmissor detecta a mudança de estado do botão.
3. Uma mensagem é enviada pela saída serial (`TX`) para o receptor (`RX`).
4. O Arduino receptor interpreta o sinal recebido.
5. O LED externo é ligado ou desligado de acordo com o comando recebido.

Os LEDs vermelhos visíveis na imagem representam o estado da comunicação e/ou o resultado do acionamento do circuito.

## Componentes utilizados

- 2 × Arduino Uno
- 1 × Push button
- 1 × LED vermelho
- Resistores para limitar a corrente do LED e auxiliar na montagem dos circuitos
- Jumper wires
- Protoboard

## Ligações principais

As conexões exatas podem variar conforme o projeto do Tinkercad, mas o princípio utilizado é:

| Transmissor | Receptor |
|---|---|
| TX → RX | RX ← TX |
| GND → GND | GND compartilhado |

> Para comunicação serial direta entre duas placas, deve haver um GND comum. Além disso, em montagens reais com tensões ou níveis incompatíveis, recomenda-se verificar a necessidade de conversão de nível lógico.

## Como executar

1. Acesse a [simulação no Tinkercad](https://www.tinkercad.com/things/hHLFMSjuTKd-ava3-pda?sharecode=ycJeuM4vKyFJX8wCr3S6sbvXLPQt7qgLOPnYpQw022o).
2. Abra o código de cada Arduino no ambiente do Tinkercad.
3. Inicie a simulação.
4. Pressione o botão conectado ao Arduino transmissor.
5. Observe o LED ou a indicação no Arduino receptor.
6. Também é possível acompanhar os dados enviados pelo **Serial Monitor**, caso esteja configurado na simulação.

## Estrutura do repositório

- [`README.md`](./README.md) — documentação do projeto.
- [`Link Arduino.txt`](./Link%20Arduino.txt) — link de compartilhamento da simulação no Tinkercad.

## Conceitos abordados

- Comunicação serial UART
- Comunicação entre dois microcontroladores
- Transmissão e recepção de dados (`TX/RX`)
- Leitura de entrada digital
- Controle de saída digital
- Uso de LEDs e resistores
- Uso de protoboard e jumpers
