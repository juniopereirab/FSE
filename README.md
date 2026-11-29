**English** · [Português](README.pt-BR.md)

# FSE

**My Embedded Systems Fundamentals work on the Raspberry Pi: a UART exercise, a temperature controller and a distributed building automation system, all in C.**

![Status: completed](https://img.shields.io/badge/status-completed-16a34a)
![UnB · FSE · 2021](https://img.shields.io/badge/UnB%20%C2%B7%20FSE%20%C2%B7%202021-003366)

## Goal

Coursework from the University of Brasília (UnB), Software Engineering, course *Fundamentos de Sistemas Embarcados* (Embedded Systems Fundamentals), August to October 2021. The programs run on lab Raspberry Pi boards and talk to real hardware: serial ports, I2C sensors, GPIO and the network.

## What's covered

| Folder | Topics |
|---|---|
| [`Exercício 1 - UART`](Exercício%201%20-%20UART/) | Serial communication between a Raspberry Pi and an Arduino using POSIX `open`/`read`/`write` on `/dev/serial0`. It requests and sends an integer, a float and a string with a small byte protocol (commands `0xA1`–`0xA3` and `0xB1`–`0xB3`). The folder README has the full assignment. |
| [`Trabalho1`](Trabalho1/) | Temperature control of a closed chamber. It reads the internal temperature and the reference (a potentiometer) from the board over UART with CRC16, and the room temperature from a BME280 sensor over I2C. It drives a resistor and a fan with software PWM (wiringPi) and shows the three values on a 16x2 I2C LCD. Control is ON/OFF with hysteresis or PID, chosen by a physical switch or from the terminal (`Ctrl + \`). The folder README has the charts of both methods. |
| [`Trabalho2`](Trabalho2/) | Distributed automation for a two-floor building. A **central server** shows an ncurses menu, sounds the alarm and logs every command to `logs/data.csv`. A **distributed server** on a second board handles both floors (one TCP port per floor). It reads GPIO sensors (presence, smoke, doors, windows, people counting) and a DHT22 for temperature and humidity, and turns lights, air conditioning and sprinklers on and off. They talk over TCP sockets and each side uses several pthreads. |

![Trabalho 2 architecture](Trabalho2/assets/architecture.png)

## What I learned

- Treating devices as files: opening the serial port and the I2C bus with POSIX calls and configuring the UART with `termios`.
- Building a binary protocol by hand: command bytes, payload copied with `memcpy`, and a CRC16 to validate each message.
- Control theory in practice: ON/OFF with hysteresis versus PID, and seeing the difference in real temperature curves.
- GPIO with wiringPi: software PWM, interrupts and debouncing.
- Splitting a system into processes on different boards that talk over TCP, with threads for sensors, the menu and the network.

## Looking back

- In the UART exercise, the send functions call `memcpy(payload[1], ...)` instead of `memcpy(&payload[1], ...)`. That passes a byte value as the destination pointer, so integer, float and string sends write to an invalid address.
- In `Trabalho1`, `onOff()` and `PID()` call each other every time the mode changes. Each switch adds a stack frame that never returns. A single loop with a mode variable would be correct.
- In `Trabalho2`, the central server's threads share `appData` with no mutex, and the alarm runs `cd ..; omxplayer central_beep.mp3`, which looks for the file one folder above where the program is started.

## Stack

C · Raspberry Pi · wiringPi · POSIX (UART, I2C) · BME280 · DHT22 · ncurses · pthreads · TCP sockets · Make

## Run locally

Everything needs a Raspberry Pi with wiringPi installed and the course's hardware connected.

```bash
# UART exercise
cd "Exercício 1 - UART" && make && ./bin/bin

# Trabalho 1
cd Trabalho1 && make && ./bin/bin

# Trabalho 2: start the central server first, then the distributed one on the other board
cd Trabalho2/Central && make && ./bin/bin
cd Trabalho2/Distribuido && make && ./bin/bin
```

The IP addresses and ports for Trabalho 2 are set in `Central/src/tcpClient.c`, `Central/src/tcpServer.c` and `Distribuido/src/tcpClient.c`.
