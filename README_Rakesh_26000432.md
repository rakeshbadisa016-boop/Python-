# Python Activity-Based Learning — 10 Case Studies

**Student Name:** Rakesh  
**Roll Number:** 26000432  
**Year / Semester:** 1  

> **Syllabus restriction:** These solutions use only the topics in the assigned syllabus: computational thinking, algorithms, flowcharts, pseudocode, variables, data types, operators, conditionals, loops, strings, pattern generation, lists, nested lists, tuples, tuple operations and unpacking. No functions, dictionaries, sets, file handling or exception handling are used in the programs.

## Repository structure

```text
Python-Activity-Based-Learning/
├── README.md
├── Python_Activity_10_Case_Studies.pdf
└── programs/
    ├── problem_01.py  # Progressive Electricity Billing
    ├── problem_02.py  # Scholarship Eligibility Checker
    ├── problem_03.py  # Attendance Recovery Calculator
    ├── problem_04.py  # ATM Transaction Simulation
    ├── problem_05.py  # Repeated Word Counter
    ├── problem_06.py  # Shopping Basket Budget Check
    ├── problem_07.py  # Student Marks Matrix Analysis
    ├── problem_08.py  # Symmetric Number Pattern
    ├── problem_09.py  # Tuple-Based Product Catalogue Audit
    ├── problem_10.py  # Bus Passenger Capacity Tracker
```

## Selected case studies

1. Progressive Electricity Billing
2. Scholarship Eligibility Checker
3. Attendance Recovery Calculator
4. ATM Transaction Simulation
5. Repeated Word Counter
6. Shopping Basket Budget Check
7. Student Marks Matrix Analysis
8. Symmetric Number Pattern
9. Tuple-Based Product Catalogue Audit
10. Bus Passenger Capacity Tracker

---

## Problem 1: Progressive Electricity Billing

### 1. Problem Statement
Write a Python program to calculate a household electricity bill from units consumed. Apply progressive slabs: first 100 units at ₹2/unit, next 100 at ₹3/unit, next 100 at ₹5/unit, and units above 300 at ₹7/unit. Add a fixed charge of ₹75. Reject negative consumption.

### 2. Objective
Practice numeric variables, input/output, arithmetic operators, conditions and a multi-branch decision.

### 3. Assumptions
Units consumed are a non-negative whole number. Slab rates are applied progressively, not to the entire consumption. Fixed charge is ₹75.

### 4. Flowchart

```mermaid
digraph G {rankdir=TB; node [fontname="Arial", fontsize=10]; start [shape=oval,label="START"]; inp [shape=parallelogram,label="Input units"]; d [shape=diamond,label="Units < 0?"]; bad [shape=parallelogram,label="Display invalid input"]; p [shape=box,label="Calculate progressive slab charge\nAdd fixed charge ₹75"]; out [shape=parallelogram,label="Display energy charge and total"]; end [shape=oval,label="END"]; start->inp->d; d->bad[label="Yes"]; bad->end; d->p[label="No"]; p->out->end; }
```

### 5. Algorithm
1. Start.
2. Read units consumed.
3. If units are negative, display an invalid input message and stop.
4. Calculate the energy charge progressively across the four slabs.
5. Add the fixed charge of ₹75.
6. Display the energy charge and total bill.
7. Stop.

### 6. Pseudocode

```text
BEGIN
  READ units
  IF units < 0 THEN
    DISPLAY invalid input
  ELSE
    CALCULATE slab charges progressively
    total = energy charge + 75
    DISPLAY energy charge, total
  END IF
END
```

### 7. Working Python Code

```python
units = int(input("Enter units consumed: "))
if units < 0:
    print("Invalid input: units cannot be negative.")
else:
    energy_charge = 0
    if units <= 100:
        energy_charge = units * 2
    else:
        energy_charge = 100 * 2
        if units <= 200:
            energy_charge += (units - 100) * 3
        else:
            energy_charge += 100 * 3
            if units <= 300:
                energy_charge += (units - 200) * 5
            else:
                energy_charge += 100 * 5
                energy_charge += (units - 300) * 7
    total_bill = energy_charge + 75
    print("Energy charge: ₹", energy_charge)
    print("Total bill: ₹", total_bill)
```

### 8. Test Cases

| Test | Input | Actual console output |
|---|---|---|
| 1 | `80` | Enter units consumed: Energy charge: ₹ 160<br>Total bill: ₹ 235 |
| 2 | `250` | Enter units consumed: Energy charge: ₹ 750<br>Total bill: ₹ 825 |
| 3 | `350` | Enter units consumed: Energy charge: ₹ 1350<br>Total bill: ₹ 1425 |
| 4 | `-5` | Enter units consumed: Invalid input: units cannot be negative. |

