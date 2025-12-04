

Overview

This project is a C program that checks how strong a password is based on different conditions.
It analyzes the password and tells whether it is Weak, Medium, or Very Strong.

The program also gives suggestions to help the user create a stronger password.
It allows the user to check multiple passwords in a single run.

⸻

Features
	•	Checks password length
	•	Detects uppercase letters
	•	Detects lowercase letters
	•	Detects digits (0–9)
	•	Detects special characters
	•	Gives a score out of 5
	•	Displays the password’s strength level
	•	Provides tips to improve weak passwords
	•	Allows the user to try again with a new password

⸻

How It Works
	1.	The program asks the user to enter a password.
	2.	It checks the password using the following conditions:
	•	Length ≥ 8
	•	Contains uppercase letters
	•	Contains lowercase letters
	•	Contains digits
	•	Contains special characters
	3.	Based on these checks, it calculates the final score.
	4.	The program shows:
	•	Detailed analysis
	•	Total score
	•	Password strength (Weak / Medium / Very Strong)
	5.	The user can choose to:
	•	Improve the password
	•	Enter another password
	•	Exit the program

⸻

File Structure
	•	main() – handles user input and looping
	•	checkPasswordStrength() – analyzes the password and prints the score
	•	suggestImprovements() – displays tips for creating a strong password

⸻

Requirements
	•	C compiler (GCC recommended)
	•	Works on Linux, Windows, and macOS

Compile using:

gcc password_checker.c -o password_checker

Run using:

./password_checker


⸻

Example Output

--- Password Analysis ---
Length (>=8): Yes (Length = 10)
Has Uppercase: Yes
Has Lowercase: Yes
Has Digit: Yes
Has Special Char: No

Total Score: 4 / 5
Overall Strength: Medium


⸻

Conclusion

This project is useful for learning:
	•	Input handling
	•	String functions
	•	Character classification (ctype.h)
	•	Loops and conditions
	•	Modular programming in C

It can be expanded further by adding features like:
	•	Password encryption
	•	Saving password history
	•	Graphical interface

⸻

Logic chart 

START

⬇️
1. Display message: “Enter a password to check its strength”
⬇️
2. User enters password
⬇️
3. Remove newline character from input (if present)
⬇️
4. Initialize variables:
	•	length
	•	hasUpper
	•	hasLower
	•	hasDigit
	•	hasSpecial
	•	score

⬇️
5. Calculate password length
⬇️
6. Check for each character:
	•	If uppercase → set hasUpper = 1
	•	If lowercase → set hasLower = 1
	•	If digit → set hasDigit = 1
	•	If special char → set hasSpecial = 1

⬇️
7. Add points to score:
	•	+1 if length ≥ 8
	•	+1 if hasUpper = 1
	•	+1 if hasLower = 1
	•	+1 if hasDigit = 1
	•	+1 if hasSpecial = 1

⬇️
8. Display password analysis
⬇️
9. Decide strength:
	•	If score = 5 → Very Strong
	•	If score ≥ 3 → Medium
	•	Else → Weak

⬇️
10. Ask user: “Do you want to make it strong? (y/n)”
⬇️
IF YES:
➡ Show improvement tips
➡ Ask user for stronger password
➡ Re-check strength

⬇️
11. Ask: “Do you want to try another password? (y/n)”
⬇️
IF YES → Repeat from step 1
⬇️
IF NO → Display: “Thank you for using Password Strength Checker!”

⬇️

END

