# Personal Data Collector

## Overview
Personal Data Collector is a simple Python program that collects basic personal information from the user and displays it along with the data type and memory address of each variable.

The program demonstrates:
- User input handling
- Data type conversion
- Variable inspection using `type()`
- Memory address retrieval using `id()`
- Basic arithmetic operations
- Formatted output

---

## Features

- Collects the user's:
  - Name
  - Age
  - Height
  - Favorite Number
- Displays:
  - Entered values
  - Data types of variables
  - Memory addresses of variables
- Calculates approximate birth year.
- Provides a user-friendly output message.

---

## Requirements

- Python 3.x

No external libraries are required.

---

## How to Run

1. Save the program as `personal_data_collector.py`
2. Open a terminal or command prompt.
3. Navigate to the project folder.
4. Run the program:

```bash
python personal_data_collector.py
Enter Your Name: Niral
Enter Your Age: 19
Enter Your Height: 6.78
Enter Your Fevorite Number: 15
welcome to the intractive personal data collactor!

thank you! Here information we collected

Name: Niral
Type: <class 'str'>
Memory Address: 2846644205872

Age: 19
Type: <class 'int'>
Memory Address: 140729407088104

Height: 6.78
Type: <class 'float'>
Memory Address: 2846640860944

Favorite Number: 15
Type: <class 'int'>
Memory Address: 140729407087976

your birth is approximately year in 2007

Thank you for using the Personal Data Collector. Goodbye...!
Program Logic
Display a welcome message.
Take user inputs:
Name (String)
Age (Integer)
Height (Float)
Favorite Number (Integer)
Store the values in variables.
Display:
Value
Data Type
Memory Address
Calculate birth year:
birth_year = 2026 - age
Print the estimated birth year.
Display a goodbye message.
Concepts Used
input()
int()
float()
Variables
Strings
Data Types
type()
id()
Arithmetic Operations
Formatted Printing
Author

Niral Dalsaniya

Version

1.0


You can save this content in a file named **README.md** and upload it along with your Python project.
without code but output is present

Personal Data Collector
Overview

Personal Data Collector is a simple Python application that collects basic personal information from a user and displays the entered details. The program also shows the data type and memory address of each stored value and calculates the user's approximate birth year based on the entered age.

Features
Collects user information:
Name
Age
Height
Favorite Number
Displays the entered information.
Shows the data type of each input.
Shows the memory address of each variable.
Calculates the approximate birth year.
Provides a user-friendly interaction experience.
Requirements
Python 3.x

No additional libraries are required.

How the Program Works
The program welcomes the user.
The user enters their personal information.
The program stores the information in variables.
The entered values, data types, and memory addresses are displayed.
The program calculates the approximate birth year using the entered age.
A thank-you message is displayed before the program exits.
Sample Output
welcome to the intractive personal data collactor!

