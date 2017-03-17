# Assembly of the Micro Movinghead
Since the assembly of the micro movinghead is not straight forward here is a small explanation.
## Step 1: Soldering the PCB
I assume that you know how to solder. All components are labeled on the PCB so it should be relative straight forward. Nevertheless here are a few tips:
* The sooner a component is soldered on the PCB the more heat it will receive so start with components that can handle the heat better (IC sockets, resistors, capacitors and connectors) and end with more thermo delicate components (IC’s)
* IC's do not need IC socket, however if you want to be able to update the atmega328p with newer versions of software it needs to be removable so an IC socket is necessary. Also the MAX485 can easily fail in case of power surges of the DMX line, therefore an IC socket for these IC is recommended
* Bend IC connectors slightly inward
* Do not use to tick solder and use solder with flux core

More tips can be found on [here](https://learn.sparkfun.com/tutorials/how-to-solder---through-hole-soldering).

## Step 2: Program the Atmega328p and bootload a new Atmega328p
Now upload the software to the Arduino and remove the Atmega328p from the Arduino. This IC is ready for the PCB. To make your Arduino not useless you need to install a new boatloaded Atmega328p, There are more ways than one to do this. I will only tell one way I found the simplest to do. First get another Arduino Uno R3, this board does not need to have a removable IC (some Arduino from china use a SMD IC instead of the DIP-28). On this board upload the “ArduinoISP” (in Examples). Now set the programmer to “Arduino as ISP” (in Tools). Now connect to Arduinos as can been seen below.
![](https://cdn.sparkfun.com/assets/3/b/d/8/1/523b53bb757b7f01268b456a.jpg)
(Source: https://learn.sparkfun.com/tutorials/installing-an-arduino-bootloader)

Now install a new Atmega328p on the empty board and click on “Burn Bootloader” (in Tools) and wait for it to be ready. The board is now ready to be used as a normal Arduino again. **Do not forget to put the programmer back on “AVRISP mkII” when you are ready.**

## Step 3: Install the ICs
Now place the last ICs (MAX485 and Atmega328p) in the IC sockets.
## Step 4: Prepare the led
Cut 4 wires (black, red, green and blue) of 20cm. Make sure you use flexible wires of approximately 0,2 mm2, too big and it will not fit and to small the cable will get to warm. Solder the black wire to all the plusses (anode) or the common anode, the red, green and blue wire to minus (cathode) red, green and blue respectably, solder the wires in such a way that the wire go to one side of the star. Mount the led on the heatsink using the tape. The result should look something like this:

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/Wiki/images/LED.png?raw=true)

As an option you can put a small amount of superglue, epoxy or any other hard glue on the wire right after the solder connection this make sure it will not break easily due to fatigue.
 
## Step 5: Assembly of the Micro movinghead

### Assemble the head
Place the lens in the head from the inside. Thread the wires from the led through arclike hole and place the led with heatsink on top. Fix using a single M2x30 bolt with nut. Do mind the hole with the hexagon is for the nut. The result should look like this:

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/head.jpg?raw=true)

Next glue the lens in the ledlensholder. Now get the led wires through the yoke_wireside, this is easiest when done one by one and the end is pre bent. Then get the wires through the yoke_servoside and into the mainbody_upperpart, again one by one is the easiest. Next place the yoke_wireside en screw in place with a single Neutrik A-Screw-1-8. Now place the yokecover in the correct slot.

Next mount a connector on the led wires.

![](https://github.com/frederikkoopman/Micro-Movinghead/blob/master/Wiki/images/LED_connector.png?raw=true)

Now connect the servos and the led to the PCB. The pan servo is connected to JP1 and the tilt servo to JP3.

![](https://github.com/frederikkoopman/Micro-Movinghead/blob/master/Wiki/images/PCB_connected.png?raw=true)

Next place the PCB in the mainbody_upperpart and screw in place, also screw the XLR connectors in place. The final step in to screw the mainbody_lowerpart in place. The slideonfastner tracks are on the same side al the connectors. The Micro Movinghead can be used now.

![](https://github.com/frederikkoopman/Micro-Movinghead/blob/master/Wiki/images/MH.png?raw=true)


## Step 6: Optional truss coupler
With the slideonfastner it is possible to connect a truss coupler to the Micro Movinghead. Simply place a M10 bolt in the slideonfastner and truss coupler and fasten. Next slide the slideonfastner into place on the Micro Movinghead.  There is no safety used however the Micro Movinghead is very light and the DMX cables will hold the weight in case of a fall. However professional use and use above people is not recommended.

![](https://github.com/frederikkoopman/Micro-Movinghead/blob/master/Wiki/images/MH_truss.png?raw=true)


