---
layout: assignment
permalink: /Labs/CreditCardValidator
title: "CS170: Programming for the World Around Us - Credit Card Validator"


info:
  coursenum: CS170
  purpose: "Credit card numbers carry a built-in check so a mistyped digit is caught. In this lab you loop over the digits of a string and use a little arithmetic to check a number yourself."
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
      preemerging: Not submitted before it closes, 10 days after the due date.
      beginning: Submitted two or more days late, before it closes. The 10% per day late penalty also applies.
      progressing: Submitted up to one day late. The 10% late penalty also applies.
      proficient: Submitted on or before the due date and time.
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
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: 'Every name the assignment specifies is used exactly, and any other names follow a convention you choose and apply consistently (for example `ccnumber`, `lastdigit`, `total` and `checksum` for the variables, and the program file name)'
    
tags:
  - python
  - list
  
---

## What to Do

We will check a credit card number the way real systems do: by doing a little arithmetic on its digits. A valid number passes the check. If one digit is mistyped, the check fails.

### How the Check Works

Here are the rules. We will walk through them on an example before you write any code.

1. Look at every digit except the last one. Number them from index 0.
2. If a digit's index is odd, double it. Otherwise, keep it as it is.
3. Add all of those numbers together.
4. Take the ones digit of the sum (the sum mod 10). It must equal the last digit of the card number.

Let's try `5555555555554446`. The second `5` sits at index `1`, which is odd, so we double it to `10`. The first `5` sits at index `0`, so it stays `5`. Doing this for the 15 digits before the last one gives:

```
5, 10, 5, 10, 5, 10, 5, 10, 5, 10, 5, 10, 4, 8, 4   (we skip the last digit)
```

These add up to 106. Then 106 mod 10 is 6, and the last digit of the number is 6. They match!

Before you code: what would the check give for `5555555555554447`? Predict, then test it when your program works.

### Part 1: Write the Program

1. Read the credit card number with `input`, and keep it as a string of text. Do not convert it to an `int`: you need to index into it.
2. Start a running total at 0.
3. Loop over every character except the last, using its index. This is how you loop over a string with its index:

   ```python
   for i in range(len(mystr)):
       ch = mystr[i]
       # i is the position number of the character (the index)
       # ch is the character itself
   ```

4. Inside the loop, convert the character to an integer so you can do arithmetic on it:

   ```python
   x = int(x)
   ```

5. If `i` is odd (`i % 2` is 1), double the digit. Add the result to your total.
6. After the loop, mod the total by 10. This is your checksum.
7. Convert the last digit of the number to an `int`, compare it with the checksum in an `if` statement, and print whether they match.

Here is an outline you can start from. Fill in each comment with code:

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

Test your program on `5555555555554446` (it should match) and on a number with one digit changed (it should not).

### Extra Credit (10%): Add the Individual Digits

Some credit cards add the individual digits of a doubled value together, so a 12 counts as 1 + 2 instead of 12. For a two-digit value (like 16), convert it back to a string with `str`, loop over its characters, convert each to an `int`, and add them to the sum:

```python
ch = str(ch)
```

### Extra Credit (10%): Use `sys.argv`

`sys.argv` is a list of the command line arguments. `sys.argv[0]` is the name of the program itself, and the later entries are what you type after it. Normally, when you click the run button, the shell runs:

`python yourprogram.py`

But you can run it yourself and add the number:

`python creditcard.py 1234567890123456`

That places `1234567890123456` in `sys.argv[1]`. Change your program to do this:

1. Import the `sys` library.
2. If `sys.argv` has at least 2 entries, use `sys.argv[1]` as the number. Otherwise, use `input` like before.
3. Run your program from the command line. This is a handy way to skip waiting for typed input.

## What to Turn In

1. Submit one ZIP file in the Canvas assignment for this lab, exactly once. Export your project folder to a ZIP file. A ZIP of the wrong folder, several ZIPs or loose files costs points.
2. Put these files in the ZIP: the Python program (for example `creditcard.py`) and the README. Add the `sys.argv` version only if you did that extra credit.
3. Choose clear file names and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
4. Leave out `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), earlier ZIP exports, old copies of your files, and passwords or keys.
5. Write the README before you export. Say in a few paragraphs what you did and how, and say how to run the program, including what it asks the user to type.

This is an individual lab. You may talk with your buddy, but your submission must be your own.

## Self-Check

- [ ] My program reads the number as a string and loops over every digit except the last.
- [ ] It doubles the digits at odd index positions, and only those.
- [ ] `5555555555554446` reports a match, and the same number with one digit changed does not.
- [ ] Every file has a comment or docstring, and the code is indented with four spaces.
- [ ] My README explains how to run the program.
- [ ] My ZIP opens, holds only the files above, and I submitted it once.