### 9. Output screenshots / console transcripts

The terminal transcript above is the verified console output for the supplied input. For actual screenshot images, run the program in a terminal or IDE and capture the screen. This document does not claim to include operating-system screenshots.

### 10. Conclusion
The program calculates a progressive electricity bill and validates consumption using conditional statements and arithmetic operations.

---

## Problem 2: Scholarship Eligibility Checker

### 1. Problem Statement
Create a program that evaluates a student's scholarship eligibility using aggregate percentage, attendance and annual family income. A student is eligible only if percentage is at least 85, attendance is at least 75%, and annual family income is not more than ₹2,50,000. Display all three values and the eligibility result.

### 2. Objective
Use input variables, comparisons, logical operators and conditional statements.

### 3. Assumptions
Percentage is between 0 and 100, attendance is between 0 and 100, and income is non-negative. The eligibility conditions are inclusive at their thresholds.

### 4. Flowchart

```mermaid
digraph G {rankdir=TB; node [fontname="Arial", fontsize=10]; start [shape=oval,label="START"]; inp [shape=parallelogram,label="Input percentage, attendance, income"]; d [shape=diamond,label="All 3 conditions met?"]; y [shape=parallelogram,label="Display Eligible"]; n [shape=parallelogram,label="Display Not eligible"]; end [shape=oval,label="END"]; start->inp->d; d->y[label="Yes"]; d->n[label="No"]; y->end; n->end; }
```

### 5. Algorithm
1. Start.
2. Read percentage, attendance and annual income.
3. Check whether all three eligibility conditions are satisfied.
4. If all are satisfied, display Eligible; otherwise display Not eligible.
5. Stop.

### 6. Pseudocode

```text
BEGIN
 READ percentage, attendance, income
 IF percentage >= 85 AND attendance >= 75 AND income <= 250000 THEN
   DISPLAY Eligible
 ELSE
   DISPLAY Not eligible
 END IF
END
```

### 7. Working Python Code

```python
percentage = float(input("Enter aggregate percentage: "))
attendance = float(input("Enter attendance percentage: "))
income = float(input("Enter annual family income (₹): "))
if percentage >= 85 and attendance >= 75 and income <= 250000:
    print("Scholarship status: Eligible")
else:
    print("Scholarship status: Not eligible")
```

### 8. Test Cases

| Test | Input | Actual console output |
|---|---|---|
| 1 | `90 / 80 / 200000` | Enter aggregate percentage: Enter attendance percentage: Enter annual family income (₹): Scholarship status: Eligible |
| 2 | `85 / 75 / 250000` | Enter aggregate percentage: Enter attendance percentage: Enter annual family income (₹): Scholarship status: Eligible |
| 3 | `84 / 90 / 200000` | Enter aggregate percentage: Enter attendance percentage: Enter annual family income (₹): Scholarship status: Not eligible |
| 4 | `90 / 70 / 200000` | Enter aggregate percentage: Enter attendance percentage: Enter annual family income (₹): Scholarship status: Not eligible |

### 9. Output screenshots / console transcripts

The terminal transcript above is the verified console output for the supplied input. For actual screenshot images, run the program in a terminal or IDE and capture the screen. This document does not claim to include operating-system screenshots.

### 10. Conclusion
The checker applies multiple eligibility rules simultaneously with comparison and logical operators.

---

## Problem 3: Attendance Recovery Calculator

### 1. Problem Statement
A student has attended a certain number of classes out of the classes conducted so far. Write a program to determine the minimum number of consecutive future classes the student must attend to reach a target attendance percentage of 75%.

### 2. Objective
Apply arithmetic, variables and a while loop to solve an iterative threshold problem.

### 3. Assumptions
Attended classes and total classes are non-negative integers, with total classes greater than zero and attended classes not greater than total classes. The student attends every future class counted.

### 4. Flowchart

```mermaid
digraph G {rankdir=TB; node [fontname="Arial", fontsize=10]; start [shape=oval,label="START"]; inp [shape=parallelogram,label="Input attended, conducted"]; d0 [shape=diamond,label="Valid counts?"]; bad [shape=parallelogram,label="Display invalid input"]; init [shape=box,label="future = 0"]; d [shape=diamond,label="Attendance after future\nclasses >= 75%?"]; inc [shape=box,label="future = future + 1"]; out [shape=parallelogram,label="Display future classes"]; end [shape=oval,label="END"]; start->inp->d0; d0->bad[label="No"]; bad->end; d0->init[label="Yes"]; init->d; d->out[label="Yes"]; d->inc[label="No"]; inc->d; out->end; }
```

### 5. Algorithm
1. Start.
2. Read attended and conducted classes.
3. Validate that values are sensible.
4. Set future classes to zero.
5. While the attendance percentage after future classes is below 75%, increment future classes and total classes.
6. Display the required future classes.
7. Stop.

