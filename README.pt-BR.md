[English](README.md) · **Português**

# FSE

**Meus trabalhos de Fundamentos de Sistemas Embarcados na Raspberry Pi: um exercício de UART, um controlador de temperatura e um sistema distribuído de automação predial, tudo em C.**

![Status: concluído](https://img.shields.io/badge/status-conclu%C3%ADdo-16a34a)
![UnB · FSE · 2021](https://img.shields.io/badge/UnB%20%C2%B7%20FSE%20%C2%B7%202021-003366)

## Objetivo

Trabalhos da Universidade de Brasília (UnB), Engenharia de Software, disciplina *Fundamentos de Sistemas Embarcados*, de agosto a outubro de 2021. Os programas rodam nas placas Raspberry Pi do laboratório e conversam com hardware real: portas seriais, sensores I2C, GPIO e rede.

## O que tem aqui

| Pasta | Assuntos |
|---|---|
| [`Exercício 1 - UART`](Exercício%201%20-%20UART/) | Comunicação serial entre uma Raspberry Pi e um Arduino usando `open`/`read`/`write` do POSIX em `/dev/serial0`. Solicita e envia um inteiro, um float e uma string com um pequeno protocolo de bytes (comandos `0xA1`–`0xA3` e `0xB1`–`0xB3`). O README da pasta tem o enunciado completo. |
| [`Trabalho1`](Trabalho1/) | Controle de temperatura de um ambiente fechado. Lê a temperatura interna e a referência (um potenciômetro) da placa via UART com CRC16, e a temperatura ambiente de um sensor BME280 via I2C. Aciona um resistor e uma ventoinha com PWM por software (wiringPi) e mostra os três valores num LCD 16x2 I2C. O controle é ON/OFF com histerese ou PID, escolhido por uma chave física ou pelo terminal (`Ctrl + \`). O README da pasta tem os gráficos dos dois métodos. |
| [`Trabalho2`](Trabalho2/) | Automação distribuída de um prédio de dois andares. Um **servidor central** mostra um menu em ncurses, dispara o alarme e registra cada comando em `logs/data.csv`. Um **servidor distribuído** em outra placa cuida dos dois andares (uma porta TCP por andar). Ele lê sensores via GPIO (presença, fumaça, portas, janelas, contagem de pessoas) e um DHT22 para temperatura e umidade, e liga e desliga lâmpadas, ar-condicionado e aspersores. Eles se comunicam por sockets TCP e cada lado usa várias pthreads. |

![Arquitetura do Trabalho 2](Trabalho2/assets/architecture.png)

## O que aprendi

- Tratar dispositivos como arquivos: abrir a porta serial e o barramento I2C com chamadas POSIX e configurar a UART com `termios`.
- Montar um protocolo binário na mão: bytes de comando, payload copiado com `memcpy` e um CRC16 para validar cada mensagem.
- Teoria de controle na prática: ON/OFF com histerese contra PID, vendo a diferença em curvas de temperatura reais.
- GPIO com wiringPi: PWM por software, interrupções e debounce.
- Dividir um sistema em processos em placas diferentes que conversam por TCP, com threads para sensores, menu e rede.

## Olhando para trás

- No exercício de UART, as funções de envio chamam `memcpy(payload[1], ...)` em vez de `memcpy(&payload[1], ...)`. Isso passa o valor de um byte como ponteiro de destino, então os envios de inteiro, float e string escrevem num endereço inválido.
- No `Trabalho1`, `onOff()` e `PID()` chamam uma à outra a cada troca de modo. Cada troca empilha uma chamada que nunca retorna. O certo seria um único laço com uma variável de modo.
- No `Trabalho2`, as threads do servidor central compartilham o `appData` sem mutex, e o alarme roda `cd ..; omxplayer central_beep.mp3`, que procura o arquivo uma pasta acima de onde o programa é iniciado.

## Stack

C · Raspberry Pi · wiringPi · POSIX (UART, I2C) · BME280 · DHT22 · ncurses · pthreads · Sockets TCP · Make

## Rodando localmente

Tudo precisa de uma Raspberry Pi com wiringPi instalado e o hardware da disciplina conectado.

```bash
# Exercício de UART
cd "Exercício 1 - UART" && make && ./bin/bin

# Trabalho 1
cd Trabalho1 && make && ./bin/bin

# Trabalho 2: inicie primeiro o servidor central, depois o distribuído na outra placa
cd Trabalho2/Central && make && ./bin/bin
cd Trabalho2/Distribuido && make && ./bin/bin
```

Os IPs e portas do Trabalho 2 ficam em `Central/src/tcpClient.c`, `Central/src/tcpServer.c` e `Distribuido/src/tcpClient.c`.
