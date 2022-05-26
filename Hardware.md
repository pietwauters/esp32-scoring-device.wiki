The device is built around an ESP32 development module. There are many modules readily available. When ordering, make sure you have a dual core version. Most of these device have a USB connector that can be used to program the device and supply power to the module.
* ESP32 Development kit.
* 2x 470uF Elco
* 2x 100nF Cap
* 5x 470 Ohm resistor
* 2x 33 Ohm resistor
* Piezo buzzer
* 2x WS2812B-64 led matrix
* MAX7219 Dot matrix Module 4-in-1 LED Display module (Optional)
* 7x banana female connectors
* 1 experimentation pcb (typical 10x5 cm)
* wire
* A container (e.g. a lunch box)
* Nuts and bolts or similar to fix modules into the container.
* A USB cable + power adapter (at least 5V-1A, 2A preferred)
![Scoring device - page 1](https://user-images.githubusercontent.com/67114377/170581108-58636a4d-22a0-4c55-9714-df94955a8756.svg)

[Scoring device.pdf](https://github.com/pietwauters/esp32-scoring-device/files/8782136/Scoring.device.pdf)


I used Arduino for the software development. You will need to install the [ESP32 board support](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/). 