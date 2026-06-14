# Homework 1 — Shell Scripting Basics

**Course:** CSE 374: Intermediate Programming Concepts and Tools  
**Institution:** University of Washington  
**Term:** Fall 2020

---

## Overview

This assignment introduces POSIX shell scripting through two command-line utilities built with standard Unix tools (`grep`, `cut`, `sort`).

### `sortpeople.sh` — Last-Name Sorter

Accepts one or more files of names in `"First Last"` format, extracts the last name from each line using `cut`, and prints all last names in sorted order across all files.

```
Usage: ./sortpeople.sh file [file ...]
```

### `search.sh` — Multi-Term Word Counter

Accepts a filename and one or more search terms. For each term, it counts the number of occurrences in the file (using `grep -F -c -o`) and prints the individual counts, followed by a grand total.

```
Usage: ./search.sh filename query [query ...]
```

---

## Repository Structure

```
hw1/
├── README.md    ← you are here
└── src/         ← private submodule (source code + test data)
```

> **A note on academic integrity:** Source code is kept private to protect the integrity of UW's CSE 374 course. If you are a recruiter or collaborator and would like to review the code, please reach out directly.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| POSIX `sh` | Shell scripting |
| `grep` | Pattern matching and counting |
| `cut` | Field extraction |
| `sort` | Sorting output |
