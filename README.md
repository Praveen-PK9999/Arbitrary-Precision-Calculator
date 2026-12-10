# Arbitrary Precision Calculator (APC)

## Overview

The Arbitrary Precision Calculator is a command-line application developed in C to perform arithmetic operations on large integers beyond the storage capacity of standard integer data types.

The project uses doubly linked lists to store individual digits and perform arithmetic operations dynamically.

## Features

- Addition, subtraction, multiplication and division.
- Arbitrary precision integer arithmetic.
- Positive and negative integer support.
- Doubly linked list implementation.
- Dynamic memory allocation.
- Leading zero removal.
- Command-line argument validation.
- Division by zero detection.
- Modular programming using multiple source files.
- Automated compilation using Makefile.

## Technologies and Concepts Used

- C Programming
- Data Structures and Algorithms
- Doubly Linked Lists
- Pointers
- Structures
- Dynamic Memory Allocation
- Command-Line Arguments
- Modular Programming
- GCC and Makefile

## Project Structure

| File | Description |
|---|---|
| main.c | Program entry point and operation selection |
| apc.h | Structure definitions and function declarations |
| addition.c | Addition algorithm |
| subtraction.c | Subtraction algorithm |
| multiplication.c | Multiplication algorithm |
| division.c | Integer division algorithm |
| compare.c | Comparison of large integers |
| dll_operations.c | Doubly linked list operations |
| makefile | Project compilation |

## Compilation

```bash
make
```

## Usage

```bash
./apc operand1 operator operand2
```

## Sample Execution

### Addition

```bash
./apc 123456789 + 987654321
```

```text
Result: 1111111110
```

### Subtraction

```bash
./apc 1000 - 250
```

```text
Result: 750
```

### Multiplication

```bash
./apc 123 x 45
```

```text
Result: 5535
```

### Division

```bash
./apc 1000 / 25
```

```text
Result: 40
```

### Arbitrary Precision Arithmetic

```bash
./apc 999999999999999999999999 + 1
```

```text
Result: 1000000000000000000000000
```

## Learning Outcomes

- Implementation of doubly linked lists.
- Arithmetic algorithm development.
- Efficient digit-by-digit processing.
- Pointer manipulation and memory management.
- Input validation and error handling.
- Modular software development in C.

## Limitations

- Supports integer arithmetic only.
- Maximum operand size depends on available system resources.
- Memory allocation failure handling can be further improved.

## Author

Praveen (Praveen-PK9999)
