
# Hangman Game 🎯

A **Java console-based Hangman game** that randomly selects a word from a text file and lets the player guess letters. The player has up to **6 wrong guesses** before the game ends.

## 📜 Features

* Reads a list of words from a `Words.txt` file.
* Randomly selects a word for each game.
* Displays a dynamic **hangman ASCII art** as wrong guesses increase.
* Tracks and displays the current guessed state of the word.
* Ends the game when the player wins or makes 6 wrong guesses.

## 🛠️ Technologies Used

* **Java** (JDK 8 or higher)
* File I/O (`BufferedReader`, `FileReader`)
* ArrayList for dynamic storage
* Switch expressions for ASCII art rendering

## 🚀 How to Run

1. **Prepare your words list**

   * Create a file named `Words.txt` in the same directory.
   * Add one word per line, for example:

     ```
     apple
     banana
     computer
     programming
     java
     ```

2. **Compile the program**

   ```
   javac Hangman.java
   ```

3. **Run the program**

   ```
   java Hangman
   ```

## 🎮 Example Output

```
************************
Welcome to Java Hangman!
************************

Word: _ _ _ _ _

Guess a letter: a
Correct guess!

Word: a _ _ _ a
...
```

## 📌 Rules

* You have **6 chances** before the hangman is complete.
* Guess letters one at a time.
* Win by revealing the full word before the hangman is fully drawn.

## 📄 License

This project is licensed under the MIT License – feel free to use and modify it.

---