### 6. Pseudocode

```text
BEGIN
 READ attended, conducted
 IF conducted <= 0 OR attended < 0 OR attended > conducted THEN DISPLAY invalid
 ELSE
   future = 0
   WHILE (attended + future)/(conducted + future) < 0.75
     future = future + 1
   END WHILE
   DISPLAY future
 END IF
END
```

### 7. Working Python Code

```python
attended = int(input("Classes attended: "))
conducted = int(input("Total classes conducted: "))
if conducted <= 0 or attended < 0 or attended > conducted:
    print("Invalid attendance data.")
else:
    future = 0
    while (attended + future) / (conducted + future) < 0.75:
        future += 1
    print("Consecutive classes required:", future)
```

### 8. Test Cases

| Test | Input | Actual console output |
|---|---|---|
| 1 | `60 / 100` | Classes attended: Total classes conducted: Consecutive classes required: 60 |
| 2 | `50 / 100` | Classes attended: Total classes conducted: Consecutive classes required: 100 |
| 3 | `70 / 100` | Classes attended: Total classes conducted: Consecutive classes required: 20 |
| 4 | `105 / 100` | Classes attended: Total classes conducted: Invalid attendance data. |

### 9. Output screenshots / console transcripts

The terminal transcript above is the verified console output for the supplied input. For actual screenshot images, run the program in a terminal or IDE and capture the screen. This document does not claim to include operating-system screenshots.

### 10. Conclusion
The program uses a while loop to find the smallest number of future attended classes that meets the target.

---

## Problem 4: ATM Transaction Simulation

### 1. Problem Statement
Simulate a basic ATM sequence. Begin with a balance supplied by the user and process a specified number of transactions. Each transaction is either D for deposit or W for withdrawal. Reject non-positive transaction amounts and withdrawals exceeding the available balance. Display the final balance and accepted transaction totals.

### 2. Objective
Practice loops, strings, conditionals, variables and accumulation.

### 3. Assumptions
Starting balance is non-negative. Transaction count is a non-negative integer. Transaction type is D or W (case-insensitive). Only positive amounts are accepted.

### 4. Flowchart

```mermaid
digraph G {rankdir=TB; node [fontname="Arial", fontsize=10]; start [shape=oval,label="START"]; inp [shape=parallelogram,label="Input balance and transaction count"]; init [shape=box,label="Initialize totals and counter"]; d [shape=diamond,label="More transactions?"]; tx [shape=parallelogram,label="Input type and amount"]; v [shape=diamond,label="Valid type and amount?"]; reject [shape=box,label="Reject transaction"]; dep [shape=diamond,label="Deposit (D)?"]; w [shape=diamond,label="Withdrawal <= balance?"]; add [shape=box,label="Add to balance and deposit total"]; sub [shape=box,label="Subtract and add to withdrawal total"]; rejectw [shape=box,label="Reject: insufficient balance"]; inc [shape=box,label="Increment counter"]; out [shape=parallelogram,label="Display balance and totals"]; end [shape=oval,label="END"]; start->inp->init->d; d->out[label="No"]; d->tx[label="Yes"]; tx->v; v->reject[label="No"]; reject->inc; v->dep[label="Yes"]; dep->add[label="Yes"]; dep->w[label="No"]; w->sub[label="Yes"]; w->rejectw[label="No"]; rejectw->inc; add->inc; sub->inc; inc->d; out->end; }
```

### 5. Algorithm
1. Start.
2. Read starting balance and number of transactions.
3. For each transaction, read type and amount.
4. Reject invalid type or non-positive amount.
5. For a deposit, add amount to balance and deposit total.
6. For a withdrawal, subtract only if amount does not exceed balance; otherwise reject.
7. After all transactions, display balance and accepted deposit/withdrawal totals.
8. Stop.

### 6. Pseudocode

```text
BEGIN
 READ balance, transaction_count
 deposits = 0; withdrawals = 0
 FOR each transaction
  READ type, amount
  IF amount <= 0 OR type invalid THEN reject
  ELSE IF type = D THEN update balance and deposits
  ELSE IF amount <= balance THEN update balance and withdrawals
  ELSE reject insufficient balance
 END FOR
 DISPLAY balance, deposits, withdrawals
END
```

### 7. Working Python Code

