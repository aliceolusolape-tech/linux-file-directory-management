# Linux File and Directory Management Using Kali Linux

## Project Overview

This project demonstrates practical file and directory management in Linux using Kali Linux. It covers creating nested directories, creating files, copying files and viewing directory structures through the command line.

## Project Objectives

- Create directories and subdirectories.
- Understand Linux directory paths.
- Create a text file using the command line.
- Copy files between directories.
- List and inspect directory contents.

## Tools and Technologies

- Kali Linux
- Linux command-line interface (CLI)
- Bash terminal

## Practical Tasks

### 1. Creating a Directory Structure

Created a nested directory structure using:

```bash
mkdir -p Alice_Project/Level1/Level2/Level3
```

### 2. Viewing the Directory Structure

Used the following command to inspect the directories:

```bash
tree Alice_Project
```

### 3. Creating a Text File

Created a sample text file:

```bash
echo "This is my sample file" > Alice_Project/Level1/sample.txt
```

### 4. Copying a File

Copied the sample file into the Level3 directory:

```bash
cp Alice_Project/Level1/sample.txt Alice_Project/Level1/Level2/Level3/
```

### 5. Listing Directory Contents

Used the following command to view directory contents:

```bash
ls
```

## Expected Results

- A nested directory structure was successfully created.
- A sample text file was created.
- The file was copied into the Level3 directory.
- Directory contents were inspected using Linux commands.

## Skills Developed

- Linux file and directory management
- Command-line operations
- Directory navigation
- File creation and copying
- Basic Linux administration

## Learning Reflection

This practical provided hands-on experience managing files and directories in Linux. It improved my understanding of directory structures, file paths and basic command-line operations.

## Author

Alice Olusolape Ilori

## Platform

Kali Linux

## Project Evidence

Screenshots demonstrating the directory structure, file creation and file-copying process are provided in the evidence folder.

![Directory Structure and File Copy Evidence](evidence/directory-structure-and-file-copy.png)
