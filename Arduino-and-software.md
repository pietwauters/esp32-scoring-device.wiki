# Use precompiled binary
If you don't want to build from source, you can use a tool like [Esp Launchpad](https://espressif.github.io/esp-launchpad/) to program the ESP32 for the first time. You can find [the binaries here](https://github.com/pietwauters/esp32-scoring-device/tree/main/binaries/ESP%20Launchpad). In ESP Launchpad, program this single binary at location 0x00. You will need a USB connection from the board to your PC. You only have to perform this step once. After the initial programming, you can use over the air (OTA) updates to update your device without the need for physical access to the USB port.

# Prerequisites for manual building from source and uploading
You'll need some basic experience with Arduino for ESP32. [This](https://randomnerdtutorials.com/projects-esp32/) is a good starting point.

## Install Arduino IDE
See [installation](https://www.arduino.cc/en/software) instruction for your OS.

## Install ESP32 board support
[This describes how to do it.](https://randomnerdtutorials.com/projects-esp32/)

**ATTENTION**: 
When you install the ESP32 Plugin, **DO NOT** use https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json.

Use Espressif ESP32 board support **1.0.6**. All later versions do not work because of memory restrictions.

**Use** https://dl.espressif.com/dl/package_esp32_index.json
 
## Install Libaries:
* Adafruit_NeoPixel
* MD_MAX72xx
* WiFiManagers
* List to be completed.

# Build the firmware and upload to the board
Gitclone the software repository into a folder of your choice. 
Open the .ino sketch in the IDE.
Connect the board with a USB cable, build and upload.

If you have trouble connecting to the board, press the boot button on the right of the micro USB connector.

After this initial firmware flashing, Over the Air (OTA) updates are supported and there is no need to physically connect the ESP to your PC anymore.