```python
balance = float(input("Opening balance: "))
count = int(input("Number of transactions: "))
deposits = 0
withdrawals = 0
for i in range(count):
    transaction_type = input("Transaction type (D/W): ").upper()
    amount = float(input("Amount: "))
    if amount <= 0 or transaction_type not in ("D", "W"):
        print("Rejected: invalid transaction.")
    elif transaction_type == "D":
        balance += amount
        deposits += amount
        print("Deposit accepted.")
    elif amount <= balance:
        balance -= amount
        withdrawals += amount
        print("Withdrawal accepted.")
    else:
        print("Rejected: insufficient balance.")
print("Final balance: ₹", round(balance, 2))
print("Accepted deposits: ₹", round(deposits, 2))
print("Accepted withdrawals: ₹", round(withdrawals, 2))
```

### 8. Test Cases

| Test | Input | Actual console output |
|---|---|---|
| 1 | `1000 / 3 / D / 500 / W / 300 / W / 1500` | Opening balance: Number of transactions: Transaction type (D/W): Amount: Deposit accepted.<br>Transaction type (D/W): Amount: Withdrawal accepted.<br>Transaction type (D/W): Amount: Rejected: insufficient balance.<br>Final balance: ₹ 1200.0<br>Accepted deposits: ₹ 500.0<br>Accepted withdrawals: ₹ 300.0 |
| 2 | `0 / 1 / W / 10` | Opening balance: Number of transactions: Transaction type (D/W): Amount: Rejected: insufficient balance.<br>Final balance: ₹ 0.0<br>Accepted deposits: ₹ 0<br>Accepted withdrawals: ₹ 0 |
| 3 | `200 / 1 / X / 10` | Opening balance: Number of transactions: Transaction type (D/W): Amount: Rejected: invalid transaction.<br>Final balance: ₹ 200.0<br>Accepted deposits: ₹ 0<br>Accepted withdrawals: ₹ 0 |

### 9. Output screenshots / console transcripts

The terminal transcript above is the verified console output for the supplied input. For actual screenshot images, run the program in a terminal or IDE and capture the screen. This document does not claim to include operating-system screenshots.

### 10. Conclusion
The simulation maintains a running balance and transaction totals while validating transactions in a loop.

---

## Problem 5: Repeated Word Counter

### 1. Problem Statement
Write a program that accepts a sentence and a target word, converts both to lowercase, and counts how many times the target word appears as a space-separated word in the sentence. Do not use dictionaries or sets.

### 2. Objective
Demonstrate string methods, string normalization, loops and counting through a simple list.

### 3. Assumptions
The sentence and target word are entered as text. Punctuation attached to words is treated as part of the word; input should use space-separated words for matching.

### 4. Flowchart

```mermaid
digraph G {rankdir=TB; node [fontname="Arial", fontsize=10]; start [shape=oval,label="START"]; inp [shape=parallelogram,label="Input sentence and target"]; p [shape=box,label="Lowercase and split sentence\ncount = 0; index = 0"]; d [shape=diamond,label="More words?"]; match [shape=diamond,label="Word equals target?"]; inc [shape=box,label="count = count + 1"]; next [shape=box,label="Advance index"]; out [shape=parallelogram,label="Display count"]; end [shape=oval,label="END"]; start->inp->p->d; d->out[label="No"]; d->match[label="Yes"]; match->inc[label="Yes"]; match->next[label="No"]; inc->next; next->d; out->end; }
```

### 5. Algorithm
1. Start.
2. Read a sentence and target word.
3. Convert both inputs to lowercase.
4. Split the sentence into a list of words.
5. Initialize count to zero.
6. Traverse the list; increment count when a word equals the target.
7. Display count.
8. Stop.

### 6. Pseudocode

```text
BEGIN
 READ sentence, target
 sentence = lowercase(sentence)
 target = lowercase(target)
 words = split sentence
 count = 0
 FOR each word in words
  IF word = target THEN count = count + 1
 END FOR
 DISPLAY count
END
```

### 7. Working Python Code

```python
sentence = input("Enter a sentence: ").lower()
target = input("Enter the word to count: ").lower()
words = sentence.split()
count = 0
for word in words:
    if word == target:
        count += 1
print("Occurrences:", count)
```

### 8. Test Cases

| Test | Input | Actual console output |
|---|---|---|
| 1 | `Python is fun and Python is useful / python` | Enter a sentence: Enter the word to count: Occurrences: 2 |
| 2 | `hello hello hello / hello` | Enter a sentence: Enter the word to count: Occurrences: 3 |
| 3 | `one two three / four` | Enter a sentence: Enter the word to count: Occurrences: 0 |

### 9. Output screenshots / console transcripts

The terminal transcript above is the verified console output for the supplied input. For actual screenshot images, run the program in a terminal or IDE and capture the screen. This document does not claim to include operating-system screenshots.

### 10. Conclusion
The program uses string operations and a loop to count exact space-separated word matches without advanced data structures.

---

## Problem 6: Shopping Basket Budget Check

