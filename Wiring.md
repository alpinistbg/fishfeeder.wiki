The wiring of the servo motor must be as shown on the following diagram. 
The TP1 (EZ_VBUS) and TP3 (GND) are located near the USB connector of the
MSP-EXP430G2 board. The P2.1 is the 9-th pin of the J1 connector. A 1K resistor 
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

The location of the TP1, TP3, P2.1 on MSP-EXP430G2 board is as shown:

![Exploded](https://github.com/alpinistbg/fishfeeder/blob/master/img/wiring.png)

