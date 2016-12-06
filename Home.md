# BCS: Computer Class
All data for the class as well as class notes will be posted here. See pages listed on right for schedule and more details.
<br>

## Current Assignment (Due: 12/9/16)  
  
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
    # 1. Complete this method!

# Place players symbol on the board
# pSymbol (String) : The players symbol
# location (int) : The index the user want to place their symbol at 
#
# String (players symbol), Int (location of the move) -> None
def playMove(pSymbol, location):
    # 2. Complete this method!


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


# Assignments from last week -- still worth credit if completed
Here are the completion of the list programs we started in class:

### Find the integers (Filter example)
```python
# Only give back the ints(Integers) from the given list
things = [1, 'bread', 4.54, 0, 'caterpillar', 5, '$', 10, ':']

ints = []
for thing in things:
    if type(thing) == int:
        ints.append(thing)

print('The ints in the list are: ', ints)
```  
**Challenge**:  
Get the program to show us all the things that are not Integers in another list:
Example:
> The ints in the list are:  [1, 0, 5, 10]  
> The other things:  ['bread', 4.54, 'caterpillar', '$', ':']  
  
  
  
### Find the duplicates
Remember that we needed to make a running list of the numbers that we had already found in the list. 

```python
# Find the duplicates
numbers = [1, 2, 4, 7, 1, 5, 8, 10, 4]
print('The numbers are: ', numbers)

unique = []
for number in numbers:
        if number in unique:
            print( number, 'is in here more then once')
        else:
            # Did not find in list... then add it!
            unique.append(number)

print('end')
```
**Challenge:**  
Make a program from this one that gives back only unique numbers.
  
  
# Other Challenges
The following are some challenges you can work on over the long break. I will award 10pts extra credit to each one completed. 

### Fibonacci:
Write a program that returns the 1st 10 Fibonacci numbers:
**HINT:**
Fibonnaci numbers are a list where the next element is the sum of the two previous elements.
Example:
1  
1, 1  
1, 1, 2  
1, 1, 2, 3  
1, 1, 2, 3, 5  
...  
1, 1, 2, 3, 5, 8, 13  

**Hint:**
Remember that you can get the number at the end of a list using a negative index (ex: list[-1], list[-2])

**More Bonus:** (+10 more points)   
Do the same thing except ask the user how many numbers they want returned. If user enters 5 only return the 1st 5 Fibonacci numbers. If user enters 15 return the first 15 Fibonacci numbers.
  
### Found in both lists
Write a program that takes two lists and returns the elements that are found in both lists. Here is the start of the program:
```python
# List overlap
listA = [1,1,2,3,5,8,13,21,34,55,89]
listB = [1,2,3,7,9,13,14,55,67,98,101,300]

# CODE GOES HERE

# Example output:
#       [1,2,3,13,55]
```
**Hint:**  
Use:
```python
for i in range(variable)  
    print('i: ', i)
```
As an easy way to make a loop as long as you like.


And... if you have not already....
### Reading:
[Chapter 4 - automatetheboringstuff.com](https://automatetheboringstuff.com/chapter4/)

### Homework:
[Chapter 4 - Practice Questions: 1-10](http://automatetheboringstuff.com/chapter4/#calibre_link-2327) 

