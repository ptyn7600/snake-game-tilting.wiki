
Now, you finally be able to build your own game. In this section, I will talk about how we can test our program and discuss defensive code.

## Testing

In the video I showed in [Video Demonstration](https://github.com/ptyn7600/snake-game-tilting/wiki/Video-Demonstration) page, I have tested all the 4 possible cases of the game:
* Case 1: Joystick + Open Wall
* Case 2: Joystick + Block Wall
* Case 3: Tilting + Open Wall
* Case 4: Tilting + Block Wall

For each case, I have tested all possible situations below:
* The snake turns RIGHT, LEFT, UP, and DOWN
* In open wall mode, the snake is able to go through all four walls
* In the block wall mode, the game is over when the snake hits any one of the four walls
* The snake grows when it eats food
* New food is generated when the snake eats the food
* The game is over when the snake eats itself

The current program works perfectly fine under all test cases mention above. Also, the game can start over after another without any problem. Also, there are some printing lines to the Serial Monitor for debugging purpose. Feel free to add more printing line in the code where you suspect

## Defensive Code

There are two inputs into our program: input from the joystick and input from the MPU6050. To read and interpret data from the joystick and the MPU6050, I use read_key() for the joystick and read_accelerometer() for the MPU6050. Those two functions are ensured to give any numbers from this set number {-1 (null), 0 (RIGHT), 1 (LEFT), 2 (UP), 3 (DOWN), 4 (PRESSDOWN)}. Therefore, the game won't fail if it can interpret the inputs by any chance. 

This program uses several global variables to store different states of the snake, such as the current direction of the snake, and different modes of the game, such as an indicator of game over. All of these variables are initialized to default numbers to make sure that there are no odd random numbers assigned to the variables. 

Also, I used to have unexpected behavior when the new game starts. That happens due to the fact that not all global variables are reset to default, and at that time I don't give them default values for all of the global variables. Therefore, the problem was fix by having a function just to reset all the global variables and assigned them default values as well. 
