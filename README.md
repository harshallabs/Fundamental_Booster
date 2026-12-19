# Interactive Personal Data Collector

A console-based Python application that collects personal information from the user, processes it, and displays a summary with each variable's value, data type, and memory address.

## Overview

This project demonstrates core Python fundamentals:

- `input()` and `print()` for user interaction
- Variables and data types (`str`, `int`, `float`)
- Arithmetic operators
- Type casting
- Built-in `type()` and `id()` functions
- String formatting (f-strings)

## Features

- Welcome message and program description
- Collects name, age, height, and favourite number
- Type casting of inputs (`age` → `int`, `height` → `float`, `favourite number` → `int`)
- Calculates approximate birth year from age
- Displays each variable's value, data type, and memory address
- Shows type-conversion examples (e.g., float → int)
- Friendly exit message

## Requirements

- Python 3.8 or higher

No external libraries are required.

## Installation

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

## Usage

```bash
python main.py
```

## Output
![Program Output](Output.png)


## Program Flow

1. **Welcome**: displays a greeting and a short description.
2. **Collect**: prompts for name, age, height, and favourite number.
3. **Process**: type-casts the inputs and calculates the birth year.
4. **Display**: prints the value, type, and memory address of each variable, plus type-conversion messages.
5. **Exit**: prints a thank-you message.

## Project Structure

```text
.
├── main.py
├── Output.png   
└── README.md 
```

## Assumptions

- Birth year is calculated as `current year − age` and is therefore approximate (it does not account for whether the birthday has occurred this year).
- Age and favourite number are entered as whole numbers; height is entered in meters as a decimal.
- Input is assumed to be valid; invalid input (e.g., text in place of a number) may raise a `ValueError`.
- Memory addresses are produced using `id()` and are specific to the CPython runtime.

## Author

**Harshal**

