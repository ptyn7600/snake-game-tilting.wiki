# What is MPU6050?

<p align="center">
<img width="500" height="250" src="https://github.com/ptyn7600/snake-game-tilting/blob/d58a7a9808a607b64aa4791a4a613b52597967c2/Images/MPU6050.jpeg">

<p align="center">
<b> Image 1 - MPU6050 Chip

MPU6050 can be used to measure rotation along three axes and acceleration, detect vibration, shock, etc. To do all of this, MPU6050 has both an accelerometer and a gyroscope on it that helps to give a much more accurate results.

On the chip, we have a voltage regulator that regulate the 5V input voltage to 3.3V for operating the chip. It's not shown on Image 1 but the chip also has three 16-bit analog-to-digital converters that simultaneously sample the 3 axis of movement (along X, Y and Z axis). Beside measuring the movement along those 3 axes, MPU6050 can measure acceleration and temperature. However, we are not using these features in this project, so we are not going into details about them. Another important feature is that the chip provides I2C communication with the Arduino via the connection between the SDA (data line) and SCL (clock line) of the chip and Arduino's. The ADO pin determines the I2C address of the module. If you leave it unconnected, the default address is 0x68. If you connect it to 3.3V, the address becomes to be 0x69. 

To find more details about how MPU6050 works, please refer to this [link](https://lastminuteengineers.com/mpu6050-accel-gyro-arduino-tutorial/).
# How to interface it with Arduino

## Description

In this section, we will look into details how to use the accelerometer MPU6050. It's always a great idea to test the part before incorporating it into a big project.

In the snake game, we use the accelerometer to control the snake. Therefore, the goal we want to achieve is to identify when the accelerometer will give us RIGHT, LEFT, UP, and DOWN direction. Let's move on to the next sections to see how we can do it. 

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
Here is the [code](https://github.com/ptyn7600/snake-game-tilting/tree/main/accelerometer) for the test. Let me explain what some key ideas in the code. 
First, to use the I2C communication, we need to include below library.
```
#include "Wire.h"
```
As we see in the schematic, we leave the ADO pin unconnected. Therefore, the default I2C address is 0x68.
```
const int MPU_ADDR = 0x68; 
```
Inside loop(), we begin a serial monitor for debugging purpose.
```
Serial.begin(9600);
```
Then, we will set up the 2IC communication. 
```
Wire.begin();
Wire.beginTransmission(MPU_ADDR); 
Wire.write(0x6B); 
Wire.write(0);
Wire.endTransmission(true);
```
Then the code in loop() will read the data and print it to the serial monitor. We can upload the code, pull up the serial monitor, and play around with your MPU6050 chip board. You will see how the numbers changes when you tilts to different direction. This is how I determine when we will get RIGHT, LEFT, DOWN, or UP. Below are the conditions I got for those four direction:
```
if(accelerometer_x < -5000) // DOWN
else if(accelerometer_x > 5000) // UP
else if(accelerometer_y < -5000) // RIGHT
else if(accelerometer_y > 5000) // LEFT
```
## Demonstration Video
Here is the [video]() showing me testing the accelerometer.

## Using Accelerometer in this Project
read_accelerometer() function in the [Snake Game Code](https://github.com/ptyn7600/snake-game-tilting/blob/main/Snake_Game/Snake_Game.ino) uses exactly what we have earlier. This function reads the data from the MPU6050 and identify which direction it points to.