### 1. Problem Statement
Enter the prices of five products into a list. Calculate the basket total. If the total exceeds the budget of ₹2,000, display the amount over budget; otherwise display the remaining budget. Also display the highest-priced product value.

### 2. Objective
Use lists, loops, accumulation, comparisons and basic list operations.

### 3. Assumptions
Exactly five product prices are entered as non-negative numbers. Budget is fixed at ₹2,000.

### 4. Flowchart

```mermaid
digraph G {rankdir=TB; node [fontname="Arial", fontsize=10]; start [shape=oval,label="START"]; inp [shape=parallelogram,label="Input 5 prices into list"]; p [shape=box,label="Initialize total and highest\nTraverse list and update values"]; d [shape=diamond,label="Total > ₹2000?"]; over [shape=parallelogram,label="Display amount over budget"]; under [shape=parallelogram,label="Display remaining budget"]; out [shape=parallelogram,label="Display total and highest price"]; end [shape=oval,label="END"]; start->inp->p->d; d->over[label="Yes"]; d->under[label="No"]; over->out; under->out; out->end; }
```

### 5. Algorithm
1. Start.
2. Read five prices and store them in a list.
3. Calculate the total using a loop.
4. Find the highest price using a loop.
5. Compare total with budget ₹2,000.
6. Display total, highest price and budget status.
7. Stop.

### 6. Pseudocode

```text
BEGIN
 prices = empty list
 REPEAT 5 times: READ price; append price
 total = 0; highest = first price
 FOR each price
  total = total + price
  IF price > highest THEN highest = price
 END FOR
 IF total > 2000 DISPLAY over-budget amount
 ELSE DISPLAY remaining budget
 DISPLAY total and highest
END
```

### 7. Working Python Code

```python
prices = []
for i in range(5):
    price = float(input("Enter product price: ₹"))
    prices.append(price)
total = 0
highest = prices[0]
for price in prices:
    total += price
    if price > highest:
        highest = price
budget = 2000
print("Basket total: ₹", round(total, 2))
print("Highest product price: ₹", round(highest, 2))
if total > budget:
    print("Over budget by: ₹", round(total - budget, 2))
else:
    print("Budget remaining: ₹", round(budget - total, 2))
```

### 8. Test Cases

| Test | Input | Actual console output |
|---|---|---|
| 1 | `300 / 250 / 400 / 150 / 200` | Enter product price: ₹Enter product price: ₹Enter product price: ₹Enter product price: ₹Enter product price: ₹Basket total: ₹ 1300.0<br>Highest product price: ₹ 400.0<br>Budget remaining: ₹ 700.0 |
| 2 | `500 / 500 / 500 / 500 / 500` | Enter product price: ₹Enter product price: ₹Enter product price: ₹Enter product price: ₹Enter product price: ₹Basket total: ₹ 2500.0<br>Highest product price: ₹ 500.0<br>Over budget by: ₹ 500.0 |
| 3 | `100 / 200 / 300 / 400 / 500` | Enter product price: ₹Enter product price: ₹Enter product price: ₹Enter product price: ₹Enter product price: ₹Basket total: ₹ 1500.0<br>Highest product price: ₹ 500.0<br>Budget remaining: ₹ 500.0 |

### 9. Output screenshots / console transcripts

The terminal transcript above is the verified console output for the supplied input. For actual screenshot images, run the program in a terminal or IDE and capture the screen. This document does not claim to include operating-system screenshots.

### 10. Conclusion
The program stores prices in a list, traverses it to calculate totals and maximum value, and compares the result against a budget.

---

## Problem 7: Student Marks Matrix Analysis

### 1. Problem Statement
Store marks of three students in three subjects using a nested list (3 × 3 matrix). Calculate each student's total and average, and the average mark for each subject. Identify the student with the highest total.

### 2. Objective
Practice nested lists, nested loops, row-wise and column-wise calculations, and list indexing.

### 3. Assumptions
Exactly three students and three subjects are represented. Marks are numeric and range from 0 to 100. If totals tie, the first student is reported as top performer.

### 4. Flowchart

```mermaid
digraph G {rankdir=TB; node [fontname="Arial", fontsize=10]; start [shape=oval,label="START"]; inp [shape=parallelogram,label="Input 3×3 marks matrix"]; row [shape=box,label="Loop through rows:\ncalculate student totals and averages"]; col [shape=box,label="Loop through columns:\ncalculate subject averages"]; p [shape=box,label="Find student with highest total"]; out [shape=parallelogram,label="Display student and subject summaries"]; end [shape=oval,label="END"]; start->inp->row->col->p->out->end; }
```

### 5. Algorithm
1. Start.
2. Read nine marks into a nested list.
3. For each row, calculate total and average.
4. Calculate each subject total by traversing the columns.
5. Identify the row with the greatest total.
6. Display student totals, averages, subject averages and top student.
7. Stop.

