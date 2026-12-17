---
layout: assignment
permalink: /Labs/CreditCardValidator
title: "CS170: Programming for the World Around Us - Credit Card Validator"


info:
  coursenum: CS170
  points: 100
  goals:
    - To iterate over a list of data in Python
  rubric:
    - weight: 6
      description: Input as a string
      preemerging: No input is read
      beginning: The number is hard-coded in the program
      progressing: The number is read, but converted to an integer so it cannot be indexed
      proficient: The credit card number is read as a string of text, so every digit can be indexed
    - weight: 10
      description: Loop over all but the last digit
      preemerging: There is no loop
      beginning: The loop has a wrong range
      progressing: The loop runs over all digits, or skips the first instead of the last
      proficient: A `for` loop uses the index to run over every digit except the last one
    - weight: 10
      description: Doubling at odd positions
      preemerging: No doubling
      beginning: All digits are doubled
      progressing: Doubling is applied at the wrong positions (for example even instead of odd)
      proficient: Digits at odd index positions (`i % 2 == 1`) are doubled and the other digits are left alone
    - weight: 8
      description: Digit conversion and running total
      preemerging: There is no running total
      beginning: The total is built from characters instead of numbers
      progressing: The total is correct except for one conversion that fails
      proficient: Each digit is converted with `int` and added to a running total that starts at 0
    - weight: 8
      description: Checksum
      preemerging: No checksum is computed
      beginning: A modulus is used, but not mod 10
      progressing: The checksum is computed from a wrong total
      proficient: The total mod 10 gives the checksum
    - weight: 10
      description: Comparison and printed result
      preemerging: No result is printed
      beginning: A result is printed with no real comparison
      progressing: The comparison is made, but without converting the last digit, so it never matches
      proficient: The last digit is converted to an `int`, compared with the checksum in an `if` statement, and the program prints whether they match
    - weight: 12
      description: Correct on valid and invalid numbers
      preemerging: Results are wrong or the program fails
      beginning: Results are right only for the example
      progressing: The valid example matches, but invalid numbers also report a match
      proficient: The example `5555555555554446` reports a match, and a number with one digit changed reports no match
    - weight: 8
      description: Code quality, indentation and spacing
      preemerging: The code is not consistently indented, is hard to read, or is mostly unused and leftover code
      beginning: Indentation and spacing are inconsistent in several places, or unused and leftover code hurts readability
      progressing: One place has inconsistent indentation or spacing, or one unused variable or leftover test line remains
      proficient: Code is indented with four spaces throughout, with spacing around operators and blank lines between functions; no unused variables or imports and no dead code; the logic is organized so each part has one job
    - weight: 5
      description: Submitted on time
      preemerging: Final work arrives 5 or more days late (the deliverable closes 10 days after its due date), or is never submitted
      beginning: Final work arrives 2 to 4 days late
      progressing: Final work arrives 1 day late (10% late penalty tier)
      proficient: Final work is submitted on or before the due date and time
    - weight: 4
      description: Submission logistics
      preemerging: Nothing is submitted, or the file cannot be opened
      beginning: 'The submission is not in the form the page asks for: loose files instead of one ZIP, several ZIPs or copies, or a ZIP that is damaged or only partly opens'
      progressing: 'The ZIP is submitted once and opens, with one minor slip: for example the project is nested in an extra folder, or one link or path in the README is wrong'
      proficient: One ZIP export of the project folder is submitted once, it opens and unzips without errors, and the unzipped folder runs or opens on another computer
    - weight: 5
      description: Documentation
      preemerging: There is no README (or it is blank or only a template) and the code has no comments
      beginning: 'The README or comments are thin: they restate the code line by line, leave out how to run the program, or leave several functions undocumented'
      progressing: The README and comments are present and mostly complete, with one gap such as one undocumented function or one missing README item
      proficient: A `README` answers every bolded question on the page, describes in a few paragraphs what you did, how and how to use the program (including any input it asks for), and explains each function you wrote (including how you tested valid and invalid numbers); every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: The Python program and the README (and the `sys.argv` version only if you did that extra credit)'
    - weight: 3
      description: Nothing extraneous
      preemerging: The submission is mostly clutter, or includes a virtual environment, large unrelated downloads, or a password or key
      beginning: Several stray items clutter the submission, such as editor settings, a virtual environment, or multiple old versions of the same program
      progressing: One or two stray items are included, such as a `__pycache__` folder or one old copy of a file
      proficient: 'No extra files: no build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), or earlier ZIP exports nested inside the ZIP, no duplicate or old copies of files, no passwords or keys'
    - weight: 3
      description: Organization
      preemerging: There is no discernible structure; everything is in one place with no order
      beginning: 'The layout is confusing: files are scattered, sections are out of order, or formatting changes from file to file'
      progressing: The layout is mostly clear, with one file in an odd place or one section out of order
      proficient: 'The program follows the page''s order: input, loop, checksum, comparison, with comments marking each step; the layout is easy to follow, files are grouped logically and formatting is consistent'
    - weight: 4
      description: Naming
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'Every name the assignment specifies is used exactly, and any other names follow a reasonable convention of your choosing, applied consistently (for example `ccnumber`, `lastdigit`, `total` and `checksum` for the variables, and the program file name)'
    
