# December'er Shohorey – Bangla OLED Lyrics Display

A small Arduino project that displays Bangla song lyrics on a 128×64 OLED screen using pre-rendered bitmap images.

## 🎵 Project Overview

This project displays the lyrics of **“December'er Shohorey”** on an SH1106 OLED display. Each lyric slide is stored as a bitmap and shown sequentially using an Arduino Uno.

## 🛠️ Hardware Components

- Arduino Uno
- 128×64 SH1106 OLED Display
- Jumper Wires

## ✨ Features

- Displays Bangla lyrics using bitmap images.
- Sequential lyric slides.
- Compact and simple OLED interface.
- Runs on Arduino Uno.

## 🔌 Wiring

| OLED Display | Arduino Uno |
|---|---|
| VCC | 5V |
| GND | GND |
| SDA | A4 |
| SCL | A5 |

### Wiring Diagram

![OLED Wiring Diagram](<OLED Wiring Diagram.png>)

## 📚 Arduino Libraries

Install these libraries from the Arduino IDE Library Manager:

- [U8g2](https://github.com/olikraus/u8g2)

## 🚀 Getting Started

1. Clone or download this repository.
2. Open the `.ino` file in Arduino IDE.
3. Install the required library.
4. Connect the OLED display to the Arduino Uno.
5. Upload the sketch.