### 6. Pseudocode

```text
BEGIN
 READ 3x3 marks matrix
 FOR each student row
  calculate row total and average
 END FOR
 FOR each subject column
  sum marks for that column; calculate average
 END FOR
 find greatest student total
 DISPLAY summaries and top student
END
```

### 7. Working Python Code

```python
marks = []
for i in range(3):
    row = []
    for j in range(3):
        value = float(input("Enter mark: "))
        row.append(value)
    marks.append(row)
student_totals = []
for row in marks:
    total = 0
    for mark in row:
        total += mark
    student_totals.append(total)
    print("Student total:", total, "Average:", round(total / 3, 2))
subject_averages = []
for j in range(3):
    subject_total = 0
    for i in range(3):
        subject_total += marks[i][j]
    subject_averages.append(subject_total / 3)
print("Subject averages:", [round(value, 2) for value in subject_averages])
top_index = 0
for i in range(1, 3):
    if student_totals[i] > student_totals[top_index]:
        top_index = i
print("Top student: Student", top_index + 1, "with total", student_totals[top_index])
```

### 8. Test Cases

| Test | Input | Actual console output |
|---|---|---|
| 1 | `90 / 80 / 70 / 60 / 70 / 80 / 100 / 90 / 80` | Enter mark: Enter mark: Enter mark: Enter mark: Enter mark: Enter mark: Enter mark: Enter mark: Enter mark: Student total: 240.0 Average: 80.0<br>Student total: 210.0 Average: 70.0<br>Student total: 270.0 Average: 90.0<br>Subject averages: [83.33, 80.0, 76.67]<br>Top student: Student 3 with total 270.0 |
| 2 | `0 / 0 / 0 / 100 / 100 / 100 / 50 / 50 / 50` | Enter mark: Enter mark: Enter mark: Enter mark: Enter mark: Enter mark: Enter mark: Enter mark: Enter mark: Student total: 0.0 Average: 0.0<br>Student total: 300.0 Average: 100.0<br>Student total: 150.0 Average: 50.0<br>Subject averages: [50.0, 50.0, 50.0]<br>Top student: Student 2 with total 300.0 |

### 9. Output screenshots / console transcripts

The terminal transcript above is the verified console output for the supplied input. For actual screenshot images, run the program in a terminal or IDE and capture the screen. This document does not claim to include operating-system screenshots.

### 10. Conclusion
Nested lists and nested loops are used to analyze student-wise and subject-wise marks and find the highest total.

---

## Problem 8: Symmetric Number Pattern

### 1. Problem Statement
Write a program to print a centered numeric pyramid for a positive height n. Each row i (starting from 1) prints the numbers 1 through i in increasing order followed by i−1 through 1 in decreasing order, with leading spaces to center the row.

### 2. Objective
Demonstrate nested loops, range, pattern generation and input validation.

### 3. Assumptions
Height is a positive integer from 1 to 9 so the pattern remains compact and readable.

### 4. Flowchart

```mermaid
digraph G {rankdir=TB; node [fontname="Arial", fontsize=10]; start [shape=oval,label="START"]; inp [shape=parallelogram,label="Input height n"]; d [shape=diamond,label="1 <= n <= 9?"]; bad [shape=parallelogram,label="Display invalid height"]; init [shape=box,label="Set row i = 1"]; row [shape=diamond,label="i <= n?"]; spaces [shape=box,label="Print leading spaces"]; asc [shape=box,label="Print 1 to i"]; desc [shape=box,label="Print i-1 down to 1\nMove to next line; i = i + 1"]; out [shape=parallelogram,label="Pattern complete"]; end [shape=oval,label="END"]; start->inp->d; d->bad[label="No"]; bad->end; d->init[label="Yes"]; init->row; row->out[label="No"]; row->spaces[label="Yes"]; spaces->asc->desc->row; out->end; }
```

### 5. Algorithm
1. Start.
2. Read height n.
3. If n is outside 1 to 9, display invalid input.
4. For each row i from 1 to n, print n-i leading spaces.
5. Print numbers from 1 to i.
6. Print numbers from i-1 down to 1.
7. Move to the next line.
8. Stop.

### 6. Pseudocode

```text
BEGIN
 READ n
 IF n < 1 OR n > 9 THEN DISPLAY invalid
 ELSE
  FOR i = 1 TO n
   PRINT n-i spaces
   FOR j = 1 TO i PRINT j
   FOR j = i-1 DOWNTO 1 PRINT j
   NEWLINE
  END FOR
 END IF
END
```

### 7. Working Python Code

