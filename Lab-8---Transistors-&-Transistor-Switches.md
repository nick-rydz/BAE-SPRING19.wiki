# Summary
The purpose of this lab is to control currents using transistors and switches. To demonstrate this we constructed multiple circuits that were used to control things such as an Led or a fan.  

# Materials used

* breadboard
* led 
* fan
* diode
* resistors
* wires
* button
* transistor

# Assembly
## Circuit 1
![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/circuit%201%20.jpg)

## Circuit 2
![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/C2%20jpeg.png)

## Circuit 3
![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/C4.jpg)

## Circuit 4
![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/C4.jpg)

## Circuit 5
![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/C5.jpg)

# Testing Equipment 
* Arduino Software
* Fluke multimeter

# Procedures
1. For circuits 1-4 record voltages at spots indicated in schematics.
2. use these values to calculate the voltage drop.
3. On circuit 5 record voltages at indicated positions in the circuit.
4. Record 4 midpoint values for circuit 5 and use these to calculate the voltage drop
5. Create Arduino code for the fan motor that turns the fan off for 10 seconds, then have the code ramp up the fan for 30secs, then go to full speed for 10 seconds, and then ramp back down for 30 secs and repeat in a continuous loop. 

*code below*

![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/Screen%20Shot%202019-03-25%20at%2010.31.26%20PM.png)  


# Results / Data collected

Resistor values

![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/Screen%20Shot%202019-03-25%20at%2010.36.17%20PM.png)

Circuit 1
![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/Screen%20Shot%202019-03-25%20at%2010.36.23%20PM.png)

Circuit 2
![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/Screen%20Shot%202019-03-25%20at%2010.36.30%20PM.png)

Circuit 3
![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/Screen%20Shot%202019-03-25%20at%2010.36.37%20PM.png)

Circuit 4
![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/Screen%20Shot%202019-03-25%20at%2010.36.45%20PM.png)

Circuit 5
![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/Screen%20Shot%202019-03-25%20at%2010.36.50%20PM.png)

# Discussion Questions

3d.Discussion  Question:  How  does  the  current through the button compare between circuits 1 and 2?

-When the switch is on the current through 1 is 0.001A and for circuit 2 it is 0.00006A or .06 Ma. If the switch is off the current through both should be zero. In our case it was not exactly zero but very close.

3e. Discussion  Question:  What  is  the  voltage  drop (VCE) across the transistor (Q1) when the LED is on? In this state, the  transistor  should  be  operating  in  the  saturation  region.  The datasheet  mentions  a  maximum  voltage  drop  (VCE)  of  1.2V.  We would actually like a much smaller value, such as the fraction of a volt that you measure across the switch, S1, when it is pressed. How  does  your  measured  VCE    compare  to  the  ideal  or  the maximum listed in the datasheet?

- For circuit 2 the voltage drop that was measured across the transistor in the circuit was 0.23V. This voltage is idael.

5a. Discussion  Question:  What  is  the  voltage  drop  (VCE) across the transistor (Q1) when the motor is on? How does this compare with the circuit that switched the LED?

- When the motor is on the voltage drop across the transistor is 0.576V. 

5b. Discussion Question: How much current is going through the  motor?  How  does  this  compare  to  the  current  that  the  LED  circuit used?  If  the  switch  was  only  just  barely  able  to  meet  the  current requirements of the LED, could it support the motor directly or would the transistor switch be required?

- In circuit 2 about 0.0014A is passing through the led, in circuit 4 0.05A is passing through the fan motor. The motor in this case draws more current than the LED.

How does the gain and saturation voltage vary between the circuit configurations?

- Because the fan motor is requiring more power the gain is greater in circuit 5 and the saturation voltage is lower in circuit 5 than the other circuits.

# Conclusion
Some problems that we encountered during out set up and testing were making sure the wires were in the right places and if we had completed the circuit how the schematic wanted us to. Also double checking our code to make sure the syntax and order of things were correct. After we worked though all of those errors and obstacles we were able to observe the uses and capabilities of transistors and transistor switches. We learned that they can be paired well with micro controllers which will help our team greatly in our final projects. 
