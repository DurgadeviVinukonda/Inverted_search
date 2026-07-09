# 🔍 Inverted Search using Hashing

A menu-driven **Inverted Search Engine** implemented in **C** using **Hash Tables**, **Linked Lists**, and **File Handling**. The project indexes multiple text files and enables fast keyword-based searching by maintaining an inverted index that maps each word to the files in which it appears.

---

## 📖 Overview

Searching through multiple text files sequentially is inefficient as the number of files grows. This project solves that problem by creating an **Inverted Index**, where every unique word is stored along with the list of files containing that word and the number of occurrences in each file.

The project uses a **Hash Table** with **27 indexes**:
- **0–25** → Words starting with A–Z or a–z
- **26** → Words starting with numbers or special characters

Each hash table entry contains:
- **Main Node** → Stores the unique word and the number of files containing it.
- **Sub Nodes** → Stores the filename and the frequency of that word in the file.

---

## ✨ Features

- Validate input text files
- Ignore duplicate files
- Skip empty or invalid files
- Create an inverted index using hashing
- Display the complete database
- Search any word instantly
- Save the database into a text file
- Update the database by adding new files
- Hash-based indexing for faster searching
- Menu-driven user interface

---

## 🛠️ Technologies Used

- C Programming
- Hash Tables
- Linked Lists
- File Handling
- Dynamic Memory Allocation
- GCC Compiler
- Linux

---

## 📂 Project Structure

```
.
├── main.c
├── inverted.h
├── inverted.c
├── create.c
├── display.c
├── search.c
├── save.c
├── update.c
├── file1.txt
├── file2.txt
├── file3.txt
└── save.txt
```

---

## ⚙️ Data Structure

```
Hash Table (27 Entries)

        HT[0]
          |
          ▼
     +------------+
     | Word : Ant |
     | File Count |
     +------------+
          |
          ▼
     +----------------+
     | file2.txt | 1  |
     +----------------+

        HT[7]
          |
          ▼
     +-------------+
     | Word : Hello|
     | File Count  |
     +-------------+
          |
          ▼
     +----------------+
     | file1.txt | 1  |
     +----------------+
```

---

## 🚀 Working

### Step 1
Validate all input files.

- Checks whether the file exists.
- Accepts only `.txt` files.
- Rejects duplicate files.
- Rejects empty files.

### Step 2
Create the database.

For every word:
- Calculate the hash index.
- If the word is new, create a Main Node.
- If the word already exists:
  - Update the existing Sub Node if the file is already indexed.
  - Otherwise create a new Sub Node.

### Step 3
Display the database.

Shows:
- Hash Index
- Word
- File Count
- Filename
- Word Count

### Step 4
Search.

Searches a word in **O(1)** average time using hashing and displays:
- Word
- Hash Index
- Number of files
- Filename(s)
- Frequency in each file

### Step 5
Save Database.

Stores the complete inverted index in a text file so it can be reused later.

### Step 6
Update Database.

Allows adding a new text file after database creation without restarting the application.

---

## 💻 Sample Menu

```
1. Create Database
2. Display Database
3. Save Database
4. Search
5. Update Database
6. Exit
```

---

## ▶️ Compilation

```bash
gcc *.c
```

Run:

```bash
./a.out file1.txt file2.txt file3.txt
```

---

## 📌 Sample Search Output

```
Enter the word to search : Hello

FOUND AT:

INDEX      : 7
WORD       : Hello
FILECOUNT  : 1

FILENAME   : file1.txt
WORDCOUNT  : 1
```

---

## 🎯 Applications

- Search Engines
- Document Indexing
- Library Management Systems
- Digital Archives
- Text Analytics
- Search Optimization

---

## 🚀 Future Enhancements

- Case-insensitive searching
- Remove stop words
- Phrase searching
- Wildcard search
- Ranking search results
- Load database directly from saved file
- GUI version

---

## 📚 Concepts Covered

- Hash Tables
- Collision Handling
- Linked Lists
- File Handling
- Dynamic Memory Allocation
- Structures
- Pointers
- String Manipulation
- Searching Algorithms

---
