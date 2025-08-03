# 📝 Command-Line Task Manager

## 🎯 Objective
This is a command-line task manager built with Python 3. It helps users manage daily tasks by providing basic functionalities: adding, viewing, completing, and deleting tasks.

---

## ✅ Features
- **Add Task** – Create a new task with an auto-incremented ID
- **View Tasks** – Display all tasks with status
- **Complete Task** – Mark a task as completed
- **Delete Task** – Remove a task from the list
- **Exit** – End the task manager program

---

## ⚙️ Technologies Used
- Language: **Python 3.x**
- No external libraries or frameworks
- No manual input via `input()` – uses simulated command list (`commands_to_execute`)

---

## 📦 Data Structure
Tasks are stored in a list of dictionaries, each with the following format:
```python
{
    "id": int,
    "description": str,
    "completed": bool
}
```

---

## 💡 Approach
- All user interactions are simulated using a predefined list of command tuples.
- Each command is processed in sequence, ensuring automated testing and reproducibility.
- Functions are modular and well-commented for clarity.

---

## 🚧 Challenges Faced
- Ensuring unique, auto-incremented IDs for each task.
- Handling invalid or missing command arguments gracefully.
- Providing clear feedback for all user actions, especially errors.

---

## ✨ Enhancements & Extensions
- Robust input validation for command arguments and task IDs.
- Informative messages for invalid operations (e.g., deleting non-existent tasks).
- Easily extendable for features like editing tasks or saving to a file.

---

## 🔒 Input Validation
- Checks for correct number of arguments for each command.
- Handles invalid task IDs and non-integer inputs with error messages.
- Prevents operations on non-existent tasks.

---

## 📄 How to Run
1. Ensure you have Python 3 installed.
2. Run `task_manager.py` in your terminal:
   ```sh
   python3 task_manager.py
   ```
3. The program will execute the simulated commands and display output in the
