# Algorithmic Checkpoints Project

## Author
CHELLOUF CharfEddine

---

# 📌 Overview
This repository contains multiple algorithmic solutions developed as part of programming checkpoints. The project focuses on:
- Character processing algorithms
- Array manipulation
- Nested loops
- Procedures and functions
- Orthogonality and vector operations

---

# CHECKPOINT 1: Sentence Analyzer

## Description
This algorithm reads a sentence character by character until a period (.) is reached. It calculates:
- Number of characters
- Number of words
- Number of vowels

---

## How It Works
- Reads input character by character
- Stops at '.'
- Uses counters to track:
  - length
  - words
  - vowels
- Uses a flag (`inWord`) to detect word boundaries

---

## Variables Used
- `length` → counts characters
- `words` → counts words
- `vowels` → counts vowels
- `inWord` → tracks word state

---

## Example
Input:
hello world.

Output:
- Length = 12  
- Words = 2  
- Vowels = 3  

---

# CHECKPOINT 2: Arrays & Dot Product

---

## Problem 1: Sum of Distinct Elements

### 📌 Description
Given two sets, the algorithm computes the sum of all elements that appear in only one set.

### Approach
- Use arrays to store both sets
- Compare each element using nested loops
- Add only non-common elements

### Concepts Used
- Arrays
- Nested loops
- Boolean flag (`found`)

---

## Problem 2: Dot Product & Orthogonality

### Description
This problem calculates the dot product of two vectors and checks whether they are orthogonal.

### Approach
- Use arrays to represent vectors
- Compute dot product using:
  sum(v1[i] * v2[i])
- If result = 0 → vectors are orthogonal

---

## Two Implementations

### Procedure Version
- Uses `VAR ps` (call by reference)
- Updates result inside procedure

### Function Version
- Returns dot product directly
- Used inside condition

---

## Concepts Used
- Arrays
- Nested loops
- Procedures
- Functions
- Call by reference (VAR)

---

# Features
✔ Character processing  
✔ Array manipulation  
✔ Nested loops  
✔ Procedures & functions  
✔ Clean algorithmic design  

---

