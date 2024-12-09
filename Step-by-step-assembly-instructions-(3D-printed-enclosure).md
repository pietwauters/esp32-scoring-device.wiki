# Introduction

**This section is work in progress!**


The 3D printed enclosure provides a professional look to the device, while the material cost is not significantly increased. I used a BambuLab A1 with AMS to print the enclosure, but any 3D-printer that supports multiple fillament colors should be fine. In total less than 200g black and transparent PLA is needed. 
A handfull of M3 hex screws and heatinserts make it easy to assemble.
There is now a large hole in the top of the cover for the buzzer. This ensures enough sound volume in large spaces.
The bottom has 2 dovetail holes to insert feet or a wall mounting bracket.

# PCB Assembly:
First assemble the PCB. [See detailed instructions](https://github.com/pietwauters/esp32-scoring-device/wiki/Assemble-the-main-PCB)
I recommend that you don't use the USB-C input of the ESP32 development, but feed the 5V directly to connector J4. Make sure the polarity is correct.

# Front Panel:
Add 4 STL files to your slicer and treat them as multiple parts of the same print. Select transparent filament for the "windows" and black (or any color you like) for the main body.
Print the backets for the WS2812b panels (2x) and for the Led Text matrix.

