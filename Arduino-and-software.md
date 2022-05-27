# Prerequisites
You'll need some basic experience with Arduino for ESP32. [This](https://randomnerdtutorials.com/projects-esp32/) is a good starting point.
## Install Arduino IDE
## Install ESP32 board support
[This describes how to do it.](https://randomnerdtutorials.com/projects-esp32/)
I used the ESP32 Dev Module: make sure you select a memory partition where there is enough space to fit the entire program (ca. 1.5 MB).
 
<img width="869" alt="Screenshot 2022-05-26 at 22 52 59" src="https://user-images.githubusercontent.com/67114377/170579690-af9ec48b-b54e-4d8a-88d2-cb8c4b24d69e.png">

## Install Libaries:
* Adafruit_NeoPixel
* MD_MAX72xx

## Build and upload to the board
gitclone the software repository into a folder of your choice. Open the .ino sketch in the IDE.
Connect the board with a USB cable, build and upload.
You might get connection errors.