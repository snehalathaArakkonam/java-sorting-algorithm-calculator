<div align="center">

# ⚡ GUI-BASED ALGORITHM CALCULATOR ⚡

### *A Java Swing Powered Sorting Visualizer & Code Explorer*

[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Swing](https://img.shields.io/badge/Java%20Swing-GUI-blue?style=for-the-badge)](https://docs.oracle.com/javase/tutorial/uiswing/)
[![AWT](https://img.shields.io/badge/Java%20AWT-Toolkit-orange?style=for-the-badge)](https://docs.oracle.com/javase/8/docs/api/java/awt/package-summary.html)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)]()

<br>
</div>

---

## 📖 Table of Contents

- [Abstract](#-abstract)
- [Introduction](#-introduction)
- [Features](#-features)
- [Tech Stack & Concepts Used](#-tech-stack--concepts-used)
- [Screenshots](#-screenshots)
- [How It Works](#-how-it-works)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Conclusion](#-conclusion)
- [References](#-references)
- [Author](#-author)

---

## 📌 Abstract

**Algorithm Calculator** is a Graphical User Interface (GUI) based desktop application built in **Java**. It allows users to perform sorting operations on any integer array and get instant, visual results. This tool is designed to be a **time-saving learning aid** for students and a **teaching aid** for faculty while explaining classic sorting algorithms.

---

## 🚀 Introduction

This GUI-based application is developed using **Java Swing** and **AWT** for the interface layer. The application is structured around **two main frames**:

| Frame | Description |
|-------|-------------|
| 🏠 **Main Menu Frame** | Displays 6 buttons — one for each sorting algorithm |
| 🧮 **Operation Frame** | Contains an input text area, submit button, output text area, and "Open Code" button |

### Workflow
1. User selects a sorting algorithm from the main menu.
2. The corresponding operation frame opens with an **input area**.
3. User enters integers and clicks **Submit**.
4. The **sorted array** is instantly displayed in the output area.
5. Clicking **Open Code** launches the algorithm's source file in Notepad via Java's `ProcessBuilder`.

This mini-project was built as a hands-on learning exercise to apply core Java concepts alongside fundamental sorting algorithms.

---

## ✨ Features

- 🖥️ Clean, intuitive **Java Swing GUI**
- 🔄 Seamless **frame switching** (visibility toggling between main menu & operation frames)
- 🔢 Real-time sorting of **user-input integer arrays**
- 📂 **"Open Code"** button — opens algorithm source code directly in Notepad
- ⚠️ Built-in **Exception Handling** for invalid inputs
- 🎯 Implements **6 core sorting algorithms** with dedicated UI screens

---

## 🛠 Tech Stack & Concepts Used

<div align="center">

| Category | Technologies / Concepts |
|----------|--------------------------|
| **Language** | Java |
| **GUI Toolkit** | Java Swing, Java AWT |
| **Core Concepts** | Exception Handling, Inheritance, Event Handling |
| **System Integration** | `java.lang.ProcessBuilder` (launches Notepad for source viewing) |
| **Algorithms** | Bubble Sort, Insertion Sort, Selection Sort, Merge Sort, Quick Sort, Heap Sort |

</div>

### Java Classes & Interfaces Used

```java
java.awt.EventQueue
javax.swing.JFrame
javax.swing.JButton
javax.swing.JTextField
javax.swing.JLabel
javax.swing.JTextArea
java.awt.event.ActionListener
java.awt.event.ActionEvent
java.awt.Font
java.lang.ProcessBuilder
```

---

## 📸 Screenshots

<div align="center">

### 🏠 Main Frame — Algorithm Selection Menu
<img src="Images/Main.PNG" alt="Main Frame Screenshot" width="80%">

<br><br>

### 🧮 Sorting Frame — Input, Output & Source Code Viewer
<img src="Images/Frame.PNG" alt="Sorting Operation Frame Screenshot" width="80%">

</div>
Each algorithm button is mapped to a unique **key**, which determines which sorting logic runs on the input array submitted by the user.

---

## 📂 Project Structure
```
GUI-based-Algorithm-Calculator/

├── Images/

│   ├── Main.PNG

│   └── Frame.PNG

├── src/

│   ├── MainFrame.java

│   ├── BubbleSort.java

│   ├── InsertionSort.java

│   ├── SelectionSort.java

│   ├── MergeSort.java

│   ├── QuickSort.java

│   └── HeapSort.java

└── README.md

```
---
## ⚙️ How It Works

```mermaid
flowchart TD
    A[🏠 Main Frame<br/>6 Algorithm Buttons] -->|User clicks an algorithm| B{Selected Algorithm}
    B --> C[🧮 Operation Frame Opens<br/>setVisible true]
    A -->|Main Frame Hides| D[setVisible false]
    
    C --> E[📝 User enters integers<br/>in Input Text Area]
    E --> F[▶️ Click Submit Button]
    F --> G[🔄 Sorting Algorithm Executes<br/>based on selected key]
    G --> H[📤 Sorted Array displayed<br/>in Output Text Area]
    
    C --> I[📂 Click Open Code Button]
    I --> J[⚙️ ProcessBuilder Object Created]
    J --> K[📄 Opens Source File<br/>in Notepad]
    
    style A fill:#1f6feb,color:#fff
    style C fill:#238636,color:#fff
    style G fill:#9e6a03,color:#fff
    style K fill:#8250df,color:#fff
```

Each of the 6 buttons on the **Main Frame** is mapped to a unique **key**, which is passed to the **Operation Frame** to determine which sorting algorithm runs on the integers entered by the user.

---
### ✅ Prerequisites

- ☑️ Java JDK **8 or above** installed
- ☑️ Any IDE — *Eclipse / IntelliJ / NetBeans* (or just a terminal + JDK)
- ☑️ Notepad (or default text editor) available on the system — required for the **Open Code** feature

### 📥 Installation & Run

```bash
# 1️⃣ Clone the repository
git clone https://github.com/snehalathaArakkonam/GUI-based-Algorithm-Calculator.git

# 2️⃣ Navigate into the project folder
cd GUI-based-Algorithm-Calculator

# 3️⃣ Compile all Java source files
javac src/*.java -d bin

# 4️⃣ Run the application
java -cp bin MainFrame
```

### 🖱️ Usage

1. Launch the app — the **Main Frame** opens with 6 sorting algorithm buttons.
2. Click on any algorithm (e.g., **Quick Sort**).
3. Enter a comma-separated array of integers in the **Input Text Area**.
4. Click **Submit** to view the sorted result in the **Output Text Area**.
5. Click **Open Code** to view the algorithm's source code in Notepad.

### Prerequisites
- Java JDK 8 or above installed
- Any IDE (Eclipse / IntelliJ / NetBeans) or command line

### Run the Application

```bash
# Clone the repository
git clone https://github.com/snehalathaArakkonam/GUI-based-Algorithm-Calculator.git

# Navigate to the project directory
cd GUI-based-Algorithm-Calculator

# Compile the source files
javac src/*.java

# Run the main frame
java -cp src MainFrame
```

---

## 🎓 Conclusion

By implementing this project, we learned how to build a **Graphical User Interface based application** using **Java Swing**. The project also reinforced core Java concepts like **inheritance**, **exception handling**, and the **ProcessBuilder class**. Projects like this strengthen problem-solving skills and help build a portfolio that stands out.

---

## 📚 References

1. *The Complete Reference JAVA* — Seventh Edition
2. [JavaTpoint - Java Swing](https://www.javatpoint.com/java-swing)
3. [GeeksforGeeks](https://www.geeksforgeeks.org)

---

## 👩‍💻 Author

<div align="center">

**Sneha Latha**

[![GitHub](https://img.shields.io/badge/GitHub-snehalathaArakkonam-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/snehalathaArakkonam)

⭐ **If you found this project helpful, consider giving it a star!** ⭐

</div>
