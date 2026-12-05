# Python To-Do List

A simple command-line To-Do List application built with Python. It
allows users to add tasks, view their current tasks, and exit the
program through a menu-driven interface.

## Features

-   **Add Task:** Enter a task and add it to your to-do list.
-   **View Tasks:** Display all added tasks with numbered entries.
-   **Input Validation:** Prevents empty tasks from being added.
-   **Menu Navigation:** Choose an option to add tasks, view tasks, or
    exit.

## Requirements

-   Python 3

No external libraries are required.

## How to Run

1.  Make sure Python 3 is installed on your computer.

2.  Download or clone this repository.

3.  Open a terminal in the project folder.

4.  Run the following command:

    ``` bash
    python todo.py
    ```

    On some systems, you may need to use:

    ``` bash
    python3 todo.py
    ```

## How to Use

When the program starts, you will see this menu:

``` text
1. Add task
2. View tasks
3. Exit
```

-   Enter `1` to add a task, then type your task.
-   Enter `2` to display all tasks.
-   Enter `3` to exit the application.
-   Any other choice will display an invalid-choice message.

## Important Note

Tasks are stored in memory while the program is running. They are not
saved to a file or database, so the list is cleared when you exit the
application.

## Project File

-   `todo.py` --- Contains the Python code for the To-Do List
    application.

## Future Improvements

Possible enhancements include:

-   Marking tasks as completed.
-   Deleting or editing tasks.
-   Saving tasks so they remain available after restarting the program.

------------------------------------------------------------------------

**Created as a beginner-friendly Python project for practicing lists,
loops, conditional statements, and user input.**
