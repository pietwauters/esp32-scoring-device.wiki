# Use case 1: No remote

In its most simplest use case, the scoring device is pure stand alone, not connected to the remote control app. The text display (if available) shows the currently detected weapon.
When the device is powered up, it starts in **automatic weapon detection mode** in Epee. To switch to a different weapon, both fencers make a hit on valid surface, continuously for about 5 seconds. Both coloured lights will light up, indicating the device has detected that different weapons are connected, and the switch has happened. The text display will indicate the detected weapon. The fencers can now fence normally.
On foil or sabre, when **both** fencers are disconnected for a long time (more than 1 minute) the device will switch automatically to epee to save power.


# Use case 2: With remote control app connected to the scoring device access point

In this use case the remote control app is running on a device directly connected to the scorings machine's access point. No other networking is involved.
 
## Step1: Connect to Access Point
Open the Wifi setting on your mobile device. Look for a network named EP32_XX (where XX is the number of the scoring machine) and connect to it using the provided password. (The password can be changed in the file FPA422Handler.cpp)
If you use the code as-is, the defaults are:

* SSID: ESP32_01
* Passwd: 010419671

## Step2: Open the remote control app

![Screenshot_2022-05-29-17-35-57](https://user-images.githubusercontent.com/67114377/170878932-c83d6e90-8269-4dac-9e54-ed4ccc8a18f3.png)

As soon as you press any button on the remote control, the text display will start to alternate between score, time and period. This shows that at least one remote control is connected to the device. 

## Step3: Select Match type

Select what type of match is happening using the "Mc" (short for match count) button. Pressing the Mc button will cycle between 
* 1/1 (pools)
* 1/3 (direct elimination (individual))
* 1/9 (team events)



