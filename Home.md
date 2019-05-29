Welcome to the fishfeeder wiki!

[[Wiring]]
# Wiring
The wiring of the servo motor must be as shown on the following diagram. 
The TP1 (EZ_VBUS) and TP3 (GND) are located near the USB connector of the
EXP430G2 board. The P2.1 is the 9-th pin of the J1 connector. A 1K resistor 
must be soldered between the Servo +5V and PWM wires. 
 
<pre>
 TP1 o---------------------------*------------------o Servo +5V
                                 |
                                +++
                                | |
                                | | 1K Resistor
                                | |
                                +++
                                 |
P2.1 o---------------------------*------------------o Servo PWM

 TP3 o----------------------------------------------o Servo -
</pre>

# Firmware upload

Load the source into Energia with *File/Open* and choosing the file **fishfeeder.ino**. 
Connect the MSP-EXP430G2 kit to the USB port of the computer and press the *Upload* button.
The Energia should compile and upload the binary. Disconnect the kit after downloading.

# Mechanical

Print the STL files from the **stl** folder:
  - cap.stl
  - drum.stl
  - stand.stl
  - stand2.stl
  - brackets.stl

The following diagram shows the assembly:

![Exploded](https://github.com/alpinistbg/fishfeeder/blob/master/snapshot01.png)

The parts named *stand* (lime) and *stand2* (blue) must be glued together. Then the
*servo* (gray) must be attached with the help of 4 miniature screws through the 
*brackets* (cyan) to the back of the *stand2* (blue).

Attach the leg of the *stand2* (blue) on suitable place above the water in the fish tank,
make sure there is an opening for the food to salt down.

The servo lever (comes together with the servo motor) must be hot-glued to the centre of 
the back side of the *drum* (magenta) container as shown. In that way the drum can be 
easily attached or detached from the axle of the servo.

![Exploded](https://github.com/alpinistbg/fishfeeder/blob/master/img/drum_arm.jpg)

Put some fish food granules into the drum, close it with the *cap* (pink) and attach the 
drum to the axle of the servo by pushing it against. Make sure the drum opening is pointed 
upwards.

![Exploded](https://github.com/alpinistbg/fishfeeder/blob/master/img/drum_attch.jpg)

Power up the MSP-EXP430G2 board by connecting the USB cable to the wall adapter. The first 
feeding will be after 20 seconds. The subsequent feedings will be on 24-hour intervals.

# Test

Click on the picture to see the video.

<a href="http://www.youtube.com/watch?feature=player_embedded&v=y6T0vM37KqI
" target="_blank"><img src="http://img.youtube.com/vi/y6T0vM37KqI/0.jpg" 
alt="Test" width="240" height="180" border="10" /></a>

