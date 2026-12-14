# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program

s = "google"

rev = s[::-1]

if s == rev:
    print("The string is a palindrome")
else:
    print("The string is not a palindrome")

## Output

<img width="1857" height="57" alt="image" src="https://github.com/user-attachments/assets/2d43f609-1dd1-48a8-9f45-054e8e1cb5d1" />


## Result

he Python program checking whether the string 'google' is a palindrome was executed successfully. The string was reversed with slicing to give 'elgoog', which is not equal to 'google', so the output was that it is not a palindrome."
