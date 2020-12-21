Welcome to the Ex2--Pokemon wiki!
### Welcome to the Pokemon game! , this game includes several levels that you can play simply.

# 'Game Start' window

Open the jar file **"Ex2.jar"**, this file supposed to be in the same folder with your **data folder** and with **pokemon picture**.

![Start window](https://github.com/gabidadashev/Ex2/blob/main/Pictue%20for%20wiki/INRET.JPG?raw=true)

In Start-Menu, you have to fill the next fields:

1. ID - the user should insert 9 numbers between 0-9; for example : 342568123.
2. level - the user should insert a number between [0,23] for example: 8.


**If the ID or the level are empty, the 'play's button' won't open for game start. 
In addition,beside inserting only numbers,a proper range of numbers is obligatory. 

**If you dont write  the paremters correctly the 'play's button' would be blocked! **

# 'Game start' from Console

You can start the game from your cmd! , Download the jar file **"Ex2.jar"** (this jar file need to be in the same folder with your **data folder** and with **pokemon picture**).
After this, run it in the cmd from the folder named "Java -jar Ex2.jar ID Level" and prees enter.

![console example](https://github.com/gabidadashev/Ex2/blob/main/Pictue%20for%20wiki/cmd1.JPG?raw=true)

In the end of the game you will see the results in the console. 

![console 2](https://github.com/gabidadashev/Ex2/blob/main/Pictue%20for%20wiki/cmd2.JPG?raw=true)

# Game Graph Window
During the running of the game you should see the agent's speed , the score of each agent and the time left to end the game. 

![graf](https://github.com/gabidadashev/Ex2/blob/main/Pictue%20for%20wiki/GAME.JPG?raw=true)

# Agents Logic Algortimic

## Add Agent

In the first Second of the game the system calls to "Max value" founction. This founction calculates the values of each node that has pokemon vicinity.
finally it returns Huashmap of <agent,start node for the egent>.
The node we choosed have to be the node with the maximum values of pokimons.


## Find function

The find function calculate the profitability for each agent to relevant pokemon, after that, the function sends each of them to the relevant node(the position of the pokemons). 

the pokemon's profitability= (pokemon's value)/(distance^2)

the diatance was calculated by Dijkstra Algorithm.

the agent go to the pokimon withe the maximum profitability !

## Check Free Pokinon for Agent.

if two agents will walk to the same node. for one of then the pokemon will "locked"

# Gabi and Rinat Score Table

![table](https://github.com/gabidadashev/Ex2/blob/main/Pictue%20for%20wiki/table.JPG?raw=true)

# Enjoy the game!
