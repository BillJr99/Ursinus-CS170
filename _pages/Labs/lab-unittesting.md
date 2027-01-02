---
layout: assignment
permalink: /Labs/UnitTesting
title: "CS170: Programming for the World Around Us - Unit Testing"


info:
  coursenum: CS170
  purpose: "A unit test checks one function against an answer you already know. In this lab you write a function that follows a set of rules, then write the tests that prove it handles every rule and boundary."
  points: 100
  goals:
    - To implement an arithmetic expression into executable code
    - To map variables to expression parameters
    - To identify and implement appropriate unit test cases
  rubric:
    - weight: 6
      description: 'Part 1: `main` collects input'
      preemerging: No input is asked for
      beginning: Only one value is asked for
      progressing: '`main()` asks for both but one conversion is missing'
      proficient: '`main()` asks for the annual income and the number of kids with `input`, converts them, and passes them to `computeAssistance`'
    - weight: 5
      description: '`computeAssistance` returns the amount'
      preemerging: There is no function
      beginning: The function prints rather than returns
      progressing: The function returns the amount, but also prints inside
      proficient: '`computeAssistance(income, numKids)` returns the aid amount from one `return` and prints nothing; `main` prints the result'
    - weight: 6
      description: Income above $40,000
      preemerging: Not handled
      beginning: Only some high incomes get no aid
      progressing: The cutoff is off by one (for example 40,000 itself)
      proficient: Households above $40,000 get no aid
    - weight: 7
      description: Income $30,000 to $40,000
      preemerging: Not handled
      beginning: Only one of the two child cases is right
      progressing: Rules are right but a boundary is wrong
      proficient: Aid is $1,000 per child for three or more children, and $500 per child for two or fewer, with both boundaries inclusive
    - weight: 8
      description: Income $20,000 to under $30,000
      preemerging: Not handled
      beginning: One case is right
      progressing: Two of the three cases are right
      proficient: Aid is $1,500 per child for two or more, $2,000 total for exactly one child (`==`), and none for no children
    - weight: 5
      description: Income under $20,000
      preemerging: Not handled
      beginning: The rate is wrong
      progressing: The rate is right but a boundary is off
      proficient: Aid is $2,100 per child
    - weight: 4
      description: Negative children
      preemerging: Not handled
      beginning: It is noticed in a comment but not handled
      progressing: The negative case is handled in only one income band
      proficient: A negative number of children never gives negative aid
    - weight: 5
      description: '`test_aid.py` runs'
      preemerging: There is no test file
      beginning: A test file exists but has no working test
      progressing: The test file exists but does not run without a fix
      proficient: '`test_aid.py` is a `unittest` class that imports `FinancialAid`, is configured in VS Code and runs'
    - weight: 9
      description: One test per rule and boundary
      preemerging: Only the template test exists
      beginning: Only a few rules are tested
      progressing: Each rule has a test but boundaries are missing
      proficient: There is at least one test for each rule and each boundary, such as 40,000, 30,000 and 20,000 and for a negative number of kids
    - weight: 5
      description: Every branch covered
      preemerging: No branches are covered
      beginning: Several branches are not covered
      progressing: One branch is not covered, or one test fails
      proficient: Every `if` and `else` block of `computeAssistance` is exercised by at least one test, and all tests pass
    - weight: 4
      description: README test list
      preemerging: No list
      beginning: A short list
      progressing: The list is present but misses boundaries
      proficient: The README lists the tests you planned before writing them, including boundaries and error values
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
      proficient: A `README` answers every bolded question on the page, describes in a few paragraphs what you did, how and how to use the program (including any input it asks for), and explains each function you wrote (including your list of planned unit tests); every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: `FinancialAid.py`, `test_aid.py` and the README'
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
      proficient: The function, `main` and the call to `main` are in `FinancialAid.py`, and the tests are in `test_aid.py` in the same folder; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: 'The files are named `FinancialAid.py` and `test_aid.py`, the function is `computeAssistance(income, numKids)`, the test class is `Test_Aid` and tests are named `test_aid_1`, `test_aid_2` and so on'
  questions:
    - "On paper, how much financial aid would a household receive if their income is $35,000 with one child?  What questions did you have to ask to determine which rule to apply, and how did you compute the amount once you had the correct rule?"      

tags:
  - testing
  - conditionals
  
---

## What to Do

