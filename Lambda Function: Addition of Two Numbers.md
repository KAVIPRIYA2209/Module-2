# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program
num1 = int(input("Enter first integer: "))
num2 = int(input("Enter second integer: "))

f = lambda a, b: a + b

print(f(num1, num2))

## Output
Enter first integer: 8
Enter second integer: 12
20
## Result
A Python lambda function f was successfully defined to take two arguments a and b and return their sum a + b (for example, 8 and 12 produce 20).
