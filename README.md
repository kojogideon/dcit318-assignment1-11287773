# DCIT 318: Programming II Assignment 1

This repository contains three C# console applications for DCIT 318 Assignment 1:

## 1. Grade Calculator
Prompts the user to enter a numerical grade (0-100) and displays the corresponding letter grade:
- 90 and above: A
- 80-89: B
- 70-79: C
- 60-69: D
- Below 60: F

## 2. Ticket Price Calculator
Prompts the user to enter their age and calculates the movie ticket price:
- Standard price: GHC10
- Discounted price (age 12 and below, or 65 and above): GHC7

## 3. Triangle Type Identifier
Prompts the user to enter the lengths of three sides and determines the triangle type:
- Equilateral: All sides equal
- Isosceles: Two sides equal
- Scalene: No sides equal

---

## How to Run
Each application is in its own folder. To run an application:
1. Open a terminal and navigate to the desired folder (e.g., `GradeCalculator`).
2. Compile the program:
   ```bash
   mcs Program.cs
   ```
3. Run the program:
   ```bash
   mono Program.exe
   ```

Repeat for each application as needed.
