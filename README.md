# File-I-O-Notes #


# Java CLI Notes Application

A simple, lightweight command-line interface (CLI) application for taking notes, built with Java. This project demonstrates basic file input/output (I/O) operations using `FileWriter` and `BufferedReader`.

-----

## Features

  * **📝 Write Notes**: Add new notes that are instantly saved to a local file.
  * **📖 Read Notes**: View a list of all previously saved notes.
  * **💾 Persistent Storage**: Notes are appended to a `notes.txt` file, ensuring they persist between sessions.
  * **✅ Simple Interface**: Easy-to-use menu-driven navigation.

-----

## Requirements

To compile and run this application, you only need:

  * **Java Development Kit (JDK)** version 8 or higher.

-----

## How to Run

Follow these steps to get the application running on your local machine:

1.  **Save the Code**: Save the provided Java code into a file named `NotesApp.java`.

2.  **Open a Terminal**: Open your command prompt or terminal and navigate to the directory where you saved the file.

3.  **Compile the Code**: Run the Java compiler to create the `.class` file.

    ```bash
    javac NotesApp.java
    ```

4.  **Execute the Program**: Run the compiled Java application.

    ```bash
    java NotesApp
    ```

A file named `notes.txt` will be automatically created in the same directory when you save your first note.

-----

## How to Use

Once the application is running, you will be presented with a menu:

```
--- Simple Notes App ---
1. Write a new note 📝
2. Read all notes 📖
3. Exit 👋
Enter your choice:
```

  * Enter `1` to type and save a new note.
  * Enter `2` to display all the notes currently saved in `notes.txt`.
  * Enter `3` to close the application.
