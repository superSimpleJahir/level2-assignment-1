# TypeScript Mastery & Assignment Solutions

Welcome to the **TypeScript Mastery** project! This repository contains a collection of practical TypeScript coding solutions and educational blog posts covering essential TypeScript concepts.

## 🚀 Project Overview

This project is divided into two main parts:
1.  **Practical Solutions**: A set of common programming problems solved using TypeScript's powerful type system.
2.  **Educational Content**: Four deep-dive articles explaining core TypeScript features that help developers write safer and cleaner code.

---

## 📁 Project Structure

```text
├── solutions.ts      # TypeScript implementation of 7 common problems
├── blog-1.md         # Article: any vs. unknown - Type Safety Hole
├── blog-2.md         # Article: Pick and Omit Utility Types
├── blog-3.md         # Article: Power of Generics
└── blog-4.md         # Article: Four Pillars of OOP in TypeScript
```

---

## 💻 Practical Solutions (`solutions.ts`)

The `solutions.ts` file includes well-documented implementations for the following:

-   **Problem 1**: Filtering even numbers from an array.
-   **Problem 2**: Reversing a string using arrow functions.
-   **Problem 3**: Type checking using Union types and Type Guards.
-   **Problem 4**: Generic property getter using `keyof` constraints.
-   **Problem 5**: Interface manipulation and extending object shapes.
-   **Problem 6**: Object-Oriented Programming with Class Inheritance.
-   **Problem 7**: Calculating array intersection using modern `Set` logic.

---

## 📝 Educational Blog Posts

### 1. `any` vs. `unknown` ([blog-1.md](./blog-1.md))
Explores why `any` is considered a "type safety hole" and how `unknown` provides a safer alternative by enforcing type narrowing and validation.

### 2. `Pick` and `Omit` ([blog-2.md](./blog-2.md))
Details how to use TypeScript's utility types to keep your code **DRY (Don't Repeat Yourself)** by creating specialized "slices" of interfaces.

### 3. Power of Generics ([blog-3.md](./blog-3.md))
Explains how Generics allow you to build reusable, strictly typed components and functions that work with multiple data types without losing safety.

### 4. Four Pillars of OOP ([blog-4.md](./blog-4.md))
A comprehensive guide on how **Encapsulation, Abstraction, Inheritance, and Polymorphism** help reduce complexity in large-scale TypeScript projects.

---

## 🛠️ Technologies Used

-   **Language**: TypeScript
-   **Runtime**: Node.js
-   **Principles**: OOP, Functional Programming, DRY, Type Safety

---

## ⚙️ How to Run

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/superSimpleJahir/level2-assignment-1.git
    ```
2.  **Run the solutions**:
    You can use `ts-node` to run the solutions file directly:
    ```bash
    node solutions.ts
    ```

---
