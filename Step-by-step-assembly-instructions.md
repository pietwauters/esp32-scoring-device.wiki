This section describes one possible example of assembling a complete scoring device. The end result will look similar to below pictures.

# What you need

* Plastic box with transparent lid
* Plywood (240x140x4 mm) (size depends on the exact dimensions of your container)
* 2x piece of wood (18x26x120 mm)
* (super) Glue
* Black paint
* 8mm drill (to drill connector holes)
* 3mm drill (for the mounting holes in the plywood)
* zip ties or mounting screws
* PCB (see) or use an experimentation breadboard
* Electronics components:
    * ESP32 Development module 30 pins
    * 5 x 470 Ohm resistors
    * 2 x 33 Ohm resistors
    * 1 x 1k Ohm resistor
    * 1 npn transistor e.g. BC337
    * 2x 100nF decoupling capacitors
    * 2x 470uF electrolytic capacitors
    * 1 wire (0 Ohm resistor)
    * 1 Piëzo buzzer (with built-in oscillator DC powered
    * 2x WS2812B-64 led matrix
    * MAX7219 Dot matrix Module 4-in-1 LED Display module (Optional)
    * 7x banana female connectors 
* A USB cable + power adapter (at least 5V-1A, 2A preferred)



![IMG_2659](https://user-images.githubusercontent.com/67114377/209471771-24b98806-e606-4bb6-a38e-2fbea0a06453.png)



# Prepare baseboard

In my case I had to chamfer the corners a bit to fit the board into the container. Indicate where to drill holes for mounting modules and wire pass through. I recommend you make a template and use a pin to punch little starting points in the plywood.

![IMG_2662 Medium](https://user-images.githubusercontent.com/67114377/209473142-b5588fd7-cfe8-4b86-83f8-2e674c0ac0d3.png)

Clearly mark where you will have to drill the holes.

![IMG_2663 Medium](https://user-images.githubusercontent.com/67114377/209473176-cafb1065-356d-4add-83ec-63e1146107e1.png)

Drill the wholes:

![IMG_2664 Medium](https://user-images.githubusercontent.com/67114377/209473196-2c1cb20c-e8e0-421f-a1f3-816ab0206760.png)

![IMG_2665 Medium](https://user-images.githubusercontent.com/67114377/209473247-ae873ea7-e6f6-4e9a-b660-0712368938e4.png)

Optionally: paint the board black.

# Prepare container

# Assemble main PCB
Start with the shortest components first: first the wire bridge, then the resistors, (optionally the female headers for the ESP32 module), then the 100nF capacitors, then BC337 transistor,(optionally the xh2.54 headers), then the 470uF capacitors and finally plug in the ESP32 module into the headers or solder it directly on the PCB.

# Connect the led modules

First, insert the wire leads of the xh2.54 female connectors through the base board such that the connector is at the back side of the board. Solder the wires to the modules.

Using zip ties (or nuts and bolts), mount the modules onto the carrier board. I use little plastic spacers for the 8x8 lights panels as they are much thinner that the text 8x8x4 module.

Using zip ties (or nuts and bolts), mount the main pcb onto the back side of carrier board.


