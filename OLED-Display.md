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
<img align="right" width="500" height="250" src="https://github.com/ptyn7600/snake-game-tilting/blob/3461d7f15cdd8bc90e157fdbc8022a721c957da2/Images/oled.png">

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
<img width="600" height="500" src="https://github.com/ptyn7600/snake-game-tilting/blob/d679c64f318ea1b0a1182fe835c29d7803050e4f/Images/helloWorldOLED.jpg">

<p align="center">
<b> Image 2 - OLED display "Hello World"

If your OLED shows nothing, check your hardware setup again. Also, make sure you install the correct library for the OLED. For the OLED I bought, I used U8glib.h library. Some OLEDs from Adafruit use the Adafruit library, so double-check what you need by looking at the part you bought.
```
#include "U8glib.h"
```
It's pretty simple to use the OLED. Follow this syntax to set the display
```
  u8g.firstPage();
  do
  {
    // print something in here
  } while (u8g.nextPage());
```
To set the font, simply use setFont(). In this game, we use two types of fonts:
```
// For big size font
u8g.setFont(u8g_font_gdr14r);
// For small size font
u8g.setFont(u8g_font_9x18);
```
To set the position to print:
```
u8g.setPrintPos(vertical, horrizontal);
```
To print something out:
```
u8g.print("Something here");
```
To draw a box:
```
u8g.drawBox(xLength, yLength, xStart, yStart);
```
To draw a frame of a box:
```
u8g.drawFrame(xLength, yLength, xStart, yStart);
```
That is all you need to know in the code to use the OLED display. In the last section, I will show you the code that we use frequently in the game.

## Using OLED Display in this Project
Applied what I show earlier, here are some examples of the OLED display used in the game. 
This example shows the page where we allows to select the game mode:
<img align="right" width="500" height="300" src="https://github.com/ptyn7600/snake-game-tilting/blob/main/Images/OLEDexample1.jpg">
```
 u8g.firstPage();
 do
 {
   u8g.setFont(u8g_font_9x18);
   u8g.setPrintPos(30, 20);
   u8g.print("CONTROL");
   u8g.setPrintPos(5, 40);
   u8g.print("Tilting");
   u8g.setPrintPos(5, 60);
   u8g.print("Joystick");
 } while (u8g.nextPage());
```
This example draws frame for the snake to move within. Image next to it shows a capture of the game:
<img align="right" width="500" height="300" src="https://github.com/ptyn7600/snake-game-tilting/blob/98bf5381c4b895fa9a95471fedc5f2b7c4ec47d3/Images/OLEDExample2.jpg">
```
// ---------- Draw the playing area box ------------
    u8g.drawFrame(box_x, box_y, box_x_length, box_y_length);
// ----------- Show the score ----------------------
    u8g.setFont(u8g_font_5x7);
    u8g.setPrintPos(box_x_length + 1, 6);
    u8g.print(" Score");
    u8g.setPrintPos(box_x_length + 13, 16);
    u8g.print(score);
```