tags:
  - python
  - list
  
---

## What to Do
Write a program to input a credit card number into a variable as a string of text.  Loop over every character in the credit card number variable **except** for the very last one, and if the index is odd, double the value at that location (otherwise, just keep the number as-is).  Add all the numbers together.

The ones digit of this sum should be equal to the last digit in the credit card number.  Use the modulus operator to get the ones digit, and check if it equals the last digit in the credit card number.  Print out whether or not they match.

### Example

For example, suppose our credit card number is `5555555555554446`.  We can loop over each character in this string.  If it is in an odd position (like the second `5`, which is in index position `1`), we can double it.  Convert each digit to an `int` so you can double the values!  From this, we get the following numbers:

Add these values together.  For two digit values (like 16), we can convert the value back to a string, loop over its characters, convert them to `int`, and add them up.  From these, we get the following values:

```
5
10
5 
10
5
10
5 
10
5
10
5 
10
4
8
4
(skip the last digit)
```

Adding these values together, we get 106.  Take this number and mod it by 10, which obtains 6.  This should match the last digit of the string, which it does!  You can compare your calculated check digit and the last digit of the credit card string using an `if` statement.  Just be sure to convert the last character of the credit card number to an `int` before you compare, so that you can compare it to your calculated integer value.

### Helpful Functions

#### Looping over a string with its index

You can loop over each character of a string called `mystr` like this:

```python
for i in range(len(mystr)):
    ch = mystr[i]
    # i is the position number of the character (the index)
    # ch is the character itself
```

#### Converting a character to an integer

You can convert a character to an integer using the `int` function:

```python
x = int(x)
```

### Program Structure

Here is an outline of your program:

```python
# Input the user's credit card number

# Initialize a running total variable to 0, which you'll compute later inside your loop

# Loop over each digit of the credit card number EXCEPT the last one (don't go up to the length of the credit card number, but one fewer!)

# In this loop:
#    convert the digit character to an int

#    if your index counter i is odd (i.e., if i mod 2 is 1), then double the digit; otherwise leave it alone

#    add this to a running total

# After the loop, mod that total by 10.  This is your checksum!

# Convert the last digit of the credit card number to an int, like this (assuming your string is called ccnumber
lastdigit = int(ccnumber[-1])

# Check that this lastdigit matches the checksum you calculated by computing the mod earlier!  Print out whether it matches or not.
```

### Extra Credit (10%): Adding the Individual Digits
Some credit cards add the individual digits together.  So, after multiplying by 2, if you get 12, you add 1 + 2 instead of 12.  To do this, convert the value back to a string using:

```python
ch = str(ch)
```

And loop over those characters (like before), adding them to the sum instead.

### Extra Credit (10%): argv
Modify your program to get the credit card number from `sys.argv`.  `sys.argv` is an array of command line arguments.  `sys.argv[0]` is the name of the program itself, and subsequent arguments are those you type in at the console when you run the program.  Normally, when you click the run button, the shell runs:

`python yourprogram.py`

But you can do this manually by typing

`python creditcard.py 1234567890123456`

which will place `1234567890123456` into `sys.argv[1]`.  Be sure to import the `sys` library and if the length of this array is at least 2, use `sys.argv[1]`.  Otherwise, use the `input` function to get the credit card number like before.  Run the program from the command line.  This is a convenient way to bypass having to pause your program to wait for user input!

## What to Turn In

- Submit one ZIP file in the Canvas assignment for this lab, exactly once. Export your project folder to a ZIP file; a ZIP of the wrong folder, several ZIPs or loose files will lose points.
- Files in the ZIP: the Python program (for example `creditcard.py`) and the README (the `sys.argv` version only if you did that extra credit).
- Naming: use the file names this page gives. Where the page gives none, name files clearly and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
- Do not include `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), earlier ZIP exports, old or duplicate copies of your files, or passwords and keys.
- This is an individual lab (you may talk with your buddy, but your submission must be your own).

When you're done, write a README for your project, and save all your files, before exporting your project to ZIP.  **In your README, answer any bolded questions presented on this page.**  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program.  If your program requires the user to type something in, describe that here.  If you wrote functions to help solve your problem, what are they, and what do they do?  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?
