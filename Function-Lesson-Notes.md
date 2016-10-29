# Functions
We learned about functions. Here is the text of the howOldAmI.py program we made in class:

```python
# How old am I
print("How old are you (in years)")
years = int(input())

def monthsOld(years):
    return years * 12

def weeksOld(years):
    return years * 52

def daysOld(years):
    return years * 365

def hoursOld(years):
    return daysOld(years) * 24

def minutesOld(years):
    return hoursOld(years) * 60

def secondsOld(years):
    return minutesOld(years) * 60

def milisOld(years):
    return secondsOld(years) * 1000

print("Months old:", monthsOld(years))
print("Weeks old: ", weeksOld(years))
print("Days old: ", daysOld(years))
print("Hours old: ", hoursOld(years))
print("Minutes old: ", minutesOld(years))
print("Seconds old: ", secondsOld(years))
print("Miliseconds old: ", milisOld(years))
```

Functions allow us to call to them to get their value.

## Chaining Function Calls
We also showed that you are able to call functions from other functions that allow you to chain them together. Here was out first example:
![](https://raw.githubusercontent.com/fgafford/python101/master/images/chainFunc.png)

The call for milliseconds was like this:  
milisOld() -> secondsOld() -> minutesOld() -> hoursOld() -> daysOld()


## Using functions in the quessing game
Here is how we improved the guessing game with a function. REMEMBER see the comment at the top of the function. It tells us how the function works and what it will give us back.

```python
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
    print('take a guess between (1-20): [left: ' + str(guesses) + ']')
    theGuess = int(input())

    if theGuess == theNumber:
        print('You Win!')
    elif isInRange(theGuess, hot):
        print('Hot')
    elif isInRange(theGuess, warm):
        print('warm')
    elif isInRange(theGuess, cold):
        print('cold')
    else:
        print('frozen')

    guesses = guesses - 1
        


print('end')
```