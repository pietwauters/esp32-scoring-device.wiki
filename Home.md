# Keywords
Low cost Scoring device for fencing  (escrime, esgrima, fechten, scherma)

# Introduction
The goal of this project is to create a fully functional (according to [FIE](https://fie.org/fie/documents/rules) rules)  and feature rich (including timer, score, cards, priority, remote control, possibility to add repeaters ...) scoring device for fencing. There are number of related goals:
* Provide a platform to easily add extra features like (wireless) repeaters, connection to video refereeing systems, integrate in competition management systems, provide data for repetition boards ...
* Cooperate with the worldwide fencing community to improve, share and test new ideas

The design goals are:
* Lowest possible cost (currently well below 25-30 €)
* Using only readily available components and modules
* Require limited expertise to assemble
* Designed in a modular way such that depending on the need and available budgets, extra features can be added
* Serve as a development / experimentation platform for future "paperless competitions"
* Possibility to integrate in fixed set-ups

The entire design is build around a ESP32 development module. This results in low cost with a lot of features like networking (Wifi) and BlueTooth, allowing the scoring device to be used in modern competitions.

The remote control is implemented as an [application](https://github.com/pietwauters/remotecontrolapp) running on an Android mobile device.

The device supports the RS422-FPA serial protocol and Cyrano (Ethernet Fencing Protocol 1.1).

Also unwillingness to fight (pasivité, non-combativité) is supported: 
* there is a visualisation of the elapsed time with no hit 
* P-cards can be shown on the device

# Preview
Below are some pictures of a first prototype. The whole design nicely fits into a "lunch box".
To achieve the low cost, the lights modules are re-used to show coloured valid and non-valid hits (white cross), orange "mass" lights, cards and priority.
The text module shows the score, the time, and the match count in an alternating way (when the timer is not running).
To further reduce the cost, there are no buttons on the device. To achieve this, there is an automatic weapon detection mechanism: just connect the 2 fencers, make a double valid hit during 5 seconds, and the device will automatically detect which weapon is being used: epee, foil or sabre. Alternatively, the weapon can be selected using the mobile app.
The remote control is an app running on any mobile device (tablet or phone). Currently only Android devices are supported.

|Valid lights|non-valid lights|
|:---:|:---:|
|![IMG_1479](https://user-images.githubusercontent.com/67114377/158803540-4b400d2e-2fd0-4227-8098-6f40d0ddb6f2.jpeg)|![IMG_1481](https://user-images.githubusercontent.com/67114377/158804410-3556347a-68bb-4cb7-8019-ab5dd7251755.jpeg)|

Below set of images show Priority for Left, mass Light for the right fencer, Yellow and Red Cards for both fencers, and alternating the period, the score and the time.

|Showing Period|Showing Score|Showing Time|
|:---:|:---:|:---:|
|![IMG_1788](https://user-images.githubusercontent.com/67114377/159157440-008f4df9-fd3d-4bf9-92de-e141e67cd8d1.jpeg)|![IMG_1787](https://user-images.githubusercontent.com/67114377/159157455-dc23bf66-928c-4145-b9d6-b0942653fee6.jpeg)|![IMG_1786](https://user-images.githubusercontent.com/67114377/159157462-a4bd6b05-2e80-4dff-87e0-0e1969084f33.jpeg)|

|P-Cards|Unwillingness 2 Fight timer|
|:---:|:---:|
|![IMG_1978_1](https://user-images.githubusercontent.com/67114377/183071277-3b0afda7-8f54-488c-aa60-8254e5643e96.jpg)|![IMG_1972_1](https://user-images.githubusercontent.com/67114377/183066501-cd1e9673-1876-4d81-89b1-b73248ab1819.jpg)|


|Internals of the device being powered from a standard USB power bank.(first prototype)|
|:---:|
![IMG_1482](https://user-images.githubusercontent.com/67114377/158803576-4c40cf8a-1e58-449a-ae27-d463768b2942.jpeg)
![IMG_3137 Small](https://user-images.githubusercontent.com/67114377/226547809-9033ac81-c6cd-47d7-b9c3-af876915b211.jpeg)
![IMG_3138 Small](https://user-images.githubusercontent.com/67114377/226547822-1f42ec28-f52f-431d-8475-4c206c9af1fb.jpeg)

|3D Printed Enclosure|

![IMG_5161](https://github.com/user-attachments/assets/2324a664-fe0f-44d6-ac8a-52740cad79ae)
![IMG_5169](https://github.com/user-attachments/assets/2f8c7069-3414-4302-bd53-c1bb91091d03)
![IMG_5170](https://github.com/user-attachments/assets/8e52b31a-8dee-4a2d-9991-e9dfcb1fae94)

