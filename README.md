# Student Information Formatter

**Author:** Ian Angel Nacalaban  
**Section:** Dahlia  
**Repository:** `Nacalaban_StudentInfoFormatter`  

A simple Python program created for **Activity 1: Student Information Formatter**. This tool collects basic student details and displays them in a clean, consistent, and readable format using built-in string methods.

---

## Project Overview

When users enter information, capitalization and spacing can be inconsistent (e.g., typing everything in lowercase). This program standardizes the input and provides additional formatting such as uppercase name codes and character counts.

### Required Inputs
* First Name
* Last Name
* Section
* Favorite Subject

---

## Version History & Commit Differences

This repository tracks the development of the program across two main versions:

### Commit 1: `Initial version - basic input and output`
* **Functionality:** Prompts the user for their first name, last name, section, and favorite subject, then prints the raw values directly to the console.
* **Limitations:** 
  * No text formatting is applied (outputs exactly what the user typed).
  * Extra leading or trailing spaces are not removed.
  * Missing required output fields (`Name Code` and `Character Count`).

### Commit 2: `Added string formatting`
* **Functionality:** Upgrades the basic script into a complete formatting tool using Python string manipulation methods and functions.
* **Key Improvements:**
  * **Whitespace Cleanup (`.strip()`):** Removes accidental spaces before and after user inputs.
  * **Proper Capitalization (`.title()`):** Formats the full name and favorite subject into Title Case (e.g., `ian angel nacalaban` → `Ian Angel Nacalaban`).
  * **Uppercase Conversion (`.upper()`):** Converts the section and full name into all-caps for the `Section` and `Name Code` fields.
  * **Character Counting (`len()`):** Calculates and displays the total number of characters in the formatted full name.
  * **Structured Output:** Uses Python f-strings to match the exact required output layout.

---

## Sample Run (Version 2)

**Input:**
```text
Enter first name: ian angel
Enter last name: nacalaban
Enter section: dahlia
Enter favorite subject: computer science
```

**Output:**
```text
Formatted Output:
Name: Ian Angel Nacalaban
Name Code: IAN ANGEL NACALABAN
Section: DAHLIA
Favorite Subject: Computer Science
Character Count: 19
```
