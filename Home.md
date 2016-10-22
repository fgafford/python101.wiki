# BCS: Computer Class
All data for the class as well as class notes will be posted here. See pages listed on right for schedule and more details.
<br>
 
## Current Assignment (Due: 10/28/16)
**Note**: All students should have assignments listed below complete by this coming Friday

### Reading:
[Chapter 3 - automatetheboringstuff.com](https://automatetheboringstuff.com/chapter3/)

### Homework:
<!--   
[Chapter 2 - Practice Questions: 1-10](https://automatetheboringstuff.com/chapter2/#calibre_link-2110)  
[Chapter 3 - Practice Questions: 1-10](https://automatetheboringstuff.com/chapter3/#calibre_link-2198)
-->
Go ahead and do some more work on the guessing game that we started in class. I will put in some more on it soon. This is what we have so far:
```python
import random;
theNumber = random.randint(0,20)
#print('the number: ', theNumber)


theGuess = -1000 # they have to be wrong the first guess to start the loop
guesses = 5


while theGuess != theNumber:
    print('take a guess between (1-20): [left: ' + str(guesses) + ']')
    theGuess = int(input())

    if theGuess == theNumber:
        print('You Win!')
    # Here is the hot check see if you can make the warm and the cold check
    elif theGuess <= theNumber+2 and theGuess >= theNumber-2:
        print('Hot')

    
#    if theGuess == theNumber:
#        print('You Win!')
#    elif theGuess < theNumber:
#        print('too low')
#    elif theGuess > theNumber:
#        print('Way too high person')
#    else:
#        print('You lose')
#        print('try again')

    guesses = guesses - 1
        


print('end')
```

