# Custom Virtual File System (CVFS)

This is a simple Virtual File System implemented in C/C++ that simulates basic file system operations in memory.

## Features

* Create files
* Delete files
* Read file data
* Write file data
* List all files
* Command-based interface

## Technologies Used

* C/C++
* Data Structures (Linked List)
* Memory Management

## How to Run

1. Compile the program:
   g++ program556.cpp -o cvfs

2. Run the program:
   ./cvfs

## Commands

* creat <filename> <permission>
* write <fd>
* read <fd> <size>
* ls
* unlink <filename>
* help
* clear
* exit
