# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program
# 1. Take input from the user and convert it to an integer
num = int(input("Enter a number: "))

# 2. Check the remainder when divided by 2
if num % 2 == 0:
    print(f"{num} is Even")
else:
    print(f"{num} is Odd")

## Output
<img width="337" height="223" alt="Screenshot 2026-12-12 104933" src="https://github.com/user-attachments/assets/2e255fee-4b96-4862-a0d2-e990c30ed431" />

## Result
Successfully wrote a Python program to check whether the given number is even or odd using if...else statements.
