# Enterprise Random Password Generator

**Project 3 – Python Programming | DecodeLabs Industrial Training Kit (Batch 2026)**

A command-line password generator built with Python's standard library. It accepts a password length and creates a strong password containing uppercase and lowercase letters, digits, and punctuation symbols.

## Features

- Uses `secrets.choice()` for cryptographically secure random selection.
- Uses Python's `string` module to build the character pool.
- Includes uppercase letters, lowercase letters, digits, and special characters.
- Validates the user's input and handles non-numeric values.
- Accepts password lengths from 15 to 128 characters.
- Uses a list and `''.join()` to build the password efficiently.
- Displays an estimated entropy value in bits.

## Requirements

- Python 3.6 or newer
- No third-party packages are required.

## Project files

```text
password-generator-project/
├── password_generator.py
└── README.md
```

## How to run

1. Download or clone this project.
2. Open the project folder in VS Code or a terminal.
3. Run:

   ```bash
   python password_generator.py
   ```

   On some systems, use:

   ```bash
   python3 password_generator.py
   ```

4. Enter a whole-number password length between 15 and 128.
5. The program prints the generated password and its estimated entropy.

## Example

```text
====================================================
       ENTERPRISE RANDOM PASSWORD GENERATOR
====================================================
Create a strong password with letters, numbers,
and special characters.

Enter password length (15-128): 20

----------------------------------------------------
Your generated password:
[Your generated password will appear here]
----------------------------------------------------
Password length: 20 characters
Character pool size: 94
Estimated entropy: [calculated value] bits

Keep this password private and store it securely.
```

The password shown by the program will be different each time.

## How it works

1. **Input:** `get_password_length()` asks the user for a password length and checks that it is a valid integer within the accepted range.
2. **Character pool:** `string.ascii_letters`, `string.digits`, and `string.punctuation` provide the available characters.
3. **Secure selection:** `secrets.choice()` selects each character using a source intended for security-sensitive applications.
4. **String construction:** A list stores the selected characters, and `"".join()` combines them into one password efficiently.
5. **Entropy estimate:** The program calculates the theoretical entropy using:

   `Entropy = Length × log2(Character Pool Size)`

   This estimate assumes each character is selected uniformly and independently from the complete character pool.

## Important security note

The Python `random` module is intended for general-purpose pseudo-random tasks and should not be used to generate passwords. This project uses `secrets`, which is designed for security-sensitive values.

The entropy value is a theoretical estimate, not a guarantee that a password is impossible to guess. Do not reuse generated passwords, and use a trusted password manager to store them.

## Concepts practiced

- Importing standard Python modules
- Strings and character sets
- User input and type conversion
- `while` loops and conditional statements
- Functions
- List comprehensions
- Exception handling (`try` / `except`)
- Secure random selection
- String manipulation with `join()`
- Basic logarithms and password entropy

## Author

**Muhammad Ahmad Mazhar**  
Python Programming – Project 3  
DecodeLabs Industrial Training
