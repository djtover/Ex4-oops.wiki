# **Project 4 - Pacman Game**

This project is a Pacman game. The point of the game is to eat all the fruit before the time runs out! 
## Game Setup:
The main elements in the game are:
1) Player - The Player is the character that you control and can direct it to where you want it to go.
2) Pacman - Are other types of Players but you don't have control on them. They are in the game to assist the Player to eat the Fruit before the time runs out. Each Pacman can be eaten also and has a value of 1.
3) Fruit - This is the element that the Player and Pacman are trying to eat. Each fruit has a value of 1 if it is eaten.
4) Block - These are areas that the Player can't go through. 
5) Ghost - These are elements that are trying to eat the Player. If the Ghost eats the Player then the Player gets -20 points.
7) Time - At the beginning of the game the Timer starts at 100 seconds. Once all the fruit get eaten then the Player's score adds the remaining time to its score.

## Automatic Mode:

In the Automatic Mode the Player gets put in a certain location and after that you run the game and the game will run on its own using a certain algorithm.
How the algorithm works is from the initial location that Player was put on check who is the closest fruit to the Player.
If that fruit doesn't have a clear line of sight from the Player (there is at least one block in between the Player and the Fruit), then build a graph with the starting point being the Player and the destination point being the fruit and take all the corners of the Blocks and build a connected graph. After the connected graph is built,use Dijkstra's Algorithm to figure out how far it is. 

Dijkstra's Algorithm is an algorithm to find the shortest distance between 2 point no matter how many other Nodes it goes through.

If that distance is still the shortest distance then start going in the path to the first Block it needs to go through to get to that fruit.

This algorithm will run until either the 100 seconds Timer is done or all the fruit are eaten.
  

 