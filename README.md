# pythonassignment01
Python Work
# Python Assignment 1 - Variables and Basic Data Types  


## **Q1. Variable**  
**What is a variable in Python?**  
A variable is a named container that stores data in memory. It allows us to label and refer to data values in a program.

**Syntax to create a variable:**  

variable_name = value

**Example:**  

age = 25

## **Q2. Rules of Variable Naming**  
**Three rules for naming variables in Python:**  
1. Must start with a letter (a-z, A-Z) or an underscore (_).  
2. Cannot start with a number.  
3. Can only contain letters, numbers, and underscores (no spaces or special characters).

**Correct example:**  

student_name = "Ali"


**Incorrect example:**  

2 name = "Ali"  # Starts with a number

## **Q3. Integer Data Type**  
**What is an integer data type?**  
An integer is a whole number (positive, negative, or zero) without a decimal point.

**Example:**  

count = 42


## **Q4. Float Data Type**  
**What is a float data type?**  
A float (floating-point number) is a number that has a decimal point or is expressed in scientific notation.

**Example:**  

pi = 3.14159


## **Q5. String Data Type**  
**What is a string data type?**  
A string is a sequence of characters enclosed in quotes. It represents text data.

**Two ways to create a string:**  
1. Using single quotes:  
   
   name = 'Ali'
     
2. 
   greeting = "Hello, World!"


## **Q6. Boolean Data Type**  
**What is a boolean data type?**  
A boolean data type represents one of two possible values: `True` or `False`. It is used for logical operations.

**Possible values:**  
- `True`  
- `False`

**Example:**  

is_passed = True

## **Q7. type() Function**  
**What does the type() function do?**  
The `type()` function returns the data type of a variable or value.

**Example:**  

x = 10
print(type(x))  # Output: <class 'int'>

## **Q8. input() Function**  
**What is the input() function used for?**  
The `input()` function is used to take user input from the keyboard.  
**Default data type:** String (str).

**Example:**  
name = input("Enter your name: ")
## **Q9. Type Casting**  
**What is type casting?**  
Type casting is the process of converting one data type into another.

**Example (string to integer):**  

num_str = "100"
num_int = int(num_str)
print(num_int)  # Output: 100
## **Q10. Program-Based Question**  
**Python program that takes a number from the user and prints its data type:**  

# Taking input from user
user_input = input("Enter a number: ")

# Converting to appropriate numeric type
if '.' in user_input:
    number = float(user_input)
else:
    number = int(user_input)

# Printing the data type
print(f"The data type of {number} is {type(number)}")