A unit test runs one function with a known input and checks that the answer is the one you expect. In this lab we first see how a test works in a short warm-up. Then you write a function and the tests that prove it works. \[[^1]\]

### Warm-Up: A First Unit Test

1. Create a project and a new file called `gpa.py`. Paste this code into it:

   ```python
   # These are not guaranteed to be official, just an example!
   def get_grade(gpa):
       result = "F"

       if gpa >= 4.0:
           result = "A+"
       elif gpa >= 3.67:
           result = "A"
       elif gpa >= 3.33:
           result = "A-"
       elif gpa >= 3:
           result = "B+"
       elif gpa >= 2.67:
           result = "B"
       elif gpa >= 2.33:
           reuslt = "B-"
       elif gpa > 2:
           result = "C+"
       elif gpa >= 1.67:
           result = "C"
       elif gpa >= 1.33:
           result = "C-"
       elif gpa >= 1:
           result = "D+"
       elif gpa >= 0.67:
           result = "D"
       else:
           result = "F"

       return result

   def main():
       gpanum = input("Enter GPA:")
       gpanum = float(gpanum)

       grade = get_grade(gpanum)
       print(grade)

   if __name__ == "__main__":
       main()
   ```

2. Create a second file called `test_gpa.py` and paste this code into it:

   ```python
   import unittest   
   import gpa

   class Test_GPA(unittest.TestCase):
       def test_get_grade_BPlus(self):
           testvalue = 3.25
           result = gpa.get_grade(testvalue)
           expected = "B+"
           self.assertEqual(result, expected)

   if __name__ == '__main__':
       unittest.main()
   ```

   This test imports our `gpa` file so it can call `get_grade`. The test function `test_get_grade_BPlus` gives it a GPA (3.25), calls the function, and compares the result with the expected answer (a B+). `assertEqual` fails the test if its two parameters are not equal.
3. Turn on the testing tools. These are called unit tests because each tests one small unit of a program (a function). Click the Testing button in the left menu pane, then `Configure Python Tests`. Choose the `unittest` library, then the root directory, and say that your test files are named `test_*` (like `test_gpa.py`).
4. Run the test. You can click `Run` with the test file open, click the run button next to the test's name in the margin, or click the play button next to the test in the testing pane. You should see that it passed.
5. Change the GPA from 3.25 to 2.0 and run again. Predict first: will it pass or fail? You should see a red failure icon instead.

**What other test cases would you need to write to fully test this program? In other words, what inputs do you need to try? Write one more test case and run it.**

### Part 1: Ask for the Input (15% of the Implementation Grade)

Now the real lab. A non-governmental organization got a large donation to help families in need. There are so many families that they need a program to calculate each family's financial assistance. The amount depends on the annual household income and the number of children. The rules are:

- If the annual household income is greater than $40,000, no aid is provided.
- If the annual household income is between $30,000 (inclusive) and $40,000 (inclusive):
    - With three or more children, provide $1,000 per child.
    - With two or fewer children, provide $500 per child.
