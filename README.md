# Project Mindwave — Interface Cérebro-Computador com Arduino

Protótipo de **BCI (brain-computer interface)** que usa o headset **NeuroSky MindWave** para controlar dispositivos físicos a partir do nível de concentração do usuário: um **carrinho robótico** que anda e uma **fileira de LEDs** que acende gradualmente.

Projeto apresentado na **Feira de Tecnologia FECART 2024** (FECAP).

## Como funciona

1. O MindWave capta a atividade elétrica do cérebro e calcula o nível de atenção (0–100).
2. Um módulo Bluetooth **HC-05** em cada Arduino recebe esse valor.
3. O código decide a ação:
   - **Carrinho:** com atenção acima de **45**, os motores DC avançam; abaixo disso, param.
   - **LEDs:** 4 LEDs acendem em faixas de 25 pontos (1 LED até 25, 2 até 50, 3 até 75, 4 até 100).

## Estrutura

```
src/
├── carrinho/carrinho.ino   # controle dos motores (ponte H L298N)
└── leds/leds.ino           # controle dos 4 LEDs
```

## Tecnologias

Arduino (C/C++) · Bluetooth (HC-05) · biblioteca [Mindwave.h](https://github.com/orgicus/Mindwave) · SoftwareSerial · ponte H L298N

## Como reproduzir

1. Instale a biblioteca `Mindwave.h` na IDE do Arduino (baixe o ZIP do repositório acima e use *Sketch → Include Library → Add .ZIP Library*).
2. Configure cada HC-05 como **mestre** com os comandos AT abaixo. No `AT+BIND`, use o endereço MAC do seu MindWave (obtenha pareando o headset com outro dispositivo Bluetooth):

   ```
   AT+UART=57600,0,0
   AT+ROLE=1
   AT+PSWD="0000"
   AT+CMODE=0
   AT+BIND=xxxx,xx,xxxxxx
   AT+IAC=9E8B33
   AT+CLASS=0
   AT+INQM=1,9,48
   ```
3. Carregue `src/carrinho/carrinho.ino` em um Arduino e `src/leds/leds.ino` no outro.
4. Ligue o MindWave e ajuste o headset: os valores começam a ser lidos quando o sinal estabiliza.

## Materiais

2 Arduinos · 2 módulos HC-05 · 2 motores DC · chassi do carrinho · ponte H L298N · 4 LEDs · protoboard, jumpers e resistores · bateria 9 V · 4 pilhas AA · headset NeuroSky MindWave

## Objetivos

- Demonstrar a relação entre atividade cerebral e comportamento físico.
- Oferecer uma experiência educativa sobre neurociência e tecnologia.
- Mostrar o potencial da tecnologia em soluções de acessibilidade, como próteses controladas por sinais cerebrais.

## Autor

**Danilo Oliveira de Almeida** — [LinkedIn](https://www.linkedin.com/in/danilooliveiradealmeida)
