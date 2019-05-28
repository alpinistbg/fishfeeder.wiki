Welcome to the fishfeeder wiki!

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

# Mechanical
The servo lever part must be hot-glued to the cylindrical container as shown.

![](snapshot01.png)
