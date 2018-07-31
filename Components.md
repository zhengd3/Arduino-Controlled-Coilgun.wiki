# Components

* 1x 8mm Barrel
* 4x Lithium batteries with charger.
* Magnet/Enameled Wire
* 1x Arduino Uno R3
* 2x Sensors - LM393 Correlation Photoelectric Sensor
* 2x MOSFETs - IRF3205
* 1x Comparator - LM358
* Projectiles (Iron nails)
* Wires
* 2x 1000 Ohm Resistor

# Component Description

### Comparator

![](https://i.imgur.com/ZaR65GT.png)

The comparator is connected according to the circuit above and it will output the 24V when its positive side have larger voltage than its negative, and vice versa. A 2.5 V signal is connected to the negative side and the positive will have the input from the Arduino digital pin. In that case, when the digital pin is set to be 5v, the comparator will send the voltage obtained from the 16.8 supply to the gate of the MOSFET.

### LM358

![](https://i.imgur.com/Hmc0Rm3.png)

The LM358 has two comparator build in one chip, which is enough for driving two MOSFET, the pin 1 is the output signal connected to the gate of MOSFET, pin 2 is connected to Arduino digital pin and pin 3 is a 2.5 signal. The pin 4 is the ground and pin 8 is the 16.8 V power supply.

### Photoelectric Sensor

![](https://i.imgur.com/V23haFH.png)

The sensor is connected similar as the figure 5 shows, for the actual sensor, it will send a 5 V output when the light from the led emitter to the receiver is blocked, and a 0 V when the receiver is getting the light from the emitter.
About the IGBT: 
insulated-gate bipolar transistor (IGBT) is a three-terminal power semiconductor device primarily used as an electronic switch. IGBT combines high efficiency and fast switching, and it can work under higher voltage and current than the MOSFET can. Since we are connecting the coil direct to the high current power supply, that is one of the reason we first consider using the IGBT instead of the MOSFET.