# BCS: Computer Class
All data for the class as well as class notes will be posted here. See pages listed on right for schedule and more details.
<br>

## Have a happy Thanksgiving!
  
## Current Assignment (Due: 12/2/16)
**Note**: All students should have assignments listed below complete by date listed above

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

