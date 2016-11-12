# BCS: Computer Class
All data for the class as well as class notes will be posted here. See pages listed on right for schedule and more details.
<br>

  
  
## Current Assignment (Due: 11/18/16)
**Note**: All students should have assignments listed below complete by this coming Friday

## Fix our bugs!
So... the infinite loop was a really involved issue and I have fixed that. Remind me and I will tell you about it. 
There is still a bug we need to fix: 
- The game will not end if the user runs out of guesses....   
- There is some extra printing of text that we shuold not see after the user chooses y or n to play again.
- We don't ask the user if they want to play again if they lose 
  
### Fix the problem before next class period and see if we can get our game running smoothly again!

#### SUPER Bonus!:
We have to ask the user if they want to play again 2 different places (after they win and after they lose).
We should not repeat ourselves in our code (keep the code DRY -- Don't Repeat Yourself). Use a function to ask 
the user if they want to play again.   
**Hint:**  
You should write the function so that is returns True or False for the user wanting to play again. Use the return value
to determine if the game should loop again.
  
  
  

#### The current code:
```python
# The user wants to play when the program starts.... (duh!)
play = True

# Loop as long as the player wants to play
while play:

    import random;
    theNumber = random.randint(0,20)
    #print('the number: ', theNumber)


    theGuess = -10000 # they have to be wrong the first guess to start the loop
    guesses = 5

    # Set temp ranges
    hot = 2
    warm = 5
    cold = 7

    # isInRange
    #
    # Tells you if the 'guess' is within the 'temp' range
    #
    # isInRange(int, int) -> Boolean
    def isInRange(guess, temp):
        return guess <= theNumber+temp and guess >= theNumber-temp


    while theGuess != theNumber:
        try:
            print('take a guess between (1-20): [left: ' + str(guesses) + ']')
            theGuess = int(input())
        except:
           print('I need a REAL number, YO!')
           continue


        if theGuess == theNumber:
            print('You Win!')
            print('Do you want to play again?(y/n)')
            again = input()
            if again == 'y':
                play = True
            else:
                play = False

        elif isInRange(theGuess, hot):
            print('Hot')
        elif isInRange(theGuess, warm):
            print('warm')
        elif isInRange(theGuess, cold):
            print('cold')
        else:
            print('frozen')

        print('try again')
        guesses = guesses - 1

    print('end')
```

### Reading:
[Chapter 4 - automatetheboringstuff.com](https://automatetheboringstuff.com/chapter4/)

### Homework:
[Chapter 4 - Practice Questions: 1-10](http://automatetheboringstuff.com/chapter4/#calibre_link-2327) 

