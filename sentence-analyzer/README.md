# Sentence Analyzer Algorithm

## 1.Description
This project implements an algorithm that reads a sentence character by character until a period (.) is reached. It calculates:
- The number of characters
- The number of words
- The number of vowels

---

## 2.How It Works
The algorithm processes each character one by one:
- Stops when it encounters '.'
- Counts every character for length
- Detects vowels (a, e, i, o, u)
- Detects words using a flag system (`inWord`)

---

## 3.Variables Used
- `length`: counts total characters
- `words`: counts number of words
- `vowels`: counts number of vowels
- `inWord`: helps detect word boundaries

---

## 4.Logic Summary
- Words are separated by a single space
- Each character is processed individually
- The sentence ends with a dot (.)

---

## 5.Example
Input:
hello world.

Output:
- Length = 12  
- Words = 2  
- Vowels = 3  

---

## 6.Author
CHELLOUF CharfEddine