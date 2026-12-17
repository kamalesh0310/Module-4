## Classes and Objects in Python: Calculate the Area of a Circle
## 🎯 Aim
To write a Python program that calculates the area of a circle based on the radius provided by the user. This program uses a class named cse and a method mech to perform the calculation.

## 🧠 Algorithm
Get user input: Take the radius of the circle as input from the user.
Define the class: Create a class named cse.
Define the method: Inside the class, define the method mech to calculate the area of the circle using the formula:
Area = pi *r^2
Execute the program: Create an object of the class and call the method with the radius value.
## 🧾 Program
~~~
class cse:
    def mech(self, radius):
        pi = 3.14159
        area = pi * radius ** 2
        return area

radius = int(input("Enter the radius of the circle: "))
circle = cse()
area = circle.mech(radius)
print("Area of the circle:", area)
~~~
## Output
<img width="1597" height="760" alt="image" src="https://github.com/user-attachments/assets/b61cc906-8c69-49b9-a4a0-c38946ef1926" />

## Result
Thus To write a Python program that calculates the area of a circle based on the radius provided by the user. This program uses a class named cse and a method mech to perform the calculation has been executed sucessfully.

## Dictionary Operations in Python: Merging Two Dictionaries
## 🎯 Aim
To write a Python program that merges two dictionaries and combines their key-value pairs.

## 🧠 Algorithm
Define two dictionaries dict1 and dict2 with some key-value pairs.
Define a function merge() that merges the two dictionaries using the ** unpacking operator.
The merged result will combine keys from both dictionaries. If a key exists in both, the value from dict2 will overwrite that from dict1.
Call the merge() function and print the merged dictionary.
## 🧾 Program
~~~
def merge(dict1, dict2):
    return {**dict1, **dict2}

dict1 = {'a': 1, 'b': 2, 'c': 3}
dict2 = {'b': 4, 'd': 5}

merged_dict = merge(dict1, dict2)
print("Merged dictionary:", merged_dict)
~~~
## Output
<img width="1602" height="762" alt="image" src="https://github.com/user-attachments/assets/56cd93da-75b9-4a3e-ad32-cf9f8839cb93" />

## Result
Thus To write a Python program that merges two dictionaries and combines their key-value pairs has been executed sucessfully.

## 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values
This Python program demonstrates how to sort a dictionary:

Alphabetically by keys
Alphabetically by values
## 🎯 Aim
To write a Python program that sorts a dictionary's:

Keys in alphabetical order
Values in alphabetical order
## 🧠 Algorithm
Start the program.
Define a dictionary with key-value pairs.
Sort by Keys:
Use sorted(dictionary.items())
Convert the result to a dictionary using dict()
Sort by Values:
Use sorted(dictionary.items(), key=lambda item: item[1])
Convert the result to a dictionary using dict()
Display the original and sorted dictionaries.
End the program.
## 🧪Program
~~~
original_dict = {'apple': 'fruit', 'carrot': 'vegetable', 'banana': 'fruit', 'date': 'dry fruit'}

# Sort dictionary by keys
sorted_by_keys = dict(sorted(original_dict.items()))

# Sort dictionary by values
sorted_by_values = dict(sorted(original_dict.items(), key=lambda item: item[1]))

print("Original dictionary:", original_dict)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
~~~
## Sample Output
<img width="1607" height="757" alt="image" src="https://github.com/user-attachments/assets/d1cae233-8345-4a6a-899b-1dac60df0078" />

## Result
Thus To write a Python program that sorts a dictionary's:

Keys in alphabetical order
Values in alphabetical order has been executed sucessfully
Exception Handling in Python: Avoiding Index Errors
## 🎯 Aim
To write a Python program that handles an IndexError when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
Define a list list1 with some integer elements.
Use a try-except block:
In the try block, attempt to access an index that is out of range (e.g., list1[5]).
In the except block, catch the error and print a custom message "You're out of list range".
Print the result based on whether the index access succeeds or fails.
## 🧾 Program
~~~
list1 = [10, 20, 30, 40]

try:
    # Attempt to access an out-of-range index
    value = list1[5]
    print("Accessed value:", value)
except IndexError:
    print("You're out of list range")
~~~
## Output
<img width="1602" height="762" alt="image" src="https://github.com/user-attachments/assets/dd674005-16d2-4dd3-9315-1ee53d3afb90" />

## Result
Thus To write a Python program that handles an IndexError when trying to access an element beyond the available range of a list hass been executed sucessfully.

## File Handling in Python: Count Lines Not Starting with 'T'
## 🎯 Aim
To write a Python program that counts the number of lines in a text file story.txt that do not start with the alphabet 'T'.

## 🧠 Algorithm
Open the file story.txt in read mode.
Initialize a counter count to zero.
Iterate through each line of the file:
Check if the first character of the line is not 'T'.
If the line does not start with 'T', increment the count by 1.
After processing all lines, print the count value, which represents the number of lines that do not start with 'T'.
## 🧾 Program
~~~
count = 0

with open('story.txt', 'r') as file:
    for line in file:
        if not line.startswith('T'):
            count += 1

print("Number of lines not starting with 'T':", count)
~~~
## Output
~~~
Number of lines not starting with "T": 3
~~~
## Result
Thus To write a Python program that counts the number of lines in a text file story.txt that do not start with the alphabet 'T' has been exeuted succesfully
