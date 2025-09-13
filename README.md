# 🎮 Hangman Game (Python)

A simple **command-line Hangman game** built with Python.  
The player guesses letters of a hidden word until they either guess it correctly or run out of attempts.

---

## 📌 Features
- Random word selection from a custom word list (`wordlist.py`).
- ASCII-art hangman graphics that update with each wrong guess.
- Prevents duplicate guesses.
- Validates user input (only single letters allowed).
- Win/Lose messages at the end of the game.

---

## 📂 Project Structure


---

## ⚙️ Requirements
- Python 3.x

No external libraries are required.

---

## ▶️ How to Run
1. Clone or download the repository.
2. Make sure you have a file named **`wordlist.py`** in the same directory as `hangman.py`.  
   Example `wordlist.py`:
   ```python
   words = ["python", "hangman", "programming", "developer", "challenge"]

3. python hangman.py

------
 o
 |
   
------
_ _ _ _ _ _
Enter a letter: a

