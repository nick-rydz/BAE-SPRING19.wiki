# Introduction
In this lab we gained a greater understanding of actuators and red boards. Also we learned how an h bridge and Arduino can be paired together. By using light two light sensors we were able to control a small motorized car and give it simple directions (left/right turn, speed, etc).   

# Materials / Equipment 
* -Red bot
* -Arduino board and software# 

# Assembly
* -Assemble red bot with Arduino and h bridge. 
* -Connect all wires in corresponding places, make sure to keep wires out of the way of the wheels
* -Connect Arduino to computer 

# Equipment used in testing
* -Fluke multimeter
* -tape
* -flashlight
* -stopwatch

# Procedures
1. Place red bot on the black table top
2. Use the multimeter and place the black lead on the GRND sensor, place the red on output voltage. record voltage
3. Cover the sensor with hand record voltage 
4. Shine flashlight on sensor, record voltage
5. Put the red bot on the white tile, record voltage
6. Place the sensor on the red bot over the black tape on the floor
7. Repeat steps 1-6 for right sensor
8. Build a code on the Arduino software that will read and output the voltage from each sensor. Repeat steps 1-6
![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/code.large)
9. Slightly modify this code in order to read X if the sensor is over the black tape and O if it is not
![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/2nd%20pic.large)
10. Next we needed to create a code for the Arduino that is able to move the robot at a controlled speed of low, medium and high. In order to do this we needed to adjust the PWM setting of each of the two motors on the robot. For the high speed we set the PWM to 255, which is the max PWM. Medium we set to 200 and low was set to 125. 
 ![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/4th%20pic.large)
11. Next we needed to determine how long it would take the robot to travel 10 tiles on the floor (10 feet)
12. Next in order to get the robot to turn on command we needed to slow down one of the wheels on the robot depending on if we wanted to the robot to turn left or right. We are able to do this by adjusting the PWM.
 
![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/6th%20pic.large)

13. Now we need the robot to travel 10ft forward and then travel 10ft backwards. Using the time we recorded that told us how long it took the robot to go 10ft we can set a delay in the code and then switch the low and high setting in the code to reverse direction. 

![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/5th%20pic.large)

14. Now we want to modify the code so that when the robot drives 5ft and then runs over a black piece of tape it will come to a stop. 

![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/7th%20pic.large)

# Results

![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/8th%20pic.large)

Above is the data we have gathered from the fluke multimeter regarding the light sensors and voltage.

![](https://github.com/nick-rydz/BAE-SPRING19/blob/master/3rd%20pic.large)

Above are the results of how long it took the robot to travel 5 and 10 ft

# Conclusion
Some problems that we encountered in our procedures were the code. We were having some trouble with the phrasing of the code at first. Another is our batteries that supplied power to the entire operation were very low at first and needed to be changed. And when the robot was driving some of the wires became disconnected. 

Problems aside, this lab was able to demonstrate the functionality of the the Arduino and H bride. It was also able to show us how we can use them to read data and then supply a command to our robot to make it preform different maneuvers and commands. 

