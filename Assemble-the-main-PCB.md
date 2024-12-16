Start with the shortest components first: 
first the wire bridge(on the bottom side of the PCB), then the resistors, (optionally the female headers for the ESP32 module, you can solder the modules also directly on the main PCB), then the 100nF capacitors, then the BC337 transistor,(optionally) the xh2.54 headers including the first 2 of J4 for 5V supply. Be carefull to mount the XH-2.54 connectors correctly. These are made such that the counter part only fits in one direction. 
Next, mount the 470uF capacitors and finally plug in the ESP32 module into the headers or solder it directly on the PCB.


See also: https://youtu.be/ay1NBKNb2rA


![IMG_2828_2 Small](https://user-images.githubusercontent.com/67114377/226133511-2c64dd78-5289-4e0b-a120-e44d5ec29e10.jpeg)
![IMG_2831 Small](https://user-images.githubusercontent.com/67114377/226133518-ce37c87c-a4d8-420e-96d1-e90e0ce5202d.jpeg)
![IMG_2832 Small](https://user-images.githubusercontent.com/67114377/226133521-b9c60a08-3a56-4724-85aa-6ac55a595784.jpeg)
![IMG_2833 Small](https://user-images.githubusercontent.com/67114377/226133684-18e71a96-bb0d-47b5-b5c7-bc174f491043.jpeg)
![IMG_2836 Small](https://user-images.githubusercontent.com/67114377/226133624-5a874e53-f5d3-4485-8af6-5b6497904d3b.jpeg)
![IMG_2838 Small](https://user-images.githubusercontent.com/67114377/226133699-8ab7cfa8-206c-4e6d-9d36-959c2e6969b2.jpeg)
![IMG_2839 Small](https://user-images.githubusercontent.com/67114377/226133743-9aae5cb1-47b5-4f02-8cfd-ac4a5218acdd.jpeg)
![J4](https://github.com/user-attachments/assets/9481686c-b069-4ccf-beec-d877cc0d4602)

As the buzzer I used comes with its own lead wires, I did not use an XH.54 connector for it. During mounting, I solder these leads directly to the PCB.

As you can see, the lower part of the PBC is not populated with components. This part is for future use:
* It allows to connect the module to a Favero FA-03/05/07 data port. 
* There is also an easy connection to a Bluetooth serial module hc-06.