- If the annual household income is from $20,000 (inclusive) to $30,000 (not inclusive):
    - With at least two children, provide $1,500 per child.
    - With only one child (don't forget to use `==` for this!), provide $2,000 total.
    - With no children, no aid is provided.
- If the annual household income is less than $20,000, provide $2,100 per child.

**Hint:** Python numbers do not have commas. Also, make sure you never return a negative amount of aid if someone mistakenly reports a negative number of children. How can you check for this, and what should the aid be instead?

Before you code, work through the Design Questions below this page on paper, and answer them in your README.

1. Create a new project. Call your first Python file `FinancialAid.py`.
2. Write a `main` function that uses `input` to ask the user for the household income and for the number of children who need assistance. Convert what they type to numbers.
3. Pass both values to a `computeAssistance` function (you write it in Part 2), and print the amount it returns.
4. Use this layout, so the unit tests can load your file without asking for input:

   ```python
   def main():
      # your code here
      
   # call main when you click run or load this file
   if __name__ == "__main__":
       main()
   ```

### Part 2: The Assistance Calculator (85% of the Implementation Grade)

Write a function `computeAssistance(income, numKids)` that follows the rules above and returns the amount of aid.

- Do not print anything inside this function. Print the result in `main` instead, so you only need one print statement.
- Work out `assistanceAmount` inside each `if` branch, then use one single `return` at the bottom. Here is the layout:

  ```python
  # Compute the amount of financial assistance given to a family, 
  # given their income and number of children.
  # income: The annual family income
  # numKids: The number of children in the family
  # return: The amount of financial assistance in dollars and cents (a double)
  def computeAssistance(income, numKids):
      assistanceAmount = 0.0 # We'll start with $0 assistance as a placeholder value
      
      # Your code goes here; update assistanceAmount to the correct value according to the rules above
      # You can just update assistanceAmount inside the if statements, since we declared it at the top of this function.
      
      return assistanceAmount
  ```

It is your choice whether to write one stream of `if`/`else` blocks with boolean expressions, or to nest some `if` statements. A nested `if` looks like this:

```python
if a > b:
    # Outer block
    if c > d:
        # Inner block 1
    else:
        # Inner block 2
else:
    # Inner block 3
```

We do not even check `c > d` unless `a > b` passes. For contrast, here is the same logic without nesting, using a boolean expression:

```python
if a > b and c > d:
    #Inner block 1
elif a > b:
   # Inner block 2
else:
   # Inner block 3
```

### Part 3: Write the Unit Tests

Good test cases save everyone a headache. A testing framework lets you write a whole battery of tests that run every time the code changes, so you never retype them.

**Before you begin, list the tests you need to write and include the list in your README. Which unit tests are needed to test all the rules, including boundary cases and error values like a negative number of children or income?**

1. Create a file called `test_aid.py`. You can start with this code:

   ```python
   import unittest
   import FinancialAid

   class Test_Aid(unittest.TestCase):
     def test_aid_1(self):
       testincome = 40000
       testkids = 1
       expected = 0 # the expected answer goes here
       
       result = FinancialAid.computeAssistance(testincome, testkids)
       
       self.assertEqual(result, expected)
       
   if __name__ == "__main__":
     unittest.main()
   ```

2. Add more tests. Copy `test_aid_1`, give the copy a new name (like `test_aid_2`), and set `testincome`, `testkids` and `expected` to values you know. Write one test for each bulleted rule above.
3. Test only `computeAssistance`. The `main` function just asks for input and calls it, so no test for `main` is needed. This is why we wrote `if __name__ == "__main__"`: the test framework loads your file without asking for income and children.
4. Set up the framework like the warm-up: click the `Testing` icon on the left, choose `Configure Tests`, then the `unittest`, `root directory (.)` and `test_*` options.
5. Click the run button near the top of the testing pane. If a test fails, you can see the value your function actually returned. Fix your code and run again until everything passes.

**To get full credit, create enough unit tests that every block of code you write is covered by at least one test.** In other words, every `if` and `else` must be run by at least one test, so write a test with sample values for every part of your code.

## What to Turn In

1. Submit one ZIP file in the Canvas assignment for this lab, exactly once. Export your project folder to a ZIP file. A ZIP of the wrong folder, several ZIPs or loose files costs points.
2. Put these files in the ZIP: `FinancialAid.py`, `test_aid.py` and the README.
3. Use those file names. Name anything else clearly, with the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
4. Leave out `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), earlier ZIP exports, old copies of your files, and passwords or keys.
5. Write the README before you export. Answer the bolded questions and the Design Questions, include your list of tests, say in a few paragraphs what you did and how, and say how to run the program and the tests, including what it asks the user to type. Describe each function you wrote: what would you have wished to know if another student had given it to you?

This is an individual lab. You may talk with your buddy, but your submission must be your own.

## Self-Check

- [ ] `main` asks for income and number of children, and prints what `computeAssistance` returns.
- [ ] `computeAssistance` prints nothing, has one `return`, and gives the right amount for each of the four income ranges.
- [ ] It never returns a negative amount, even for a negative number of children.
- [ ] `test_aid.py` has one test per rule, plus the boundary values, and all tests pass.
- [ ] Every `if` and `else` I wrote is run by at least one test.
- [ ] My README has the list of tests, my answers to the bolded questions and the Design Questions, and how to run everything.
- [ ] Every file and function has a comment or docstring, and the code is indented with four spaces.
- [ ] My ZIP opens, holds only the files above, and I submitted it once.

## References

[^1]: Developed by [Prof. Chris Tralie](https://web.archive.org/web/20231208200024/https://www.ursinus.edu/live/profiles/4502-christopher-j-tralie) and [Prof. Ann Marie Schilling](https://web.archive.org/web/20220815213157/https://www.ursinus.edu/live/profiles/133-ann-marie-v-schilling)
