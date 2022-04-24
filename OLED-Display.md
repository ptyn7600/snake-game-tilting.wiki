# What is OLED Display?

<p align="center">
<img width="700" height="250" src="https://github.com/ptyn7600/snake-game-tilting/blob/main/Images/OLED.jpeg">

<p align="center">
<b> Image 1 - OLED display

OLED (Organic Light-Emitting Diode) Display is an alternative for the LCD display. If you have work with LCD display before, we may have known that LCD display requires a lot of connections, which is so bothersome. OLED Display is so much better to use, and we are going to use the left one showed in image 1. 

If you are into how the OLED display works, please refer to this [link](https://www.explainthatstuff.com/how-oleds-and-leps-work.html). For now, we will move on to use it in our project.

# How to interface it with Arduino

## Description

In this project, we use the OLED display to display the whole game. To show the snake or any thing is moving or changing, we actually simply changing the display for every a certain amount of time, say 20ms in our project. You can definitely change this in the code. The OLED Display is using the I2C communication to interact with the Arduino. Let's move on testing it. 

## Hardware - Schematics
<img align="right" width="500" height="250" src="https://github.com/ptyn7600/snake-game-tilting/blob/d679c64f318ea1b0a1182fe835c29d7803050e4f/Images/helloWorldOLED.jpg">

&emsp; <b>Table 2 - Interface OLED

|     Parts     |     Ports     |
| ------------- | ------------- |
| OLED SDA      |   Analog A4   |
| OLED SCL      |   Analog A5   |
| OLED VCC      |     5V        |
| OLED GND      |     GND       |

## Software - Coding
Once you set up your OLED with the Arduino shown the schematics section, you are ready to try this [testing code](https://github.com/ptyn7600/snake-game-tilting/blob/main/HelloWorld/HelloWorld.ino). It will print out "Hello World" to the screen, shown in Image 2 below. 

<p align="center">
<img width="700" height="250" src="https://github.com/ptyn7600/snake-game-tilting/blob/d679c64f318ea1b0a1182fe835c29d7803050e4f/Images/helloWorldOLED.jpg">

<p align="center">
<b> Image 2 - OLED display "Hello World"

## Using OLED in this Project


