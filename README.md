# myPrograms

A collection of Java Eclipse projects covering core Java fundamentals and Object-Oriented Programming (OOP) concepts.

## Tech Stack

- **Language:** Java
- **IDE / Project Format:** Eclipse JDT (`.project`, `.classpath`)

## Topics & Packages Covered

- **`Alphabet/`:** Basic Java classes and functions (`Employee.java`, `Function.java`).
- **`Batch13/`:** Package organization and class exercises (`com.batch13.avinash`, `com.batch13.demo`, `com.batch13.example` — `Employee`, `Student`, `Seat`, `rectangle`).
- **`Fuel/`:** Core OOP and Java concepts organized by package:
  - `com.fuel.abstraction`: Abstract classes and methods (`Student`, `Child`, `Test`)
  - `com.fuel.assignment`: Multi-level class hierarchy (`Parent`, `Child`, `GrandChild`, `Client`)
  - `com.fuel.constructor`: Constructor chaining (`Parent`, `Child`, `Test`)
  - `com.fuel.example`: Encapsulation (`Encapsulation`, `Employee`, `Test`)
  - `com.fuel.exception`: Exception handling (`Employee`, `Test`)
  - `com.fuel.inheritance`: Inheritance (`Parent`, `Child`, `Client`)
  - `com.fuel.interfacedemo`: Interfaces and multiple inheritance (`I1`, `I2`, `I3`, `I11`, `I22`, `Child`, `Demo`, `Client`)
  - `com.fuel.polymorphism`: Method and constructor overloading (`ConstructorOverloading`, `Parent`, `Child`, `Employee`, `Test`)

## Project Structure

```text
myPrograms/
├── Alphabet/       # Basic Java classes and functions
├── Batch13/        # Package and class exercises
└── Fuel/           # OOP & core Java packages (abstraction, inheritance, polymorphism, etc.)
```

## Local Setup & Usage

### Prerequisites

- Java Development Kit (JDK 8 or higher)
- Eclipse IDE (optional)

### Run via Eclipse

1. Open Eclipse and choose **File > Import > Existing Projects into Workspace**.
2. Select `Alphabet`, `Batch13`, or `Fuel` and run any class containing a `main` method.

### Run via Command Line (Example)

```bash
cd Fuel/src
javac com/fuel/polymorphism/ConstructorOverloading.java
java com.fuel.polymorphism.ConstructorOverloading
```
