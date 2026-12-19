# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program

def result(a, b):
    print(a % b)

num1 = int(input("Enter first integer: "))
num2 = int(input("Enter second integer: "))

result(num1, num2)

## Output
Enter first integer: 17
Enter second integer: 5
2
## Result
A Python function named result was successfully defined to calculate and display the remainder (modulo) of a % b for two user-supplied integers (for example, 17 % 5 gives 2).
