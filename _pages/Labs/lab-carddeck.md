---
layout: assignment
permalink: /Labs/CardDeck
title: "CS170: Programming for the World Around Us - Deck of Cards"


info:
  coursenum: CS170
  purpose: "A loop that runs inside another loop can build a whole deck of cards. In this lab you practice for loops and range, then use a loop to simulate a year of credit card debt."
  points: 100
  goals:
    - To use iteration to create a nested loop
    - To write conditionals using loop counter variables
    - To establish proper ranges for for loop counters
  rubric:
    - weight: 10
      description: 'Part 1: nested loops'
      preemerging: No loops are used
      beginning: Only one loop is used, or both run the wrong number of times
      progressing: The loops are nested, but one range is off by one
      proficient: A `for` loop over `i` runs 4 times and an inner loop over `j` runs from 2 to 14 inclusive, as the page says
    - weight: 8
      description: 'Part 1: suits'
      preemerging: No suit is set
      beginning: The suit is set once and never changes
      progressing: Three suits are right, or all four are set but one is repeated
      proficient: '`suit` is set to Clubs, Hearts, Diamonds or Spades from the value of `i`, with all four suits reachable'
    - weight: 8
      description: 'Part 1: card names'
      preemerging: No card value is set
      beginning: Only numbers are shown, with no face-card names
      progressing: Most names are right, with one wrong or missing
      proficient: '`card` is Jack for 11, Queen for 12, King for 13 and Ace for 14, and the numeric value for every other `j`'
    - weight: 6
      description: 'Part 1: whole deck printed'
      preemerging: Nothing prints
      beginning: Only part of the deck prints
      progressing: The deck prints with a few cards missing or duplicated
      proficient: Running the program prints the entire 52-card deck, each card with its suit
    - weight: 8
      description: 'Part 2: monthly loop and payment'
      preemerging: There is no Part 2 program
      beginning: The loop runs the wrong number of times, or payments are not asked for
      progressing: The loop runs 12 months, but the payment is not subtracted correctly
      proficient: A separate program loops over 12 months, asks how much was paid by the due date each month, and subtracts it from the prior balance
    - weight: 10
      description: 'Part 2: interest on the original balance'
      preemerging: No interest is computed
      beginning: Interest is attempted with a wrong rate or formula
      progressing: Interest is charged, but on the balance after the payment, or without the check that the balance is above 0
      proficient: When the balance is above 0, 6% interest is charged on the original balance (before the payment), as the page warns, and added to the balance
    - weight: 7
      description: 'Part 2: new charges and running balance'
      preemerging: Spending is not handled
      beginning: Spending is asked for but not added
      progressing: Spending is added, but the balance does not carry correctly from month to month
      proficient: Each month the program asks how much was spent and adds it to the running balance, which carries into the next month
    - weight: 7
      description: 'Part 2: totals reported'
      preemerging: No totals are printed
      beginning: Totals are printed but are not tracked across months
      progressing: One of the two totals is printed, or both are printed with one wrong
      proficient: After the loop, the program prints the total spent over the 12 months and the total interest paid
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
      proficient: A `README` answers every bolded question on the page, describes in a few paragraphs what you did, how and how to use the program (including any input it asks for), and explains each function you wrote; every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: The Part 1 card deck program, the Part 2 credit card debt simulator, and the README'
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
      proficient: Part 1 and Part 2 are separate files, and each file's comments separate its steps; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: 'The variables the page asks for (`i`, `j`, `suit`, `card`) are used, and any other names follow a convention you choose and apply consistently (including the file names)'
    
tags:
  - python
  - iteration
  - conditionals
  
---

## What to Do

We will practice `for` loops in two ways. First, nested loops build a whole deck of cards. Then a loop over twelve months simulates credit card debt.

### Part 1: Card Deck

The `range` function comes in two forms:

- `range(N)` gives every value from `0` to `N-1`.
- `range(start, end)` gives every value from `start` to `end-1`.

Before you code: what does `range(4)` give? What about `range(2, 14)`? Try them in a loop that prints each value. Then think about which `end` you need to include `14`.

Now build the deck.

1. Write a `for` loop that runs 4 times over a variable called `i`.
2. Inside it, write a second loop over a variable called `j`, for every value from `2` to `14` inclusive.
3. In the inner loop, check `i` and set a `suit` variable: `Clubs` for `0`, then `Hearts`, `Diamonds` and `Spades` for the other three values.
4. Check `j` and set a variable `card`: `Jack` for `11`, `Queen` for `12`, `King` for `13` and `Ace` for `14`. For any other value, set `card` to that number.
5. Print the card, with its suit.

When you run it, you should see every card in the "deck." Count them. Is the total what you expect?

Here is an outline:

```python
for i in range(...):
    for j in range(...):
        # set suit from i
        # set card from j
        # print the card and suit
```

### Part 2: Credit Card Debt Simulator

In a separate program, we simulate 12 months of a credit card. Each month goes like this:

1. Ask how much the user paid off by the due date, and subtract it from their prior balance.
2. If their balance is greater than 0, charge an interest rate of 6% on their **original** balance (the balance before this month's payment). Do not subtract the payment first. Save the old balance in a separate variable, or add the interest before you subtract the payment.
3. Ask how much the user spent on the card this month, and add it to their running balance. Then repeat for the next month.

For example, suppose the prior balance is $1,000 and the user pays $200. Interest is 6% of the original $1,000, which is $60 (not 6% of $800). If they then spend $100, the new balance is $800 + $60 + $100 = $960.

After the 12 months, print how much money they spent in total, and how much they paid in interest. You need extra variables for these two running totals, and they must start at 0 before the loop.

Here is an outline:

```python
# Start the balance and both running totals at 0

# Loop over 12 months
#    ask for the payment, subtract it from the balance (keep the old balance somewhere!)
#    if the balance is greater than 0, charge 6% interest on the original balance
#    ask for new spending, and add it to the balance
#    update the running totals

# After the loop, print the total spent and the total interest paid
```

## What to Turn In

1. Submit one ZIP file in the Canvas assignment for this lab, exactly once. Export your project folder to a ZIP file. A ZIP of the wrong folder, several ZIPs or loose files costs points.
2. Put these files in the ZIP: the Part 1 card deck program (for example `carddeck.py`), the Part 2 credit card debt simulator (for example `creditdebt.py`) and the README.
3. Choose clear file names and use the same convention throughout. The ZIP takes the name of your project folder, so name the folder clearly too.
4. Leave out `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), earlier ZIP exports, old copies of your files, and passwords or keys.
5. Write the README before you export. Say in a few paragraphs what you did and how, and say how to run each program, including what it asks the user to type.

This is an individual lab. You may talk with your buddy, but your submission must be your own.

## Self-Check

- [ ] The card deck program prints the whole deck, with the right suit and card names.
- [ ] The debt simulator loops over 12 months, and charges interest on the original balance.
- [ ] I tested the simulator with the example above and got $960.
- [ ] The simulator prints the total spent and the total interest paid.
- [ ] Every file has a comment or docstring, and the code is indented with four spaces.
- [ ] My README explains how to run each program.
- [ ] My ZIP opens, holds only the files above, and I submitted it once.
