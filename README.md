# 🐍 PyQuest - Python Code Mastery Game

**PyQuest** is a professional gamified web application that teaches Python from absolute beginner to advanced concepts (60+ curriculum levels) through interactive, hard code challenges.

## 🌟 Key Features

1. **60+ Python Curriculum Levels**:
   - **Tier 1: Basics & Fundamentals** (Variables, Data Types, Casting, I/O, Operators)
   - **Tier 2: Strings & Control Flow** (Formatting, Slicing, Conditionals, Loops, Match-case)
   - **Tier 3: Functional & Data Structures** (*args, **kwargs, Scope, Recursion, Lambda, Lists, Tuples, Sets, Dicts, Comprehensions)
   - **Tier 4: Files, Modules & Exceptions** (Try-except, Custom Exceptions, Math, Random, Collections, Itertools, JSON, CSV, Pathlib)
   - **Tier 5: Object-Oriented Programming** (Classes, Objects, Methods, Inheritance, Polymorphism, Encapsulation, Abstraction, Magic Methods)
   - **Tier 6: Advanced Python** (Iterators, Generators, Decorators, Context Managers, Regex, Datetime, Type Hints, Testing, Asyncio, Multithreading, PEP 8)

2. **3 Lives System & Retries**:
   - Each level attempt gives you **3 Heart Lives**.
   - If code fails test assertions, 1 life is lost with audio feedback.
   - Reaching 0 lives triggers Game Over with a free retry to restore 3 lives.

3. **Level-by-Level Unlocking**:
   - Next level unlocks ONLY when the current level challenge is solved.
   - Progress and XP are saved automatically in your browser (`localStorage`).

4. **Real In-Browser Python Engine**:
   - Executes real Python 3 code via WebAssembly (Pyodide) directly in the browser!

5. **Gamification & Rewards**:
   - XP Points calculation (Base XP + Remaining Lives multiplier + Streak bonus).
   - Hint system (spend accumulated XP to reveal hints).
   - Web Audio API retro sci-fi sound effects and victory particle confetti!

## 🚀 How to Run

Simply open `index.html` directly in any web browser!
- **Path**: `C:\Users\rithv\Desktop\PyQuest-Python-Game\index.html`
