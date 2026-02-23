
# 🧩 Sudoku Solver Using Python (Backtracking Algorithm)

A Python program that solves a 9×9 Sudoku puzzle using the **Backtracking Algorithm**.

This project demonstrates recursion, logical validation, and problem-solving using Python.

---

## 📌 Features

* Solves any valid 9×9 Sudoku puzzle
* Uses backtracking technique
* Checks row, column, and 3×3 grid validity
* Prints both unsolved and solved Sudoku
* Handles cases where no solution exists

---

## 🛠️ Technologies Used

* Python 3
* Recursion
* Backtracking Algorithm

---

## 🧠 How the Algorithm Works

The program follows these steps:

1. Find an empty cell (represented by `0`)
2. Try numbers from 1 to 9
3. Check if the number is valid:

   * Not in the same row
   * Not in the same column
   * Not in the same 3×3 box
4. If valid, place the number
5. Recursively solve the remaining grid
6. If no number works, backtrack

This technique is called **Backtracking**, where the program tries possibilities and reverses decisions when they fail.

---

## 📂 Project Structure

```
Sudoku.py
README.md
```

---

## ▶️ How to Run the Program

1. Make sure Python 3 is installed.
2. Clone this repository:

   ```
   git clone https://github.com/your-username/your-repo-name.git
   ```
3. Navigate to the folder:

   ```
   cd your-repo-name
   ```
4. Run the program:

   ```
   python Sudoku.py
   ```

---

## 💻 Example Input (Sudoku Grid)

Empty cells are represented by `0`.

```
[5, 3, 0, 0, 7, 0, 0, 0, 0]
[6, 0, 0, 1, 9, 5, 0, 0, 0]
[0, 9, 8, 0, 0, 0, 0, 6, 0]
...
```

---

## ✅ Example Output

```
Solved Sudoku:
[5, 3, 4, 6, 7, 8, 9, 1, 2]
[6, 7, 2, 1, 9, 5, 3, 4, 8]
...
```

---

## 🎯 Learning Objectives

This project helps you understand:

* Recursion in Python
* Backtracking algorithm
* 2D lists (matrix handling)
* Logical validation techniques
* Problem-solving strategies

---

## 🚀 Future Improvements

* Add user input for custom Sudoku puzzle
* Add GUI using Tkinter
* Improve grid display formatting
* Add difficulty levels
* Convert into a web application

---

## 👩‍💻 Author

**Swathi Shettigar**
BCA Student



Tell me which version you need 😊
