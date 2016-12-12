# BCS: Computer Class
All data for the class as well as class notes will be posted here. See pages listed on right for schedule and more details.
<br>

## Assignment (Due: 12/9/16)  
  
## Tic-Tac-Toe Game
We started working on a Tic-Tac-Toe game in class. I need you all go go ahead and fill in some of the parts to get us a little further along:

```python
# A Game of Tic-Tac-Toe for 2 players....

# Variables we need to play the Game
# player 1
p1Name = 'player1'
p1Symbol = 'X'
# player 2
p2Name = 'player2'
p2Symbol = 'O'
# the board -- list of Strings
board = [' ',' ',' ',' ',' ',' ',' ',' ',' ',' ']

# print the board to the console (screen)
# board -> None
def printBoard(board):
    print() # empty line
    print(board[0],'|',board[1],'|',board[2])
    print('----------')
    print(board[3],'|',board[4],'|',board[5])
    print('----------')
    print(board[6],'|',board[7],'|',board[8])
    print() # empty line

# Gets input from player about what move then want to do
# pName (String) : Player's Name
#
# Sting (pName)-> Int (Players move 0-8)
def getPlayerMove(pName):
	print(pName,'Make a move (Choose a number beteen 0-8):')
	# make sure to parse into an int
	return int(input())

# Place players symbol on the board
# pSymbol (String) : The players symbol
# location (int) : The index the user want to place their symbol at 
#
# String (players symbol), Int (location of the move) -> None
def playMove(symbol, location):
    board[location] = symbol


# The actual game loop!
for c in range(9):
    # 3. Tell me what the next line does.
    if c%2 == 0:
        currentPName = p1Name
        currentPSymbol = p1Symbol
    else:
        currentPName = p2Name
        currentPSymbol = p2Symbol

    move = getPlayerMove(currentPName)
    playMove(currentPSymbol, move)
    printBoard(board)
```
Complete numbers 1-3 in the program above and we will present in class on Friday.

### Hints:  
for #1: We are asking the user what move the want. Remember that input() always returns a String  
for #2: Think back to list indexes  
for #3: What are we trying to do with this conditional statement? What does '%' do?  
  
  

  
## Last weeks assignment
**Note**: All students should have assignments listed below complete by date listed above

### Reading:
[Chapter 4 - automatetheboringstuff.com](https://automatetheboringstuff.com/chapter4/)

### Homework:
[Chapter 4 - Practice Questions: 1-10](http://automatetheboringstuff.com/chapter4/#calibre_link-2327) 