```python
n = int(input("Enter pattern height (1-9): "))
if n < 1 or n > 9:
    print("Invalid height.")
else:
    for i in range(1, n + 1):
        print(" " * (n - i), end="")
        for j in range(1, i + 1):
            print(j, end="")
        for j in range(i - 1, 0, -1):
            print(j, end="")
        print()
```

### 8. Test Cases

| Test | Input | Actual console output |
|---|---|---|
| 1 | `4` | Enter pattern height (1-9):    1<br>  121<br> 12321<br>1234321 |
| 2 | `1` | Enter pattern height (1-9): 1 |
| 3 | `0` | Enter pattern height (1-9): Invalid height. |

### 9. Output screenshots / console transcripts

The terminal transcript above is the verified console output for the supplied input. For actual screenshot images, run the program in a terminal or IDE and capture the screen. This document does not claim to include operating-system screenshots.

### 10. Conclusion
Nested loops generate a centered symmetric numeric pattern and a condition validates the requested height.

---

## Problem 9: Tuple-Based Product Catalogue Audit

### 1. Problem Statement
Use a list of tuples where each tuple stores product name, price and stock quantity. Audit three records: calculate each inventory value (price × quantity), flag products with stock below five, and calculate the combined inventory value.

### 2. Objective
Demonstrate tuples, tuple unpacking, list traversal and arithmetic.

### 3. Assumptions
The program uses three sample product tuples entered by the user. Product names are strings; prices and quantities are non-negative numbers.

### 4. Flowchart

```mermaid
digraph G {rankdir=TB; node [fontname="Arial", fontsize=10]; start [shape=oval,label="START"]; inp [shape=parallelogram,label="Input 3 product records\n(name, price, quantity)"]; init [shape=box,label="combined = 0; index = 0"]; d [shape=diamond,label="More records?"]; p [shape=box,label="Unpack tuple\nvalue = price × quantity\nadd to combined"]; low [shape=diamond,label="Quantity < 5?"]; flag [shape=parallelogram,label="Display reorder warning"]; next [shape=box,label="Advance record"]; out [shape=parallelogram,label="Display combined inventory value"]; end [shape=oval,label="END"]; start->inp->init->d; d->out[label="No"]; d->p[label="Yes"]; p->low; low->flag[label="Yes"]; low->next[label="No"]; flag->next; next->d; out->end; }
```

### 5. Algorithm
1. Start.
2. Read details for three products and create tuples in a list.
3. Initialize combined inventory value to zero.
4. Unpack each tuple into name, price and quantity.
5. Calculate inventory value and add it to the combined total.
6. If stock is below five, flag the product for replenishment.
7. Display each value and the combined total.
8. Stop.

### 6. Pseudocode

```text
BEGIN
 products = empty list
 REPEAT 3 times READ name, price, quantity; append tuple
 combined = 0
 FOR each tuple (name, price, quantity)
  value = price * quantity
  combined = combined + value
  IF quantity < 5 DISPLAY reorder flag
 END FOR
 DISPLAY combined value
END
```

### 7. Working Python Code

```python
products = []
for i in range(3):
    name = input("Product name: ")
    price = float(input("Price: ₹"))
    quantity = int(input("Stock quantity: "))
    products.append((name, price, quantity))
combined_value = 0
for product in products:
    name, price, quantity = product
    value = price * quantity
    combined_value += value
    print(name, "- Inventory value: ₹", round(value, 2))
    if quantity < 5:
        print("Reorder required for", name)
print("Combined inventory value: ₹", round(combined_value, 2))
```

### 8. Test Cases

| Test | Input | Actual console output |
|---|---|---|
| 1 | `Pen / 10 / 10 / Notebook / 50 / 3 / Bag / 500 / 2` | Product name: Price: ₹Stock quantity: Product name: Price: ₹Stock quantity: Product name: Price: ₹Stock quantity: Pen - Inventory value: ₹ 100.0<br>Notebook - Inventory value: ₹ 150.0<br>Reorder required for Notebook<br>Bag - Inventory value: ₹ 1000.0<br>Reorder required for Bag<br>Combined inventory value: ₹ 1250.0 |
| 2 | `A / 0 / 0 / B / 20 / 5 / C / 10 / 1` | Product name: Price: ₹Stock quantity: Product name: Price: ₹Stock quantity: Product name: Price: ₹Stock quantity: A - Inventory value: ₹ 0.0<br>Reorder required for A<br>B - Inventory value: ₹ 100.0<br>C - Inventory value: ₹ 10.0<br>Reorder required for C<br>Combined inventory value: ₹ 110.0 |

### 9. Output screenshots / console transcripts

The terminal transcript above is the verified console output for the supplied input. For actual screenshot images, run the program in a terminal or IDE and capture the screen. This document does not claim to include operating-system screenshots.

### 10. Conclusion
The catalogue uses tuples for grouped product data, unpacking for readability, and a list to aggregate inventory values.

