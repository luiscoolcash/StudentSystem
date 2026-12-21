
# Student Management System in C

An independent command-line application for managing student records,
developed to practice C programming, dynamic memory allocation,
pointers, and data structures.

## Features

- Add student records containing a name, ID, and GPA.
- Display all stored student records.
- Search for individual students by ID.
- Automatically resize the student array when capacity is reached.
- Release allocated memory when exiting the program.

## Implementation

The program uses a dynamically allocated array of Student structures.

The initial array capacity is two records. When the array reaches
capacity, realloc is used to double its available storage.

## Time Complexity

| Operation | Time Complexity |
|-----------|-----------------|
| Add Student | O(1) amortized |
| Search by ID | O(n) |
| Display All Students | O(n) |
| Array Resizing | O(n) |

## Compilation and Execution

`gcc student_system.c -o student_system`

`./student_system`

## Concepts Demonstrated

- C programming
- Structs and pointers
- Dynamic arrays
- malloc, realloc, and free
- Linear searching
- Menu-driven application design
- Memory management

## Future Improvements

- Saving student records to a file.
- Updating and deleting existing records.
- Improving input validation.
- Preventing duplicate student IDs.
- Implementing hash-based student lookup.

## Author

Luis Garcia
