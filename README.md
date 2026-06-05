# 🏋️ BMI Calculator – Java OOP Project

A **Java-based BMI (Body Mass Index) Calculator** developed using **Object-Oriented Programming (OOP)** concepts. This console application helps users calculate their BMI, determine their health category, maintain BMI records, and handle invalid inputs efficiently through exception handling.

---

## 📖 Project Overview

BMI (Body Mass Index) is a widely used health metric that evaluates whether a person's weight is appropriate for their height. This project provides a simple and interactive console-based interface where multiple users can calculate and track their BMI values.

The application demonstrates core Java programming concepts, including class design, encapsulation, collections, exception handling, and user input validation.

---

## ✨ Key Features

* ✅ Calculate BMI using height and weight
* ✅ Accept height in meters or centimeters
* ✅ Support for multiple users
* ✅ Maintain BMI calculation history
* ✅ Display BMI category based on standard ranges
* ✅ Input validation and exception handling
* ✅ Menu-driven user interface
* ✅ Object-Oriented Programming implementation

---

## 📐 BMI Formula

BMI is calculated using:

BMI = Weight (kg) / Height² (m²)

Example:

Weight = 70 kg

Height = 1.75 m

BMI = 70 / (1.75 × 1.75) = 22.86

---

## 📊 BMI Classification

| BMI Value      | Health Status |
| -------------- | ------------- |
| Below 18.5     | Underweight   |
| 18.5 – 24.9    | Normal Weight |
| 25.0 – 29.9    | Overweight    |
| 30.0 and above | Obese         |

---

## 🏗️ Technologies Used

* Java
* Object-Oriented Programming (OOP)
* Java Collections Framework
* Exception Handling
* ArrayList
* Scanner Class

---

## 📚 OOP Concepts Implemented

### Encapsulation

User and BMI-related data are stored within dedicated classes with controlled access.

### Abstraction

BMI calculation logic is separated from user interaction logic.

### Modular Design

The application is divided into multiple classes to improve maintainability and readability.

### Data Management

BMI records are stored using Java Collections for efficient retrieval and display.

---

## 📂 Project Structure

BMI-Calculator/
│
├── Person.java          # Stores user details
├── BMIRecord.java       # Represents a BMI record
├── BMICalculator.java   # BMI calculation and category logic
├── BMIMainApp.java      # Main application with menu system
└── README.md

---

## 🖥️ Application Menu

=========================
      BMI Calculator
=========================
1. Calculate BMI
2. View BMI History
3. Exit
=========================
Enter your choice:

---

## ▶️ Getting Started

### Prerequisites

* Java JDK 8 or higher
* Command Prompt / Terminal
* Any Java IDE (IntelliJ IDEA, Eclipse, VS Code)

### Clone the Repository

git clone https://github.com/singhabhi206/BMI-Calculator.git

### Compile the Project

javac *.java

### Run the Application

java BMIMainApp

---

## 📸 Sample Output

Enter Name: Abhishek
Enter Weight (kg): 72
Enter Height (m): 1.75

BMI: 23.51
Category: Normal Weight

---

## 🎯 Learning Outcomes

This project helps beginners understand:

* Java Programming Fundamentals
* Object-Oriented Design
* Class Relationships
* Exception Handling
* User Input Validation
* Collection Framework Usage
* Console-Based Application Development

---

## 🚀 Future Improvements

* Save BMI history to files or database
* Add user login system
* Include age and gender-based recommendations
* Generate BMI reports in PDF format
* Build a graphical interface using JavaFX or Swing
* Develop a REST API using Spring Boot
* Integrate health and fitness recommendations

---

## 👨‍💻 Author

**Abhishek Kumar Singh**

B.Tech Information Technology Student

Passionate about Java Development, Software Engineering, and Problem Solving.

---

## 📄 License

This project is open-source and available for educational and learning purposes.