---

## Problem 10: Bus Passenger Capacity Tracker

### 1. Problem Statement
Track passengers on a bus over four stops. Start with zero passengers. At each stop, read the number boarding and alighting, update the passenger count, and report any invalid stop where alighting exceeds the current passenger count or where the bus exceeds capacity 40. Display passenger count after each valid stop.

### 2. Objective
Use a loop, list storage, conditional checks and accumulation to simulate changing passenger occupancy.

### 3. Assumptions
Four stops are processed. Boarding and alighting counts are non-negative integers. Capacity is 40. If a stop input is invalid, the program reports it and leaves passenger count unchanged for that stop.

### 4. Flowchart

```mermaid
digraph G {rankdir=TB; node [fontname="Arial", fontsize=10]; start [shape=oval,label="START"]; init [shape=box,label="passengers = 0; capacity = 40"]; loop [shape=diamond,label="Four stops complete?"]; inp [shape=parallelogram,label="Input boarding and alighting"]; v [shape=diamond,label="Counts valid and alighting <= passengers?"]; reject [shape=box,label="Reject; retain passenger count"]; calc [shape=box,label="updated = passengers + boarding - alighting"]; cap [shape=diamond,label="updated <= capacity?"]; rej2 [shape=box,label="Reject; retain count"]; accept [shape=box,label="Set passengers = updated"]; out [shape=parallelogram,label="Display count for stop"]; inc [shape=box,label="Advance stop"]; final [shape=parallelogram,label="Display final count"]; end [shape=oval,label="END"]; start->init->loop; loop->final[label="Yes"]; loop->inp[label="No"]; inp->v; v->reject[label="No"]; reject->inc; v->calc[label="Yes"]; calc->cap; cap->rej2[label="No"]; rej2->inc; cap->accept[label="Yes"]; accept->out->inc; inc->loop; final->end; }
```

### 5. Algorithm
1. Start.
2. Set passengers to zero and capacity to 40.
3. Repeat for four stops: read boarding and alighting.
4. If either is negative or alighting exceeds current passengers, reject the stop.
5. Otherwise calculate updated passenger count.
6. If updated count exceeds capacity, reject and retain previous count.
7. Else accept and update passenger count.
8. Display count after each stop and final count.
9. Stop.

### 6. Pseudocode

```text
BEGIN
 passengers = 0; capacity = 40
 FOR stop = 1 TO 4
  READ boarding, alighting
  IF invalid counts OR alighting > passengers THEN reject
  ELSE
   updated = passengers + boarding - alighting
   IF updated > capacity THEN reject
   ELSE passengers = updated; DISPLAY passengers
  END IF
 END FOR
 DISPLAY final passengers
END
```

### 7. Working Python Code

```python
passengers = 0
capacity = 40
for stop in range(1, 5):
    print("Stop", stop)
    boarding = int(input("Boarding: "))
    alighting = int(input("Alighting: "))
    if boarding < 0 or alighting < 0 or alighting > passengers:
        print("Invalid stop data; passenger count unchanged.")
    else:
        updated = passengers + boarding - alighting
        if updated > capacity:
            print("Capacity exceeded; passenger count unchanged.")
        else:
            passengers = updated
            print("Passengers after stop:", passengers)
print("Final passenger count:", passengers)
```

### 8. Test Cases

| Test | Input | Actual console output |
|---|---|---|
| 1 | `10 / 0 / 5 / 3 / 20 / 10 / 2 / 5` | Stop 1<br>Boarding: Alighting: Passengers after stop: 10<br>Stop 2<br>Boarding: Alighting: Passengers after stop: 12<br>Stop 3<br>Boarding: Alighting: Passengers after stop: 22<br>Stop 4<br>Boarding: Alighting: Passengers after stop: 19<br>Final passenger count: 19 |
| 2 | `45 / 0 / 0 / 0 / 0 / 0 / 0 / 0` | Stop 1<br>Boarding: Alighting: Capacity exceeded; passenger count unchanged.<br>Stop 2<br>Boarding: Alighting: Passengers after stop: 0<br>Stop 3<br>Boarding: Alighting: Passengers after stop: 0<br>Stop 4<br>Boarding: Alighting: Passengers after stop: 0<br>Final passenger count: 0 |

### 9. Output screenshots / console transcripts

The terminal transcript above is the verified console output for the supplied input. For actual screenshot images, run the program in a terminal or IDE and capture the screen. This document does not claim to include operating-system screenshots.

### 10. Conclusion
The simulation demonstrates sequential state updates, loop-based processing and validation of capacity constraints.

---

## Run the programs

Run any one of the independent programs with Python 3:

```bash
python programs/problem_01.py
```

Replace the filename with the program number you want to run.
