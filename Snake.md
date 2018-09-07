
## Content
* [Game Rules](#Snake-Game-Rules)
* [Connecting](#Snake-Connecting)
* [Getting Updates](#Snake-Getting-Updates)
* [Game Board](#Snake-Game-Board)
* [Game Over](#Snake-Game-Over)
* [Making Moves](#Snake-Making-Moves)
* [Getting Possible Moves](#Snake-Getting-Possible-Moves)
* [Simulating Moves](#Snake-Simulating-Moves)
* [Evaluating Boards](#Snake-Evaluating-Boards)
* [Restarting](#Snake-Restarting)
* [PlayGame Function](#Snake-PlayGame-Function)
<br>

## Game Rules <a name="Snake-Game-Rules"> </a>
For information about the game, controlls and its rules see the [official documentation](https://www.albot.online/snake/).
<br>
<br><br>

## Connecting <a name="Snake-Connecting"> </a>
To connect to Albot.Online simply create an instance of the **SnakeGame** class. When doing so you can specify to what port and IP. Usually the standard values of '127.0.0.1' and 4000 is good.
```cs
SnakeGame game = new SnakeGame();
```
<br><br>

## Getting Updates <a name="Snake-Getting-Updates"> </a>
Snake is a form of realtime game, for more information how this is handled by Albot.Online see [Realtime Games](https://www.albot.online/the-basics/).

Whenever you wish to retrieve the latest state of the game you use the **game.WaitForNextGameState()**. This is a blocking call, so it will block your current thread until a new update is available. After this, the current board will be available via the public variable **game.currentBoard**.
```cs
game.WaitForNextGameState();
SnakeBoard board = game.currentBoard;
```
<br><br>

## Game Board <a name="Snake-Game-Board"> </a>
When you use get retrieve a new state using the library, it comes in the form of a **SnakeBoard**. This class has some attributes and functionality that you can make use of.
### Grid
A 10x10 matrix in the form of a 2D array representing the board, where every cell is either blocked or free:

The indexing follows the coordinate system with the origin in the top-left corner:
```cs
board.CellBlocked(x, y);
```
### Players
Both ***player*** and ***enemy*** can be accessed directly, both having the three properties:
_(**'dir'** = currentDirection, **'x'** = X-Position, **'y'** = Y-Position)_
```cs
Placement p = board.player; // Placement is a struct inside the class SnakeStructs
if(! board.CellBlocked(p.x + 1, p.y) && p.dir != 'left') // Go right if the right cell is empty and it's reachable
    game.MakeMove("right");
```
### Blocked list
In addition to the normal grid, you can also get a list containing all the blocked positions. Where every position is stored in the form of a dictionary as such:
```cs
List<Position> blockedList = board.GetBlockedList();
Console.WriteLine(blockedList[3]);
```
Example Output:
```cs
{'x': 2, 'y': 2}
```
### Print Board
Prints a visual representation of the current board to the console. If you wish you can specify a name for the printed board. Every cell is in one of the four states:<br>
_(**'P'** = Player, **'E'** = Enemy, **'X'** = Blocked, **'0'** = Empty)_
```cs
board.PrintBoard("My current board")
```
Example Output: 
```cs
* * * * * *My current board* * * * * *
P 0 0 0 0 0 0 0 0 0
X X 0 0 0 0 0 0 0 0
0 X X 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
0 0 0 0 0 0 X X 0 0
0 0 0 0 E X X 0 0 0
0 0 0 0 0 0 0 0 0 0
* * * * * * * * * * * *
```
<br><br>

## Game Over <a name="Snake-Game-Over"> </a>
The board state is returned when calling **game.WaitForNextGameState()**, this is effective when checking for game over in the game loop! When the game ends, the board state received is going to be "playerWon", "enemyWon" or "draw". Here is a convenient way of getting the new state and checking for game over:
```cs
while(game.WaitForNextGameState() == BoardState.ongoing)
    // PlayGame()
```
You can also get the board state later via the public variable **game.boardState**. 
<br><br>

## Making moves <a name="Snake-Making-Moves"> </a>
When making a move you enter the direction as a string. 
### game.MakeMove(direction)
Takes a string as input (**"left"**, **"right"**, **"up"** or **"down"**) 
```cs
game.MakeMove("left")
```
<br><br>

## Getting Possible Moves <a name="Snake-Getting-Possible-Moves"> </a>
To get the available moves at a specific state you can use the **game.GetPossibleMoves(board)**. You input a **SnakeBoard**, and will get two lists containing the available moves for **player** and **enemy** based on their directions only. (You cannot move to the right if your current direction is left.)
```cs
// Since this gives a struct with both playerMoves and enemyMoves we specify playerMoves. 
List<string> possibleMoves = game.GetPossibleMoves(board).playerMoves;
Console.WriteLine(possibleMoves);
```
Example result:
```cs
['left', 'up', 'right']
```
<br><br>

## Simulating Moves <a name="Snake-Simulating-Moves"> </a>
To simulate a theoretical move you can make use of the **game.SimulateMove(board, playerDir, enemyDir)** that returns a new theoretical board.
```cs
board.PrintBoard("Original board")
SnakeBoard simBoard = game.SimulateMove(board, 'right', 'down')
simBoard.PrintBoard("Simulated board")
```
Example output:
```cs
* * * * *Original board* * * * * *
X X X 0 0 0 0 0 0 0
X 0 X X 0 0 0 0 0 0
X X X X 0 0 0 0 0 0
0 0 X X 0 0 0 0 0 0
E X X X 0 0 0 0 0 0
0 X 0 P 0 0 0 0 0 0
0 X 0 0 0 X X X 0 0
0 X 0 0 X X 0 X 0 0
0 X X X X 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
* * * * * * * * * * *
* * * * *Simulated board* * * * * *
X X X 0 0 0 0 0 0 0
X 0 X X 0 0 0 0 0 0
X X X X 0 0 0 0 0 0
0 0 X X 0 0 0 0 0 0
X X X X 0 0 0 0 0 0
E X 0 X P 0 0 0 0 0
0 X 0 0 0 X X X 0 0
0 X 0 0 X X 0 X 0 0
0 X X X X 0 0 0 0 0
0 0 0 0 0 0 0 0 0 0
* * * * * * * * * * *
```

To simulate a move where only one of the players move. You can make use of the functions **game.SimulatePlayerMove(board, dir)** or **game.SimulateEnemyMove(board, dir)**.
<br><br>

## Evaluating Boards <a name="Snake-Evaluating-Boards"> </a>
To get the current state of a board you can use the function **game.EvaluateBoard(board)**, that returns a string explaining the state of the inputted board: (**'ongoing'**, **'draw'**, **'playerWon'** or **'enemyWon'**)
```cs
Console.WriteLine(game.EvaluateBoard(board))
```
Example output:
```cs
playerWon
```
<br><br>

## Restarting <a name="Snake-Restarting"> </a>
To have your bot automatically restart the game you can make use of the function **game.RestartGame()**

## PlayGame Function <a name="Snake-PlayGame-Function"> </a>
If you do not wish to handle the game loop as well as sending and receiving the state of the game, you should use the PlayGame function. <br>
Create a function, which takes the current board as argument and returns a move to make. Then you pass that function into the PlayGame function. This will put your logic right into a complete game loop!
<br><br>If we have a function which produces a random legal move like so:
```cs
static string RandomMove(SnakeBoard currentBoard) {
    List<string> possibleMoves = game.GetPossibleMoves(currentBoard);

    int randomIndex = rnd.Next(0, possibleMoves.Count);
    return possibleMoves[randomIndex]; // Return the random, but legal move
}
```
Then we can just call PlayGame, passing this function. The function takes a boolean as well. If this is set to true, the game will try to restart automatically after the game has ended. It is required that the opponent does so as well for the game to restart (client bots always want to play more). If it is set to false, the game loop will terminate after the game has ended. <br><br>
So to play an entire game:
```cs
game.PlayGame(RandomMove, false);
```