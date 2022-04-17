# Diagram
Figure 1 shows the flow of the program. Let me explain it to you in detail.<br/>

<p align = "center">
<img src = "https://github.com/ptyn7600/snake-game-tilting/blob/main/Images/flow_Chart.png">
</p>
<p align = "center">
<b>Figure 1 - Flow Chart of the Program
</p>

# Explanation
I will explain the flow of the program in this section. However, I will get into how to implement the logic with the code in [(?)this page]().
## Setup
In this stage, we will set up the output/input pin, an accelerometer, and serial print for debugging purposes. At the end of this setup, we will call the *welcome()*.
## Welcome
In this function, we just print out a welcome window to show some basic information about the running program. 
## Loop
Next, we go into the loop. It contains an infinite while loop that helps the program to start a new game when you lose the game. Within the while loop, it calls 3 functions: *reset()*, *choose_game_control()*, and *snake()*.
## Reset
This is the first function called within the while loop in the *loop()* method. *reset()* function will reset all the parameters used in the game to start a new game. 
## Choose_game_control
After resetting the game, we allow the players to choose how they want to control the snake: by using the joystick or by tilting the screen. The mode they choose is stored in a global variable <b>game_mode. After that, this function will call the *choose_wall_block_mode()* function.
## Choose_wall_block_mode
The players will choose which wall mode they want to play in this stage. There are two modes: open wall and blocked wall. This mode is stored in a global variable <b> wall_block_mode.
 

