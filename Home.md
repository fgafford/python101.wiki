# BCS: Computer Class
All data for the class as well as class notes will be posted here. See pages listed on right for schedule and more details.
<br>

## Assignment (Due: 1/13/17)  
  
**Note**: All students should have assignments listed below complete by date listed above

You are responsible for helping create an adventure quest game. You have been tasked with building the program that manages the users inventory. You need to go ahead and complete the following functions to help complete the game.   
  
You can download the source [HERE](https://raw.githubusercontent.com/fgafford/python101/master/dictonaries/inventory.py)

```python
inventory = {
    'gold' : 500,
    'pouch' : ['flint', 'twine', 'gemstone'],
    'backpack' : ['xylophone','dagger', 'bedroll','bread loaf']
}


'''
# 1. Print out all the things the user has
Example:
gold: 500
pouch: ['xylophone', 'dagger', 'bedroll', 'bread loaf']
backpack: ['xylophone', 'dagger', 'bedroll', 'bread loaf']
'''
print('# 1')
def printInventory():
	# ... your code here ...

printInventory()


'''
# 2. Make an addGold fuction and increase the players gold by 250 and then print out the new inventory
Example output:
gold: 750
pouch: ['flint', 'twine', 'gemstone']
backpack: ['xylophone', 'dagger', 'bedroll', 'bread loaf']
'''
print('# 2')
def addGold(amount):
	# ... your code here ...

addGold(250)
printInventory()


'''
# 3. Make an addToBackpack fuction and add a flute before printing out the new inventory.
Example output:
gold: 750
pouch: ['flint', 'twine', 'gemstone']
backpack: ['xylophone', 'dagger', 'bedroll', 'bread loaf','flute']
'''
print('# 3')
def addToBackpack(item):
	# ... your code here ...

addToBackpack('flute')
printInventory()


'''
# 4. Make a removeFromBackpack function and remove the bread load from the players pack and print the new inventory
Example output:
gold: 750
pouch: ['flint', 'twine', 'gemstone']
backpack: ['xylophone', 'dagger', 'bedroll', 'flute']
'''
print('# 4')
def removeFromBackpack(item):
	# ... your code here ...

removeFromBackpack('bread loaf')
printInventory()

'''
Bonus:
Make a moveToBackpack function that takes an item from the pouch and moves it to the backpack.
Move the flint to the backpack and print out the inventory.
Example output:
gold: 750
pouch: ['twine', 'gemstone']
backpack: ['xylophone', 'dagger', 'bedroll', 'flute', 'flint']
'''
print('# Bonus:')
def moveToBackpack(item):
	# ... your code here ...

moveToBackpack('flint')
printInventory()

```

## If you are really feeling up to it. Go ahead and do the practice projects (#1 & #2) [HERE](https://automatetheboringstuff.com/chapter5/#calibre_link-2438) (they are along the same lines as what is above). 


### Reading:
[Chapter 5 - automatetheboringstuff.com](https://automatetheboringstuff.com/chapter5/)

### Homework:
[Chapter 5 - Practice Questions: 1-8](https://automatetheboringstuff.com/chapter5/#calibre_link-2419)  


<!-- 
Good Practice:
http://www.practicepython.org/ 
-->