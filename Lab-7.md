# Summary
In this lab our end goal was to be able to have our robot navigate a U shaped tape line on the floor and be able to turn 180 degrees at the end of each side of the U. Along with a few turns in in the middle. In order to do this we used line detecting sensors and collected readings from them based on if the sensor was over the tape or not. Once we were able to determine of a range for the values collected we could simple use and "if" statement in order to control the actuators. 

# Materials
* Arduino Software
* Laptop
* Redbot

# Procedure for Assembly
1. Correctly Wire RedBot
2. Connect the RedBot to the Arduino
3. Connect both to Laptop
4. Take the code from the previous lab that enabled the RedBot to move in a straight line and  adjust it so that the RedBot is able to follow a simple black line on the floor.

![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/LAb%207-1.large)

5. Next we wanted the robot to continue straight until it came to a black line. Then we needed it to stop and complete a 180 degree turn.

![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/Lab%207%20-%202.large)

# Equipment used for testing

* Floor
* Black tape

# Procedures for Testing 

* Upload code to RedBot
* Place RedBot on black U shaped tape

# Data

* As expected the RedBot was able to follow the tape on the floor and complete all maneuvers that it was programmed to do

# Discussion 

Before we could start coding we had to gather some values that we could use as the range for the sensor. We measured the voltage from the sensors when they were placed over the black tape and when the sensor was over the white tile. We could see these numbers in the serial window of the Arduino program. Now that we had our values and range we could write the Else if statement that would tell the RedBot to turn 180 degrees when a certain value was measured by the sensor. After the sensor read the values or code would tell the wheels to spin in opposite directions thus making our robot complete a 180 degree turn.

Our next else if statement controlled the wheels and told which one to stop in order to stay on the black tape. 

The final else if statement that we made was to supply the power to the motors on both of the wheels.

Some difficulties that we encountered in our coding was having the else if statements in the correct order. Outside of the code we were having trouble with our robot not getting enough power to continue moving. We soon realized with the Arduino and the breadboard on the back of the robot it was creating too much drag on the plastic fin that was stabilizing our robot.

In conclusion this lab showed us how to read values from sensors and use the code to adapt the way our robot preforms.  