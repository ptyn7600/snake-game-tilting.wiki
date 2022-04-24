# What is accelerometer?

<p align="center">
<img width="500" height="250" src="https://github.com/ptyn7600/snake-game-tilting/blob/d58a7a9808a607b64aa4791a4a613b52597967c2/Images/MPU6050.jpeg">

# How to interface it with Arduino

## Description

In this section, we will look into details how to use the accelerometer MPU6050. It's always a great idea to test the part before incorporating it into a big project.

In the snake game, we use the accelerometer to know whether the player tilts to the RIGHT, LEFT, UP, or DOWN. Therefore, the goal we want to achieve is to identify when the accelerometer will give us RIGHT, LEFT, UP, and DOWN direction. Let's move on to the next sections to see how we can do it. 

## Hardware - Schematics

First, we need to have our hardware setup by following the below schematics. One note is that in the testing code, we use 4 extra LEDs to better see the results. It's optional, but if you want to do that, simply connecting those LEDs respectively to digital pin 3,4,5,6 and the GND. Remember to include a resistor, suggested 220k, for each LED. 

<img align="right" width="500" height="250" src="https://github.com/ptyn7600/snake-game-tilting/blob/6631c960aad14a4ed7882d9284d41a23bec91c15/Images/accelerometer.png">

&emsp; <b>Table 1 - Interface Accelerometer
|         Parts |     Ports     |
| ------------- | ------------- |
| Accelerometer VCC    |     5V        |
| Accelerometer GND    |     GND       |
| Accelerometer SCL    |  Analog A5    |
| Accelerometer SDA    |  Analog A4    |

## Software - Coding
Here is the [code](https://github.com/ptyn7600/snake-game-tilting/tree/main/accelerometer) for the test. 

## Demonstration Video
Here is the video showing me testing the accelerometer.

## Using Accelerometer in this Project



