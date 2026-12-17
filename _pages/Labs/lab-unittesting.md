---
layout: assignment
permalink: /Labs/UnitTesting
title: "CS170: Programming for the World Around Us - Unit Testing"


info:
  coursenum: CS170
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
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'The files are named `FinancialAid.py` and `test_aid.py`, the function is `computeAssistance(income, numKids)`, the test class is `Test_Aid` and tests are named `test_aid_1`, `test_aid_2` and so on'
  questions:
    - "On paper, how much financial aid would a household receive if their income is $35,000 with one child?  What questions did you have to ask to determine which rule to apply, and how did you compute the amount once you had the correct rule?"      

tags:
  - testing
  - conditionals
  
---

## Warm-Up: Unit Testing Tutorial
Create a project and a new text file called `gpa.py`.  Paste the following code into it:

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

We will test this file.  Create a second file called `test_gpa.py` and paste the following code:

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

This test imports our original `gpa` file so that it can call the `get_grade` function.  Then, it defines a function `test_get_grade_BPlus` that provides a GPA (3.25), calls the function to get the result, and compares that result to the expected answer (a B+).  `assertEqual` causes the program to fail the test if the two parameters are not equal to each other (that is, the result we got and the answer we expect).

### Running the Test File
These tests are called **unit tests** because they are testing individual units of the program (that is, functions).  To use these, click on the Testing button in the left menu pane, and click `Configure Python Tests`.  In the menu at the top, choose the `unittest` library, then the root directory, and tell the unit tester that you will name your test files with `test_*` file names (as we have done with `test_gpa.py` above!).

To test this file, you can either click the `Run` button with this test file open, or click the run button next to the name of the test in the margin, or click the play button next to the test in the testing pane.  You should see that your test passed!  Try changing the gpa input from 3.25 to 2.0 and test that; you'll see that it presents a red failure icon instead!

**What other test cases would you need to write to fully test this program?  In other words, what inputs do you need to try?  Write one more test case and run it.**

## What to Do
In this lab \[[^1]\], you will practice with `if` statements and `if`/`else` statements, as well as with unit tests with JUnit. It will also serve as practice writing and calling functions (also known as "methods").

A non-governmental organization got a large donation to help families in need, but they have so many families to help that they need a program to help automate calculating the amount of financial assistance for each family. The amount of aid depends both on the annual household income and the number of children in the family. The rules are as follows:

- If the annual household income is greater than $40,000, then no aid is provided.
- If the annual household income is between $30,000 (inclusive) and $40,000 (inclusive), then apply the following rules:
    - If the household has three or more children, provide $1,000 per child.
    - If the household has two or fewer children, provide $500 per child.
