
## Content
* [Game Rules](#Conn4-Game-Rules)
* [Connecting](#Conn4-Connecting)
* [Getting Updates](#Conn4-Getting-Updates)
* [Game Board](#Conn4-Game-Board)
* [Game Over](#Conn4-Game-Over)
* [Making Moves](#Conn4-Making-Moves)
* [Getting Possible Moves](#Conn4-Getting-Possible-Moves)
* [Simulating Moves](#Conn4-Simulating-Moves)
* [Evaluating Boards](#Conn4-Evaluating-Boards)
* [Restarting](#Conn4-Restarting)
* [PlayGame Function](#Conn4-PlayGame-Function)
<br>

## Game Rules <a name="Conn4-Game-Rules"> </a>
For information about the game, controls and its rules see the [official documentation](https://www.albot.online/connect4/).
<br>
<br><br>

## Connecting <a name="Conn4-Connecting"> </a>
To connect to Albot.Online simply create an instance of the **Connect4Game** class. When doing so you can specify to what port and IP. Usually the standard values of '127.0.0.1' and 4000 is good.
```cs
Connect4Game game = new Connect4Game();
```
<br><br>

## Getting Updates <a name="Conn4-Getting-Updates"> </a>
Connect4 is a turn based game, for more information how this is handled by Albot.Online see [Turn Based Games](https://www.albot.online/the-basics/).

Whenever you wish to retrieve the latest state of the game you use the **game.WaitForNextGameState()**. This is a blocking call, so it will block your current thread until a new update is available. After this, the current board will be available via the public variable **game.currentBoard**.
```cs
game.WaitForNextGameState();
Connect4Board board = game.currentBoard;
```
<br><br>

## Game Board <a name="Conn4-Game-Board"> </a>
When you use get retrieve a new state using the library, it comes in the form of a **Connect4Board**. This class has some attributes and functionality that you can make use of.
### Grid
A 7x6 matrix in the form of a 2D array representing the board, where every cell is in one of the three states:<br> _(**'1'** = Player, **'-1'** = Opponent or **'0'** = Empty)_
The indexing follows coordinate system with the origin in the top-left corner:
```cs
GetCell(x, y);
```
### Print Board
Prints a visual representation of the current board to the console. If you wish you can specify a name for the printed board.
```cs
board.PrintBoard("My current board");
```
Example Output: 
```cs
* * * * * * My current board* * * * * *
0	0	0	0	0	0	0	
0	0	0	0	0	0	0	
0	0	0	0	0	0	0	
0	0	0	0	0	0	0	
-1	0	0	0	0	0	0	
1	-1	0	0	1	0	0	
* * * * * * * * * * * *
```
<br><br>

## Game Over <a name="Conn4-Game-Over"> </a>
The board state is returned when calling **game.WaitForNextGameState()**, this is effective when checking for game over in the game loop!
When the game ends, the board state received is going to be "playerWon", "enemyWon" or "draw". Here is a convenient way of getting the new state and checking for game over:
```cs
while(game.WaitForNextGameState() == BoardState.ongoing)
    // PlayGame()
```
You can also get the board state later via the public variable **game.boardState**.
<br><br>

## Making moves <a name="Conn4-Making-Moves"> </a>
When sending your moves to the client you call the function **game.MakeMove(int)** that takes an int 0-6, representing in what column you wish to drop.
```cs
game.MakeMove(3); // Drops the piece in the middle column 
```
<br><br>

## Getting Possible Moves <a name="Conn4-Getting-Possible-Moves"> </a>
To get the available moves at a specific state you can use the **game.GetPossibleMoves(board)**. You input a **Connect4Board**, and will get back a lists containing the available moves.
```cs
List<Integer> possibleMoves = connect4.GetPossibleMoves(board);
```
Example result:
```cs
[0, 1, 4, 6]
```
<br><br>

## Simulating Moves <a name="Conn4-Simulating-Moves"> </a>
To simulate a theoretical move you can make use of the **Connect4.SimulateMove(board, player, move)** that returns a new theoretical board. 
board = **Connect4Board** <br>
player = either **'1'** or **'-1'**<br>
move = _(**0-6**)_ 
```cs
board.PrintBoard("Original board");
Connect4Board simBoard = game.SimulateMove(board, '1', 3);
simBoard.PrintBoard("Simulated board");
```
Example output:
```cs
* * * * * *Original board* * * * * *
0	0	0	0	0	0	0	
0	0	0	0	0	0	0	
0	0	0	0	0	0	0	
0	0	0	0	0	0	0	
0	0	0	0	0	0	0	
0	0	0	0	0	0	0	
* * * * * * * * * * * *
* * * * * *Simulated board* * * * * *
0	0	0	0	0	0	0	
0	0	0	0	0	0	0	
0	0	0	0	0	0	0	
0	0	0	0	0	0	0	
0	0	0	0	0	0	0	
0	0	0	1	0	0	0	
* * * * * * * * * * * *
```
<br><br>

## Evaluating Boards <a name="Conn4-Evaluating-Boards"> </a>
To get the current state of a board you can use the function **game.EvaluateBoard(board)**, that returns a string explaining state of the inputted board: (**'ongoing'**, **'draw'**, **'playerWon'** or **'enemyWon'**)
```cs
Console.WriteLine(game.EvaluateBoard(board));
```
Example output:
```cs
playerWon
```
<br><br>

## Restarting <a name="Conn4-Restarting"> </a>
To have your bot automatically restart the game you can make use of the function **game.RestartGame()**
<br><br>

## PlayGame Function <a name="Conn4-PlayGame-Function"> </a>
If you do not wish to handle the game loop as well as sending and receiving the state of the game, you should use the PlayGame function. <br>
Create a function, which takes the current board as argument and returns a move to make. Then you pass that function into the PlayGame function. This will put your logic right into a complete game loop!
<br><br>If we have a function which produces a random legal move like so:
```cs
static int RandomMove(Connect4Board currentBoard) {
    List<int> possibleMoves = game.GetPossibleMoves(currentBoard);

    int randomIndex = rnd.Next(0, possibleMoves.Count);
    return possibleMoves[randomIndex]; // Return the random, but legal move
}
```
Then we can just call PlayGame, passing this function. The function takes a boolean as well. If this is set to true, the game will try to restart automatically after the game has ended. It is required that the opponent does so as well for the game to restart (client bots always want to play more). If it is set to false, the game loop will terminate after the game has ended. <br><br>
So to play an entire game:
```cs
game.PlayGame(RandomMove, false);
```