# Python Expense Tracker

A beginner-friendly command-line Expense Tracker built with Python. This
project lets users enter multiple expense amounts, keeps a running
total, and displays the final amount spent when the user types `quit`.

## Features

-   Add multiple expenses during one session.
-   Accept whole numbers and decimal amounts.
-   Show the current total after each valid expense.
-   Reject zero and negative amounts.
-   Handle invalid input without crashing.
-   Display the final total when the user exits.

## Requirements

-   Python 3
-   No external libraries are required.

## Project Structure

``` text
Python-Expense-Tracker/
└── expense_tracker.py
```

## How to Run

1.  Install Python 3 if it is not already installed.

2.  Download or clone this repository.

3.  Open a terminal in the project folder.

4.  Run the program:

    ``` bash
    python expense_tracker.py
    ```

    If your system uses the `python3` command, run:

    ``` bash
    python3 expense_tracker.py
    ```

## How to Use

1.  Run the program.
2.  Enter an expense amount when prompted, for example `100` or `49.50`.
3.  The program confirms the expense and updates the current total.
4.  Continue entering expenses as needed.
5.  Type `quit` to finish and display the final total.

## Example

``` text
================================
      WELCOME TO EXPENSE TRACKER
================================

Enter expense amount (or type 'quit' to finish): 100
Expense added successfully!
Current Total: Rs. 100.0

Enter expense amount (or type 'quit' to finish): 50
Expense added successfully!
Current Total: Rs. 150.0

Enter expense amount (or type 'quit' to finish): quit

================================
          EXPENSE SUMMARY
================================
Total Spent: Rs. 150.00
Thank you for using Expense Tracker!
```

## Concepts Practiced

-   Variables and data types
-   User input with `input()`
-   Type conversion with `float()`
-   `while` loops
-   Conditional statements
-   The accumulator pattern (`total = total + expense`)
-   Error handling with `try` and `except`
-   Loop control with `break` and `continue`

## Notes and Limitations

-   Expenses are stored only in memory while the program is running.
-   The expense history is not saved to a file or database.
-   The currency label is displayed as `Rs.`; change it in the code if
    you want to use another currency.

## Possible Future Improvements

-   Save expenses to a file.
-   Show a list of individual expenses.
-   Categorize expenses (such as food, travel, and shopping).
-   Add a daily or monthly expense summary.
-   Allow users to delete or edit an expense.

------------------------------------------------------------------------

Created as a Python programming practice project to learn input
handling, loops, validation, and running totals.
