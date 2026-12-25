# General Knowledge Quiz

**Project 4 – Python Programming | DecodeLabs Industrial Training Kit (Batch 2026)**

## Project overview

The General Knowledge Quiz is a simple command-line Python program. It asks the user three general knowledge questions, checks each answer, awards one point for every correct answer, and displays the final score at the end.

This project practices Python control flow, variables, user input, input sanitization, comparison operators, and formatted output.

## Features

- Asks three general knowledge questions.
- Awards **1 point** for each correct answer.
- Maintains a running score starting at `0`.
- Accepts answers regardless of uppercase or lowercase letters.
- Removes accidental spaces before and after the user's answer.
- Displays whether each answer is correct or incorrect.
- Shows the correct answer when the user is wrong.
- Displays the final score out of 3.
- Gives a final message based on the score.

## Questions included

1. What is the capital of France? — Paris
2. Which planet is the largest in our solar system? — Jupiter
3. Which planet is known as the Red Planet? — Mars

## Requirements

- Python 3.6 or newer
- No third-party libraries are required.

## Project structure

```text
general-knowledge-quiz/
├── general_knowledge_quiz.py
└── README.md
```

## How to run

1. Download and extract the project ZIP file.
2. Open the extracted folder in Visual Studio Code.
3. Open `general_knowledge_quiz.py`.
4. Open the VS Code terminal.
5. Run this command:

   ```bash
   python general_knowledge_quiz.py
   ```

   If your system uses `python3`, run:

   ```bash
   python3 general_knowledge_quiz.py
   ```

6. Answer each question and review your final score.

## Example output

```text
=============================================
          GENERAL KNOWLEDGE QUIZ
=============================================
Answer the following 3 questions.
Each correct answer earns 1 point.
You can type answers in uppercase or lowercase.

Question 1: What is the capital of France?
Your answer: PARIS
Correct! +1 point.

Question 2: Which planet is the largest in our solar system?
Your answer: jupiter
Correct! +1 point.

Question 3: Which planet is known as the Red Planet?
Your answer: mars
Correct! +1 point.

=============================================
QUIZ COMPLETED! Your final score is: 3/3
=============================================
Excellent work! You got all answers correct.
```

The example shows one possible run. Actual results depend on the user's answers.

## How the program works

1. **Score initialization:** The program creates `score = 0` before asking questions.
2. **Input capture:** `input()` receives the user's answer as text.
3. **Input sanitization:** `.strip()` removes leading and trailing spaces, while `.lower()` converts the answer to lowercase. This means inputs such as `Paris`, `PARIS`, and ` paris ` are treated equally.
4. **Answer evaluation:** An `if-else` statement compares the normalized answer with the correct answer using `==`.
5. **Score update:** The function returns `1` for a correct answer and `0` for an incorrect answer. The returned value is added to the running score.
6. **Final result:** The program uses `if`, `elif`, and `else` to display a message based on the final score.
7. **Formatted output:** f-strings display question numbers, feedback, and the final score.

## Python concepts used

- Variables and integer data types
- `input()` and `print()`
- Functions and return values
- `if`, `elif`, and `else`
- Equality operator (`==`)
- `.strip()` and `.lower()` string methods
- Score accumulation with `+=`
- f-strings
- Main function and `if __name__ == "__main__"`

## Author

**Muhammad Ahmad Mazhar**  
Python Programming – Project 4  
DecodeLabs Industrial Training Kit – Batch 2026
