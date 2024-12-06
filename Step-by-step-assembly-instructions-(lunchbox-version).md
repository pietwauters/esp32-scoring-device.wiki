This section describes one possible example of assembling a complete scoring device. The end result will look similar to below pictures. The exact dimensions will depend on the plastic container you use. 

# What you need

* Plastic box with transparent lid (I use a transparent plastic organizer box with the following dimensions: 25cm X 14cm X 5cm)
* Plywood (240x140x4 mm) (size depends on the exact dimensions of your container)
* 2x piece of wood (18x26x120 mm)
* (super) Glue
* Black paint
* 8mm drill (to drill connector holes)
* 3mm drill (for the mounting holes in the plywood)
* zip ties or mounting screws
* PCB ([see](https://github.com/pietwauters/esp32_scoring_device_hardware)) or use an experimentation breadboard
* Electronics components:
    * ESP32 Development module 30 pins (buy one with USB-C connector)
    * 5 x 470 Ohm resistors
    * 2 x 33 Ohm resistors
    * 1 x 1k Ohm resistor
    * 1 npn transistor e.g. BC337
    * 2x 100nF decoupling capacitors
    * 2x 470uF electrolytic capacitors
    * 1 wire (0 Ohm resistor)
    * 1 Piëzo buzzer (with built-in oscillator DC powered)
    * 2x WS2812B-64 led matrix
    * MAX7219 Dot matrix Module 4-in-1 LED Display module (Optional)
    * 7x banana female connectors 
    * Optional but highly recommended:[XH2.54](https://www.aliexpress.com/item/1005004837211340.html?spm=a2g0o.detail.0.0.1765VCl0VCl0gh&gps-id=pcDetailTopMoreOtherSeller&scm=1007.33416.274820.0&scm_id=1007.33416.274820.0&scm-url=1007.33416.274820.0&pvid=f262e67f-0190-44b5-82c4-3632e3be1a38&_t=gps-id:pcDetailTopMoreOtherSeller,scm-url:1007.33416.274820.0,pvid:f262e67f-0190-44b5-82c4-3632e3be1a38,tpp_buckets:668%232846%238116%232002&pdp_ext_f=%7B%22sku_id%22%3A%2212000030680678431%22%2C%22sceneId%22%3A%2223416%22%7D&pdp_npi=3%40dis%21EUR%210.88%210.57%21%21%21%21%21%40210323a616791585391593500e518f%2112000030680678431%21rec%21BE%21842192909) Cable Plug combinations: 3pins, 5 pins, 7 pins    

* A USB cable + power adapter (at least 5V-1A, 2A preferred)



![IMG_2659](https://user-images.githubusercontent.com/67114377/209471771-24b98806-e606-4bb6-a38e-2fbea0a06453.png)

# Assemble the main PCB
See [for detailed pictures](https://github.com/pietwauters/esp32-scoring-device/wiki/Assemble-the-main-PCB)
At this point, program the ESP32. (see [detailed instructions](https://github.com/pietwauters/esp32-scoring-device/wiki/Arduino-and-software))

# Prepare baseboard

In my case I had to chamfer the corners a bit to fit the board into the container. Indicate where to drill holes for mounting modules and wire pass through. I recommend you make a template and use a pin to punch little starting points in the plywood. Clearly mark where you will have to drill the holes.

![IMG_2662 Medium](https://user-images.githubusercontent.com/67114377/209473142-b5588fd7-cfe8-4b86-83f8-2e674c0ac0d3.png)![IMG_2663 Medium](https://user-images.githubusercontent.com/67114377/209473176-cafb1065-356d-4add-83ec-63e1146107e1.png)

Drill the holes:

![IMG_2664 Medium](https://user-images.githubusercontent.com/67114377/209473196-2c1cb20c-e8e0-421f-a1f3-816ab0206760.png)
![IMG_2665 Medium](https://user-images.githubusercontent.com/67114377/209473247-ae873ea7-e6f6-4e9a-b660-0712368938e4.png)

Optionally: paint the board black


## MAX7219 Dot matrix Module:
Some modules come with a little 5 pins header mounted. Unsolder it such that you can directly solder the 5 cables as shown in the images. (you may have to temporarily remove one led module to be be able to reach the pins)

![IMG_3128 Medium 2](https://user-images.githubusercontent.com/67114377/226123240-84486d59-c51b-4ad7-8674-6d2b109af686.jpeg)![IMG_3129 Small](https://user-images.githubusercontent.com/67114377/226122892-b61f3f1f-e3ce-404a-9627-36d05da8b49b.jpeg)
![IMG_3130 Medium](https://user-images.githubusercontent.com/67114377/226123111-c60b1c0f-66f8-4f0d-ae26-382947744e81.jpeg)

Tie the module with zip ties to the carrier board. Insert one tie through the PCB, then through the carrier board, and then use an other tie to close the connection from the bottom:

![IMG_2850 Small](https://user-images.githubusercontent.com/67114377/226127677-3d955ed0-cb26-43cd-9d96-f35dafae56dc.jpeg)


## Mount the WS2812B led modules

First, insert the wire leads of the xh2.54 female connectors through the base board such that the connector is at the back side of the board. Solder the wires to the modules such that they are not visible. Some panels (depending on e.g. the length of wires) show some random startup behaviour. If that is the case for your panel add a 10k pull-down resistor between V- and Din. In most cases this solves the problem.

![IMG_3131 Medium](https://user-images.githubusercontent.com/67114377/226126386-a6a7189c-0780-4db5-a22b-056d2d4455fc.jpeg)
![IMG_3131](https://user-images.githubusercontent.com/67114377/226164997-93478397-a0a7-4bb3-a8e5-306c1d468933.jpg)
![IMG_2848 Medium](https://user-images.githubusercontent.com/67114377/226126664-b109035c-fd09-4263-bd4e-811a55599f84.jpeg)


Using zip ties (or nuts and bolts), mount the modules onto the carrier board. 
I insert little plastic spacers between the carrier board and the 8x8 lights panels as they are much thinner than the text 8x8x4 module.

![IMG_2846 Small](https://user-images.githubusercontent.com/67114377/226126310-a9cca43b-091f-4692-bb40-1666e3031ecd.jpeg)

These are children's toys you can find at e.g. IKEA:[PYSSLA Beads](https://www.ikea.com/be/en/p/pyssla-beads-mixed-colours-50128572/?utm_source=google&utm_medium=surfaces&utm_campaign=shopping_feed&utm_content=free_google_shopping_clicks_ChildrensIKEA&gclid=Cj0KCQjwwtWgBhDhARIsAEMcxeDizeHesvdKxVqMLlQM_AbjpRi9WPYRn3vhttDQtcuPvP65t-UbcG0aApDFEALw_wcB)


## Mount the buzzer
Use Zip ties of nuts and bolts to mount the buzzer on the carrier board


## Mount the main PCB to the back of the carrier board
Using zip ties (or nuts and bolts), mount the main pcb onto the back side of carrier board:
Before tightening everything, solder the leads of the buzzer to the PCB.

![IMG_3132 Medium](https://user-images.githubusercontent.com/67114377/226134277-18d9ba90-163d-4a6f-8953-bab086adbe4e.jpeg)
![IMG_2859 Medium](https://user-images.githubusercontent.com/67114377/226134280-a20c340d-d980-451c-88b5-4e044974e046.jpeg)![IMG_3133 Medium](https://user-images.githubusercontent.com/67114377/226134355-a73fea6a-64c2-4d70-932f-b1cfe969b165.jpeg)



# Prepare container
Use a template to indicate where to drill holes for the banana connectors, and then drill 8mm holes. Then insert the banana connectors and solder the XH2.54 leads to it as shown in the image below:

![IMG_2861 Medium](https://user-images.githubusercontent.com/67114377/226141675-2d0b89d5-592f-4d7b-935c-7486448f525f.jpeg)
![IMG_2862 Medium](https://user-images.githubusercontent.com/67114377/226141681-4d085cab-56ad-4cd7-9712-9829cc7a272f.jpeg)
![IMG_3127 Medium 2](https://user-images.githubusercontent.com/67114377/226141686-0bbc36a1-1b32-42e0-a576-f4144c042dcd.jpeg)


Make a hole to pass the USB cable through, and connect the USB cable to the ESP32 board. Now drill some holes to attach the spacers between the container and the carrier board, and using screws attach them as shown on the pictures below.

![IMG_3135 Medium](https://user-images.githubusercontent.com/67114377/226167766-b6c38ee1-d9ba-4607-a884-453625479055.jpeg)
![IMG_3134 Medium](https://user-images.githubusercontent.com/67114377/226167774-ce6f36c8-046b-432c-a6dd-7d2745b9551e.jpeg)

Connect the remaining XH2.54 cable (the one coming from the banana connectors) to the main PCB. now glue the carrier board on top of the spacers. (Depending on the type of glue you used you may have to use a clamp for some time until the glue has completely settled).

![IMG_3136 Medium](https://user-images.githubusercontent.com/67114377/226168076-bd59cb60-fab0-4127-b38a-eec07db7863d.jpeg)


You're all set! Close the lid and start using your scoring device. When you power the device, it will show P-500.