- If the annual household income is from $20,000 (inclusive) to $30,000 (not inclusive), then apply the following rules:
    - If the household has at least two children, then provide $1,500 per child.
    - If the household has only one child (don't forget to use `==` for this!), then provide $2,000 total.
    - If the household has no children, then no aid is provided.
- If the annual household income is less than $20,000, then provide $2,100 per child.

**Hint**: remember that numeric values in Python do not include the commas; these are only there for your reading convenience!  Also, make sure you don't return a negative value for aid if someone mistakenly reports a negative number of children (how can you check for this, and what should you calculate as the aid amount instead?)!

### Part 1: Soliciting User Input (15% of the Implementation Grade)

Create a new project as usual.  Call your initial python file `FinancialAid.py`.  

In `main()`, complete an input prompt asking the user to input an integer representing the number of kids who need assistance (this is by far the quicker part) using the `input` function.  

You can create a `main` function as follows:

```python
def main():
   # your code here
   
# call main when you click run or load this file
if __name__ == "__main__":
    main()
```

You will pass these values to a `computeAssitance` function that you will create, and then print the resulting financial assistance returned by `computeAssistance` in `main`.  

### Part 2: Financial Assistance Calculator (85% of the Implementation Grade)

Create a method `computeAssistance(income, numKids)`.  Fill in the method that computes the proper amount of assistance, following the rules above, and return the variable that contains the amount of financial aid assistance.

Do not print anything in this function!  I suggest calculating the value of `assistanceAmount` in each `if` statement, and then you can use one single `return` statement at the bottom of the function to return that value.  See this example for the general layout.  You can print the result in your `main` function instead, and that way, you only have to write one print statement for the whole program.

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

#### Hints

It is possible to do this assignment with a single stream of `if`/`else` blocks that use boolean expressions, but you may instead want to do it with nested if statements in some of them (it's your choice). Recall that a nested if statement is a statement such as the following:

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

In this example, we don't even check `c > d` unless `a > b` passes. Just for contrast, the way to get to inner block 1 without nested if statements is with a boolean expression:

```python
if a > b and c > d:
    #Inner block 1
elif a > b:
   # Inner block 2
else:
   # Inner block 3
```

### Part 3: Unit Tests

Coming up with proper test cases is an important part of software engineering that, when done properly, saves everyone a huge headache. Good software testing frameworks allow the programmer to write a whole battery of tests that get applied every time the code is changed so that they don't have to manually input all of the tests every time.  

**Before you begin, list the tests you'll need to write, and incldue this list in your README.  Specifically, which unit tests are needed to test all rules, including boundary cases and potential error values like a negative number of children or income?**

#### Creating Unit Tests

Create a unit test class with functions to test your program.  Name this file `test_aid.py`, and you can populate it initially with this code:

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

To create additional tests, copy the `test_aid_1` function, give it a new name (like `test_aid_2`), and set the `testincome`, `testkids`, and `expected` variables to known values.  You should have one test for each of the bulleted rules above!

#### Running Unit Tests

To run these tests, click the `Testing` toolbar menu icon on the left side of your screen.  Click `Configure Tests`.  Choose the `unittest` option, the `root directory (.)` option, and the `test_*` option: this tells Visual Studio to use the correct unit testing framework library, and what file(s) contain your test cases.

On the left side of your screen, you should see your unit test file.  There is a little run button near the top of this pane: click this and it will run your tests and report any differences in the result.  If your tests fail, you'll be able to see what values your function actually returned for those tests, and adjust your code accordingly.  Re-run your tests until they pass!

To get full credit for this part of the assignment, **you must create enough unit tests so that every block of code you write is covered by at least one test**. In other words, every `if` and `else` statement should be tested by at least one of your test cases, so create a test function with sample values that exercise every part of your code.  

If there is a `testMain` test, you can remove that.  It is only necessary to test the `computeAssistance` function, since `main` just obtains user input and then passes them to the `computeAssistance` function.  So these tests automatically run your function for you without asking for input!  That is why we added the `if __name__ == "__main__"` and `def main()` function code snippets to your code earlier: this makes sure that the unit test framework doesn't run this code and ask you to input income and children values manually!

## What to Turn In

- Submit one ZIP file in the Canvas assignment for this lab, exactly once. Export your project folder to a ZIP file; a ZIP of the wrong folder, several ZIPs or loose files will lose points.
- Files in the ZIP: `FinancialAid.py`, `test_aid.py` and the README.
- Naming: use the file names this page gives. Where the page gives none, name files clearly and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
- Do not include `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), earlier ZIP exports, old or duplicate copies of your files, or passwords and keys.
- This is an individual lab (you may talk with your buddy, but your submission must be your own).

When you're done, write a README for your project, and save all your files, before exporting your project to ZIP.  **In your README, answer any bolded questions presented on this page.**  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program.  If your program requires the user to type something in, describe that here.  If you wrote functions to help solve your problem, what are they, and what do they do?  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?

## References
[^1]: Developed by [Prof. Chris Tralie](https://web.archive.org/web/20231208200024/https://www.ursinus.edu/live/profiles/4502-christopher-j-tralie) and [Prof. Ann Marie Schilling](https://web.archive.org/web/20220815213157/https://www.ursinus.edu/live/profiles/133-ann-marie-v-schilling)
