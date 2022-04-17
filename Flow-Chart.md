<p align = "center">
<img src = "https://github.com/ptyn7600/snake-game-tilting/blob/main/Images/flow_Chart.png" width="800">
</p>
<p align = "center">
<b>Figure 1 - Flow Chart of the Program
</p>

Figure 1 shows the flow of the program. Let me explain it to you in detail.<br/>

First, we enter *setup* where we set up the output/input pin, an accelerometer, and serial print for debugging purposes. Then we enter *welcome* where we simply just show the name of the game. It then enters the *loop* stage where the game actually starts. We first reset the game and let the users choose the game mode, including how they want to control it and if the wall is open or blocked. We use a while loop with a *flag* variable as an indicator if the game is over or continues. If the game is over, it will go back to the *reset* stage and start another new game. 

If the game continues, it will display the snake. Within the *gameDisplay* stage, it will check if the snake is in any of these scenarios: checks if the snake eats a food, generates new food if the last one is eaten, and checks if the snake eats its own tail. These scenarios will update the <b>flag variable which indicates if the game will continue or stop.

After displaying the snake, based on the game mode chosen earlier by the users, it will read the data from either the joystick or the accelerometer and change the direction of the snake. Then it enters the *moveSnake* stage where it updates new positions of the snake and, then, goes to the *while_loop* stage again. The game keeps going by following this logic. 

 

