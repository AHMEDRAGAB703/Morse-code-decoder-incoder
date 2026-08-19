# Arduino Morse Code Communicator

A real-time, two-way communication system that translates between English text and Morse code. The system is built on an Arduino microcontroller and combines wireless Bluetooth communication, audio feedback, a character LCD display, and a manual push-button input interface to allow full duplex Morse code messaging.

## Table of Contents

- [Purpose](#purpose)
- [Project Description](#project-description)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Hardware Requirements](#hardware-requirements)
- [Wiring Overview](#wiring-overview)
- [How It Works](#how-it-works)
  - [Receiving and Decoding Messages](#receiving-and-decoding-messages)
  - [Composing and Sending Messages](#composing-and-sending-messages)
- [Button Interface](#button-interface)
- [Supported Characters](#supported-characters)
- [Software Design Notes](#software-design-notes)
- [Getting Started](#getting-started)
- [Usage Instructions](#usage-instructions)
- [Possible Improvements](#possible-improvements)
- [License](#license)

## Purpose

The purpose of this project is to develop a real-time communication system that translates between English text and Morse code, enabling two-way message exchange over Bluetooth while providing both visual and audio feedback to the user. The project demonstrates the practical integration of embedded systems programming, wireless communication protocols, and human-computer interaction principles.

## Project Description

This project is an Arduino-based Morse code communication system capable of both encoding and decoding Morse messages. The system receives text wirelessly via an HC-05 Bluetooth module, converts it into Morse code, and plays the corresponding audio pattern through a buzzer while simultaneously displaying the decoded message on a 20x4 character LCD. In addition to receiving messages, users can compose Morse code manually using push buttons. Input entered through the buttons is automatically converted into English text and transmitted back over Bluetooth, allowing for complete two-way communication between devices.

The system supports the full alphabet, numeric digits, and common punctuation marks. Careful attention was given to the reliability and responsiveness of the user interface, including input debouncing, multiple button press detection modes (short press, long press, and double press), and non-blocking Morse code playback to ensure smooth, uninterrupted operation.

## Key Features

- Two-way Morse code communication between devices
- Bluetooth message transmission and reception using the HC-05 module
- Real-time Morse code encoding and decoding
- 20x4 LCD display for both incoming and outgoing messages
- Audio Morse code playback through a buzzer
- Push-button interface for entering dots, dashes, spaces, and commands
- Support for alphabetic characters, numeric digits, and common punctuation
- Non-blocking playback architecture for smooth, uninterrupted operation
- Reliable button debouncing with short press, long press, and double press detection

## System Architecture

The system operates through two parallel communication paths:

1. Incoming path: Bluetooth (HC-05) receives text data, which is converted into Morse code timing patterns, played through the buzzer, and rendered as readable text on the LCD.
2. Outgoing path: Push-button input is captured, interpreted as dots and dashes, translated into English characters, assembled into a complete message, and transmitted over Bluetooth to the paired device.

Both paths run using non-blocking logic so that button input, Bluetooth communication, and buzzer playback can all operate concurrently without one process halting another.

## Hardware Requirements

| Component | Description |
|---|---|
| Arduino Board (Uno/Nano/Mega or compatible) | Main microcontroller running the system logic |
| HC-05 Bluetooth Module | Enables wireless serial communication for sending and receiving messages |
| 20x4 Character LCD | Displays incoming and outgoing text messages |
| Buzzer | Provides audio playback of Morse code (dots and dashes) |
| Push Buttons | User input for composing Morse code manually |
| Resistors, jumper wires, breadboard | Supporting circuitry |

## Wiring Overview

- The HC-05 module communicates with the Arduino via UART (TX/RX), enabling serial data exchange with a paired Bluetooth device such as a smartphone or computer.
- The LCD is connected in either 4-bit or I2C mode, depending on configuration, and is used to display the current incoming or outgoing message.
- The buzzer is connected to a digital output pin and is driven using timed pulses corresponding to Morse code dots and dashes.
- Push buttons are connected to digital input pins, typically using internal pull-up resistors, and are read using a debounced polling routine.

## How It Works

### Receiving and Decoding Messages

1. Text data is received from a paired device over Bluetooth via the HC-05 module.
2. The system parses the incoming text character by character.
3. Each character is translated into its corresponding Morse code pattern of dots and dashes.
4. The buzzer plays the Morse code sequence using precisely timed tones, following standard Morse timing conventions (dot length, dash length, and spacing between symbols, letters, and words).
5. The original decoded text is displayed on the LCD for visual reference while the audio plays.

### Composing and Sending Messages

1. The user enters Morse code manually using the push buttons, generating a sequence of dots and dashes.
2. Timing between button presses is used to distinguish dots from dashes, as well as to detect letter and word boundaries.
3. Completed Morse sequences are translated back into English characters in real time.
4. The assembled text is displayed on the LCD as it is built.
5. Once the message is finalized, it is transmitted to the paired device over Bluetooth.

## Button Interface

The system supports multiple types of button interactions to allow efficient message composition and control:

| Press Type | Function |
|---|---|
| Short Press | Enter a dot |
| Long Press | Enter a dash |
| Double Press | Confirm letter, space, or execute a control command (such as sending the message) |

Debouncing logic ensures that mechanical noise from button presses does not result in false or duplicate inputs, and timing thresholds are used to reliably distinguish between short presses, long presses, and double presses.

## Supported Characters

The system supports translation of the following character sets in both directions:

- Uppercase and lowercase English letters (A-Z)
- Numeric digits (0-9)
- Common punctuation marks (such as period, comma, question mark, and others as implemented)

Unsupported characters received over Bluetooth are handled gracefully and do not interrupt the operation of the system.

## Software Design Notes

- Non-blocking playback: Morse code audio playback is implemented without the use of blocking delay functions during active communication, allowing the system to continue monitoring button input and incoming Bluetooth data while a message is being played.
- Debouncing: All button inputs are filtered using a debouncing routine to prevent false triggers caused by mechanical switch bounce.
- State management: The system tracks the current operating state (idle, receiving, composing, transmitting) to coordinate the LCD display, buzzer output, and Bluetooth communication without conflicts.

## Getting Started

1. Assemble the hardware according to the wiring overview above, connecting the HC-05 module, LCD, buzzer, and push buttons to the appropriate Arduino pins.
2. Open the project source code in the Arduino IDE.
3. Install any required libraries (such as an LCD library and, if applicable, a SoftwareSerial library for Bluetooth communication).
4. Configure the pin assignments in the source code to match your specific wiring.
5. Upload the sketch to the Arduino board.
6. Pair the HC-05 module with a smartphone, computer, or a second Arduino-based unit using a Bluetooth terminal application.

## Usage Instructions

1. Power on the Arduino system.
2. To receive a message: send a text message from a paired Bluetooth device. The system will automatically play the corresponding Morse code through the buzzer and display the decoded text on the LCD.
3. To send a message: use the push buttons to enter Morse code (dots and dashes). The LCD will display the translated text as it is composed.
4. Confirm and transmit the composed message using the designated control input (such as a double press), sending it to the paired device over Bluetooth.

## Possible Improvements

- Support for additional languages and extended character sets
- A companion mobile application for a more user-friendly Bluetooth interface
- Persistent message logging using EEPROM or an SD card module
- Adjustable Morse code playback speed (words-per-minute configuration)
- Visual Morse code feedback using an LED in addition to the buzzer

## License

This project is open for educational and personal use. Specify a license (such as MIT) if you intend to distribute or open-source this repository.
