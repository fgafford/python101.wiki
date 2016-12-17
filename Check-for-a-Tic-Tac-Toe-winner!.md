# Homework

Last week we started writing a method (function) that will tell us if someone has won the game or not. The homework this week is to complete the function. 

Lets review some of the things that we figured out!
There are a total of 8 ways to win at Tic-Tac-Toe
3 Horizontal lines
3 Vertical lines
2 Diagonal lines

Our board looks like this (locations in the list)  

| 0 | 1 | 2 |
|---|---|---|
| 3 | 4 | 5 |
| 6 | 7 | 8 |

So... some example are:  
Horizontal line: 0,1,2 -> board[0],board[1],board[2]  
Vertical line: 0,3,6 -> board[0],board[3],board[6]  
Diagonal line: 0,4,8 -> board[0],board[4],board[8]  

## Your mission:
Go ahead and write the checkForWin function that takes a board and returns True if there is a winning set of moves on it and False if there are not a winning set of moves on it:
```python
# checkForWin
#
# Checks to see if a board has a winning combination
# of moves. It will return True when there is a winning
# combination present on the board.
#
# Board -> Boolean
def checkForWin(b):
    # Code goes here

```


## Test your function!
One thing that is super important to do is to test our code to see if it works the way that it should. One way to do this is to play a whole lot of Tic-Tac-Toe with it every time we make any change. That is hard and boring. A better way is to write code that tests it for us!   
  
Copy this file. Copy and paste in your checkForWhen function and run in on the command line. It will run a number of test to see if your function works and gives the right answer.   
**[checkForWin Test Program](https://raw.githubusercontent.com/fgafford/python101/master/Tic-Tac-Toe/checkForWinTest.py)**

Go ahead and look over the test program and see how it was written. See how we use a number of dummy boards to see if the function does what it should with them.

## As far as we got in class together
Feel free to play around with the entire program as we had it at the end of class last time. 
**[Tic-Tac-Toe in class work](https://raw.githubusercontent.com/fgafford/python101/fc506b675d55ee4f3743a4100614a78935031c18/Tic-Tac-Toe/TTTGameMultiPlayer-2.1-class.py)**  
  
---
  
  
# Answers:  
   
[HERE](https://raw.githubusercontent.com/fgafford/python101/master/Tic-Tac-Toe/checkForWinTest.py) is the test code with the function that we wrote.   
  
[HERE](https://raw.githubusercontent.com/fgafford/python101/master/Tic-Tac-Toe/TTTComplete.py) is the complete Tic-Tac-Toe game with colors and everything that we looked at in class


