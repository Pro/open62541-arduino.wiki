# JTAG Debugging ESP32

The ESP-WROOM-32 microcontroller supports the OpenOCD protocol for debugging. This means that you need to buy an additional debugger hardware which you attach to the microcontroller, and then you can use any GDB-based debugger (like Eclipse, CLion) to debug code directly on the microcontroller.

## Required Hardware

* [Adafruit HUZZAH32 - ESP32 Feather](https://learn.adafruit.com/adafruit-huzzah32-esp32-feather/) 
* [Olimex ARM-USB-OCD-H](https://www.olimex.com/Products/ARM/JTAG/ARM-USB-OCD-H/)
* [Breadboard 830 (630/200)](https://www.sertronics-shop.de/Raspberry-PiCo/Raspberry-Pi/Prototyping/Breadboard-mit-830-Kontakten/)
* USB Cable Type A to Type B (connection to the Olimex)
* USB Calbe Type A to Micro USB (connection to the ESP32)
* [Breadboard Jumper Cables](https://www.sertronics-shop.de/Werkstatt/Steckboards-/-Jumper-/-Zubehoer/Jumperkabel/Jumper-Kabel-Kit-/-Set-mit-65-Kabeln-in-4-Laengen-fuer-Breadboards/)

Optionally for the Status LEDs
* Three LEDs (Green, Yellow, Red)
* Resistors for the LEDs
   - 1x Red-Red-Brown (220 Ohm)
   - 2x Blue-Gray-Black (68 Ohm)
   - 1x Brown-Black-Brown (100 Ohm)

## Wiring

To connect the Olimex Debugger with your ESP32 Feather board, you need 7 Jumper cables.



