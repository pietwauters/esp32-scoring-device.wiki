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

# Back Panel:
3D print the back shell. (only one color is needed). Depending on the accuracy of your printer, you may have to cut the M6-0.75 thread in the connector holes yourself. If you purchase a thread cutter, be aware that the tread is ISO-fine profile, meaning it has a pitch of 0.75mm.
Insert the 7 connctors in the holes.
Prepare the XH2.54 cable as shown in the picture. I use a small piece of heatshrink tube to cover the soldering lip:

![wires](https://github.com/user-attachments/assets/7e841eb9-6d8b-4d04-8df3-44013a84d0a2)

Put the rings on the connectors and tighten the bolts.
I have made a small tool to make fastening easy:
Connect the cable to the main PCB.

Insert the USB-C connector in the back and connect the cable to the main PCB.

Carefully cobine front and backshells and insert and tighten the 4 m3x25 mm bolts.

# Feet:
Depending on how you will position the device (on a table sightly facing upward, or on an elevated platform against the wall facing slightly downward), select the right set of feet and print them. Insert them in the dovetail holes of the enclosure.

