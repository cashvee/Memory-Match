
# 📌Memory Match Game

A **Java-based card matching game** developed as part of an **Object-Oriented Programming course project**. The game features an interactive GUI built with **Java Swing**, where players flip cards on a 4x4 grid to find matching pairs. The implementation emphasizes **modular design** and demonstrates key OOP concepts such as **interfaces, abstract classes, custom exceptions, and multithreading**.

---

### 🎮 How to Play:

* The game begins with a **4x4 grid** of face-down cards.
* Players flip two cards at a time to reveal their images.
* If the cards match, they remain face-up; otherwise, they flip back after a short delay.
* Invalid actions (e.g., flipping the same card twice) are caught with **custom exceptions**.

---

### ✨ Key Features:

* **Matchable Interface** – Defines rules for checking card matches.
* **Multithreading** – Handles delays for non-matching flips smoothly.
* **Custom Exception Handling** – Prevents invalid moves.
* **GUI with Images** – Each card has distinct front and back images.

---

### 🚀 Getting Started:

1. **Clone the repository**

   ```bash
   # Using HTTPS
   git clone https://github.com/enigmatronix13/Memory-Match-Game.git

   # Or with SSH
   git clone git@github.com:enigmatronix13/Memory-Match-Game.git
   ```

2. **Navigate to the project folder**

   ```bash
   cd Memory-Match-Game
   ```

3. **Compile and run the game**

   ```bash
   javac MemoryMatchGame.java
   java MemoryMatchGame
   ```

