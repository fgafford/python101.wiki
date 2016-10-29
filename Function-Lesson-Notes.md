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


The call for milliseconds was like this:  
milisOld() -> secondsOld() -> minutesOld() -> hoursOld() -> daysOld()


## Using functions in the quessing game
Here is how we improved the guessing game with a function. REMEMBER see the comment at the top of the function. It tells us how the function works and what it will give us back.

