# What is a joystick?

<p align="center">
<img width="400" height="300" src="https://github.com/ptyn7600/snake-game-tilting/blob/main/Images/joystick-potentiometer.png">

<p align="center">
<b> Image 1 - Joystick as Potentiometers

Shown in Image 1, a joystick is simply two potentiometers connected to each other, one for the vertical movement (Y-axis) and other for the horizontal movement (X-axis). A joystick allows us to know how far we are off from the center along either X or Y axis. This helps us to identify fours direction for the game: RIGHT, LEFT, DOWN, and UP. The joystick also allows us to detect PRESS-DOWN. We use the feature to select certain options.

# How to interface it with Arduino

## Description
In this section, we will look into details how to use the joystick. It's always a great idea to test the part before incorporating it into a big project.

In the snake game, similar to the accelerometer, we use the joystick to control the snake. Joystick is also used to choose different modes for the game. Therefore, the goal we want to achieve is to identify when the joystick will give us RIGHT, LEFT, UP, DOWN direction or PRESS DOWN. Let's move on to the next sections to see how we can do it. 

## Hardware - Schematics

Please have your hardware setup following below schematics. You may need to use female-to-male jumpers to connect the Joystick with the Arduino (like what I had in the demonstration video)

<img align="right" width="500" height="250" src="https://github.com/ptyn7600/snake-game-tilting/blob/c3e950c0a8b7d9f31f85b7842e2bc02ca756ca00/Images/joystick.png">

&emsp; <b>Table 1 - Interface joystick 
|     Parts     |     Ports     |
| ------------- | ------------- |
| Joystick GND  |     GND       |
| Joystick 5V   |     5V        |
| Joystick URX  |   Analog A0   |
| Joystick URY  |   Analog A1   |
| Joystick SW   |   Digital 2   |

## Software - Coding

We will do the same test as the accelerometer to the joystick. Please refer to this [code]() and upload it to the Arduino with the earlier setup. Also open your Serial Monitor to decide the threshold you gonna use for each direction. The joystick is a little bit easier to use.
The Arduino reads the data from the joystick by calling analogRead(pin). For example, to read the x position and y position:
```
xPosition = analogRead(URX);
yPosition = analogRead(URY);
```
It is little different to know if the joystick is PRESS DOWN. Since it either outputs 0 or 1, it is digital signal instead of analog, and we will use digitalRead(pin).
```
buttonState = digitalRead(PinSW);
```
By looking the serial monitor and play around with the joystick, here are the thresholds I use for my application.
```
if (yPosition < -20) // UP
if (yPosition > 500) // DOWN
if (xPosition < -20) // LEFT
if (xPosition > 500) // RIGHT
if (digitalRead(PinSW) == LOW) // PRESSDOWN
```

## Demonstration Video

Here is the [video]() showing me testing the joystick.

## Using Joystick in this Project

read_key() function in the [Snake Game Code](https://github.com/ptyn7600/snake-game-tilting/blob/main/Snake_Game/Snake_Game.ino) uses exactly what we have earlier. This function reads the data from the joystick and identify which direction it points to.



