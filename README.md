# 🎯 Number Coach

**Course:** ITAI 2376 – Interactive Learning Companion  
**Project Type:** Individual Project  
**Author:** Khadijah Patience

---

## Project Overview

Number Coach is a command-driven arithmetic learning companion designed to help students practice and improve their math skills. The application generates arithmetic exercises, provides hints, evaluates answers, tracks learner progress, and adapts difficulty levels based on performance.

The tutor operates entirely offline using Python and local storage, making it a lightweight and accessible educational tool.

---

## Features

### Interactive Math Practice
- Addition practice
- Subtraction practice
- Multiplication practice
- Instant answer evaluation

### Adaptive Learning
- Tracks learner performance
- Adjusts difficulty levels automatically
- Rewards mastery before advancing

### Progress Tracking
- Saves learner progress locally
- Maintains separate profiles for multiple learners
- Recovers gracefully from profile errors

### Hint System
- Topic-specific hints stored in SQLite
- Parameterized database lookups
- Generic fallback hints when needed

### Command-Based Interface
Supports the following commands:

```text
practice addition
practice subtraction
practice multiplication
hint
next
progress
help
quit
```

---

## Technologies Used

- Python 3.10+
- SQLite
- Python Decimal Library
- Unittest Framework

No external packages, API keys, cloud services, or GPU resources are required.

---

## Running Locally

Open a terminal in the project directory and run:

```bash
python coach.py --seed 7 --profile progress.json
```

To run the test suite:

```bash
python -m unittest -v
```

### Example Commands

```text
practice addition
practice multiplication
hint
progress
quit
```

Enter an integer answer when prompted.

For a different exercise sequence each session, omit the seed parameter.

---

## Running in Google Colab

Upload the project files to Google Colab and run:

```python
!python -m unittest -v
```

To start an interactive tutor session:

```python
from pathlib import Path
from random import Random
from coach import Coach

tutor = Coach(Path("progress.json"), Random(7))
print(tutor.respond("practice addition"))
```

Continue interacting with the tutor:

```python
print(tutor.respond("hint"))
print(tutor.respond("progress"))
print(tutor.respond("practice multiplication"))
```

> Note: Colab storage is temporary. Download your `progress.json` file if you want to save your progress between sessions.

---

## System Design

Number Coach follows a local-first architecture.

### Command Planner
- Validates user input
- Normalizes commands
- Routes requests to the appropriate action

### Arithmetic Engine
- Generates arithmetic exercises
- Uses trusted operands
- Calculates answers using Python's Decimal library

### Hint System
- Stores hints in SQLite
- Retrieves hints using parameterized queries
- Falls back to generic hints when necessary

### Progress Manager
- Stores learner progress in a local profile
- Recovers from profile read errors
- Preserves session progress if saving fails

---

## Adaptive Learning Policy

Each arithmetic topic contains three difficulty levels.

### Scoring Rules

| Outcome | Score |
|----------|----------|
| Correct answer without a hint | +1 |
| Correct answer after using a hint | 0 |
| Incorrect answer | -1 |

Scores are limited to:

```text
[-2, +2]
```

### Advancement Logic

- Practice continues at the first level below +2.
- Once all levels reach +2, the learner remains at the highest level.
- Incorrect answers lower scores and may require additional practice.

This approach encourages mastery before progression.

---

## Reliability and Safety

Number Coach is designed to handle errors gracefully.

### Built-In Protections

- Recovers from unreadable progress files
- Preserves in-session scores during save failures
- Uses parameterized SQL queries
- Provides fallback hints if database retrieval fails
- Allows learners to retry unanswered questions

### Security Design

User input is never:

- Sent to a shell
- Sent to a network service
- Executed as code
- Inserted directly into SQL statements

All processing occurs locally on the user's device.

---

## Repository Structure

```text
Number-Coach
│
├── README.md
├── coach.py
├── planner.py
├── calculator.py
├── progress.py
├── hints.db
├── requirements.txt
│
└── tests
    └── test_coach.py
```

---

## Learning Outcomes

This project demonstrates:

- Interactive Learning Companion Design
- Adaptive Learning Systems
- Educational Software Development
- Python Programming
- SQLite Database Integration
- Input Validation
- Error Handling
- Local Data Persistence
- Software Testing

---

## Author

**Khadijah Patience**  
Applied Artificial Intelligence Student  
Houston Community College

**Course:** ITAI 2376 – Interactive Learning Companion
