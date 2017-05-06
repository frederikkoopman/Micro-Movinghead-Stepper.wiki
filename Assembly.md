# Assembly of the Micro Movinghead
Since the assembly of the micro movinghead is not straight forward here is a small explanation.
## Step 1: Soldering the PCB
I assume that you know how to solder. All components are labeled on the PCB so it should be relative straight forward. Nevertheless here are a few tips:
* The sooner a component is soldered on the PCB the more heat it will receive so start with components that can handle the heat better (IC sockets, resistors, capacitors and connectors) and end with more thermo delicate components (IC’s)
* IC's do not need IC socket, however if you want to be able to update the atmega328p with newer versions of software it needs to be removable so an IC socket is necessary. Also the MAX485 can easily fail in case of power surges of the DMX line, therefore an IC socket for these IC is recommended
* Bend IC connectors slightly inward
* Do not use to tick solder and use solder with flux core
* **With the input PCB solder the header on the backside of the PCB.**
* **With the tm1637 display de-solder the header and solder it back on the backside of the PCB with the pins going inwards.**

More tips can be found on [here](https://learn.sparkfun.com/tutorials/how-to-solder---through-hole-soldering).

## Step 2: Program the Atmega328p and bootload a new Atmega328p
Now upload the software to the Arduino and remove the Atmega328p from the Arduino. This IC is ready for the PCB. To make your Arduino not useless you need to install a new boatloaded Atmega328p, There are more ways than one to do this. I will only tell one way I found the simplest to do. First get another Arduino Uno R3, this board does not need to have a removable IC (some Arduino from china use a SMD IC instead of the DIP-28). On this board upload the “ArduinoISP” (in Examples). Now set the programmer to “Arduino as ISP” (in Tools). Now connect to Arduinos as can been seen below.

![](https://cdn.sparkfun.com/assets/3/b/d/8/1/523b53bb757b7f01268b456a.jpg)
(Source: https://learn.sparkfun.com/tutorials/installing-an-arduino-bootloader)

Now install a new Atmega328p on the empty board and click on “Burn Bootloader” (in Tools) and wait for it to be ready. The board is now ready to be used as a normal Arduino again. **Do not forget to put the programmer back on “AVRISP mkII” when you are ready.**

## Step 3: Install the ICs
Now place the last ICs (MAX485 and Atmega328p) in the IC sockets. The results of the work so far should look like the image below.

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/PCBs.jpg?raw=true)

## Step 4: Prepare the led
Cut 4 wires (black, red, green and blue) of 20cm. Make sure you use flexible wires of approximately 0,2 mm2, too big and it will not fit and to small the cable will get to warm. Solder the black wire to all the plusses (anode) or the common anode, the red, green and blue wire to minus (cathode) red, green and blue respectably, solder the wires in such a way that the wire go to one side of the star. Mount the led on the heatsink using the tape. The result should look something like this:

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/LED.jpg?raw=true)

As an option you can put a small amount of superglue, epoxy or any other hard glue on the wire right after the solder connection this make sure it will not break easily due to fatigue.
 
## Step 5: Assembly of the Micro movinghead

Place the lens in the head from the inside. Thread the wires from the led through arclike hole and place the led with heatsink on top. Fix using a single M2x30 bolt with nut. Do mind the hole with the hexagon is for the nut. The result should look like this:

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/head.jpg?raw=true)

Now prepare the Yoke, first cut or saw the support (marked in red below). 

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/support.png?raw=true)

Next using a M2 tap make threads in the hole marked red below.

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/yoke.png?raw=true)

Prepare the micro switch by soldering 2 wires to it on the NO and C port. Use the 18cm black and yellow wire. And mount the 1x2 female header.

Now thread the connector of the stepper motor through its hole marked green above to the bottom of the yoke. Next thread the wires from the micro switch from the inside through the same hole. Next place the micro switch in the correct orientation in the yoke and fix using a M2x8 screw. Now thread the wire from the head in the same way you did with the micro switch. Now thread both the micro switch wires and the led wires to the bottom of the yoke and connect a NSR header on the led wires. Again the result should look like in the pictures below.

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/YokeWires.jpg?raw=true)
![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/YokeMS.jpg?raw=true)

Next fix the motor with 2 M4x5 bolts and use the nuts at the motor side, they will lock against the casing of the motor. Now place the head on the motor shaft as far as it will go. The yoke is ready, see picture below.

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/Yoke.jpg?raw=true)

Prepare the other microswitch by soldering 2 wires to it on the NO and C port. Use the 10cm black and blue wires. And mount the 1x2 female header.

Prepare the mainbody by placing and fixing the display and input PCB by using 5x M2x8 bolt and nuts. The bolt needs to come from the outside. Also make sure the display is the right side up. Now again using a M2 tap make threads in the hole for the micro switch and fix the micro switch using an M2x8 bolt. The result should look like below.

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/Mainbody.jpg?raw=true)

Now thread all the wires coming out of the Yoke through the hole. Mount the stepper motor using 2x M4x5 bolts. Make sure the wires from the Yoke come out on top of the stepper motor and have enough play since these will move. Again see below.

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/MainbodyWires.jpg?raw=true)

Place the yoke on the motor shaft. You know the drill.

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/Body.jpg?raw=true)

Now it's time to connect everything to the main PCB. In the pictures below you can find where everything should be connected to and how. For both sensor the polarity does not matter.

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/Connections.jpg?raw=true)
![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/MainbodyConnections.jpg?raw=true)

The Result should look like the picture below.

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/Wires.jpg?raw=true)

Next place the PCB inside the mainbody and fix using 4x Neutrik A-Screw-1-8. 

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/BodyAssembled.jpg?raw=true)

Now place the cover on it and fix using again 4x Neutrik A-Screw-1-8.   

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/MicroMH.jpg?raw=true)
![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/MicroMH2.jpg?raw=true)

## Step 6: Optional truss coupler
With the slideonfastner it is possible to connect a truss coupler to the Micro Movinghead. Simply place a M10 bolt in the slideonfastner and truss coupler and fasten. Next slide the slideonfastner into place on the Micro Movinghead.  There is no safety used however the Micro Movinghead is very light and the DMX cables will hold the weight in case of a fall. However professional use and use above people is not recommended.

![](https://github.com/frederikkoopman/Micro-Movinghead-Stepper/blob/master/wiki/images/MHTruss.jpg?raw=true)

