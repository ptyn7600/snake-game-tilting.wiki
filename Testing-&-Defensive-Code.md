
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

The current program works perfectly fine under all test cases mentioned above. Also, the game can start over after another without any problem. Also, there are some printing lines to the Serial Monitor for debugging purposes. Feel free to add more printing lines in the code where you suspect

## Defensive Code

There are two inputs into our program: input from the joystick and input from the MPU6050. To read and interpret data from the joystick and the MPU6050, I use read_key() for the joystick and read_accelerometer() for the MPU6050. Those two functions are ensured to give any numbers from this set number {-1 (null), 0 (RIGHT), 1 (LEFT), 2 (UP), 3 (DOWN), 4 (PRESSDOWN)}. Therefore, the game won't fail if it can interpret the inputs by any chance. 

This program uses several global variables to store different states of the snake, such as the current direction of the snake, and different modes of the game, such as an indicator of the game over. All of these variables are initialized to default numbers to make sure that there are no odd random numbers assigned to the variables. 

Also, I used to have unexpected behavior when the new game starts. That happens due to the fact that not all global variables are reset to default, and at that time I don't give them default values for all of the global variables. Therefore, the problem was fixed by having a function just to reset all the global variables and assigned them default values as well. 

## Some Issues I encountered

This project takes the KuongShun code as a base. However, I cannot just run it, and I have had some problems to solve. In this section, I will discuss some issues I have had while designing this snake game. I hope this section will give you some ideas when you have any difficulties running this project.
* Joystick problem: My snake cannot properly change the direction when I play with the joystick. Therefore, I test the joystick separately and have my own threshold for all directions. Therefore, no matter if you are using the same part I used in this project, it's still worth testing the joystick work first before using it in the project.
* Starting new game Issue: When a new game starts over, the food is not properly generated. The reason is all parameters are not correctly being reset. Therefore, I have added an additional reset function just to make sure all the parameters are reset to default values. 