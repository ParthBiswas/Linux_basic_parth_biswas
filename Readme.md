# 🐧 TuteDude Linux Fundamentals Assignment

This repository contains the solutions, commands, and explanations for the **TuteDude Linux Assignment**. It covers essential Linux command-line operations including file management, text processing, archiving, file permissions, and environment variables.

---

## 📋 Table of Contents
1. [Creating and Renaming Files/Directories](#1-creating-and-renaming-filesdirectories)
2. [Viewing File Contents](#2-viewing-file-contents)
3. [Searching for Patterns](#3-searching-for-patterns)
4. [Zipping and Unzipping](#4-zipping-and-unzipping)
5. [Downloading Files](#5-downloading-files)
6. [Changing Permissions](#6-changing-permissions)
7. [Working with Environment Variables](#7-working-with-environment-variables)

---

## 🛠️ Tasks & Commands Executed

### 1. Creating and Renaming Files/Directories
* **Create a directory named `test_dir`:**
  ```bash
  mkdir test_dir
  ```
* **Create an empty file `example.txt` inside `test_dir`:**
  ```bash
  cd test_dir
  touch example.txt
  ```
* **Rename `example.txt` to `renamed_example.txt`:**
  ```bash
  mv example.txt renamed_example.txt
  ```

---

### 2. Viewing File Contents
* **Display the full contents of `/etc/passwd`:**
  ```bash
  cat /etc/passwd
  ```
* **Display the first 5 lines of `/etc/passwd`:**
  ```bash
  head -n 5 /etc/passwd
  ```
* **Display the last 5 lines of `/etc/passwd`:**
  ```bash
  tail -n 5 /etc/passwd
  ```

---

### 3. Searching for Patterns
* **Find all lines containing the word `"root"` in `/etc/passwd`:**
  ```bash
  grep "root" /etc/passwd
  ```

---

### 4. Zipping and Unzipping
* **Compress `test_dir` into `test_dir.zip`:**
  ```bash
  zip -r test_dir.zip test_dir/
  ```
* **Unzip `test_dir.zip` into a new directory named `unzipped_dir`:**
  ```bash
  unzip test_dir.zip -d unzipped_dir
  ```

---

### 5. Downloading Files
* **Download a file from a URL using `wget`:**
  ```bash
  wget https://example.com/sample.txt
  ```

---

### 6. Changing Permissions
* **Create `secure.txt` and set permissions to read-only for everyone:**
  ```bash
  touch secure.txt
  chmod 444 secure.txt
  ls -l secure.txt
  ```

---

### 7. Working with Environment Variables
* **Set an environment variable `MY_VAR` and verify its value:**
  ```bash
  export MY_VAR="Hello, Linux!"
  echo $MY_VAR
  ```

---

## 💡 Key Linux Commands Summary

| Command | Purpose |
| :--- | :--- |
| `mkdir` | Creates a new directory |
| `cd` | Changes the current working directory |
| `touch` | Creates an empty file or updates timestamps |
| `mv` | Moves or renames files and directories |
| `cat` | Displays the entire content of a file |
| `head` / `tail` | Views the beginning or end of a file |
| `grep` | Searches for specific text patterns in files |
| `zip` / `unzip` | Compresses and extracts `.zip` archives |
| `wget` | Downloads files from the web via CLI |
| `chmod` | Modifies file and directory permissions |
| `export` | Sets environment variables in the shell |

---

## 🚀 How to Run
1. Open your Linux terminal (Ubuntu, CentOS, RHEL, or WSL).
2. Execute the commands sequentially as listed under each section.
3. Verify outputs using `ls -la` or `echo`.