# Schematic

![](https://i.imgur.com/IT5ihnH.png)

Above is our schematic for our coilgun. The sensors are connected as INPUTs to Arduino pin #10 and #3, while pin #7 and #5 are OUTPUTs connected to the LM358 comparator. The comparator is then connected to the MOSFET transistor, which if the transistor receive a HIGH, it will open the gate enabling the circuit for the coils to be connected with its ground, thus turning on the coil. Each coils are powered by 4 Lithium batteries; one end if the coil is connected to the Source of the MOSFET and the other end is hooked up with the positive side of the battery. The battery’s negative side is connected with the Drain of the MOSFET, so when the GATE is turned on, Source and Drain will be connected allowing currents to pass through.

We used 4 of the 18650 Lithium batteries with 4.2V when fully charged and they are connected in series to provide a 16.8V (4.2V * 4) power supply. This voltage is enough to turn on the IRF3205 MOSFETs.

Our coil structures are that two coils are both about 1.8 inches in length, with 9 layers total for each coil. Each layer is held together by super glue.

# Arduino Code

![](https://i.imgur.com/qjgFHai.png)

The figure above is our arduino code for the our coilgun. It is pretty self explanatory. One thing to keep in mind is that the duration that coil #2 is turn on is much less than the duration of coil #1, this is because as it passes coil 1, it already have enough acceleration therefore it doesn’t need to be on for that long.

