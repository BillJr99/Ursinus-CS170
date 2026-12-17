---
layout: assignment
permalink: /Assignments/MiniCrypto
title: "CS170: Programming for the World Around Us - Mini RSA Cryptography"


info:
  coursenum: CS170
  points: 100
  goals:
    - To implement mathematical theory in the Python programming language
    - "To implement algorithms that iterate over characters in a text variables"
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: Plan
        one: No plan yet
        two: 'A plan with gaps: some steps, but not how you will test them'
        three: 'A clear plan in the README: the steps, the data you need, and how you will check it works'
      - description: Working start
        one: No key program runs yet
        two: A key program runs but does not compute `E` and `D`
        three: A key program reads `A` and `B`, computes `C` and `M`, and prints `E`, `D` and `C`
      - description: Questions for feedback
        one: No questions or notes
        two: A question or blocker is described, but not what you tried
        three: Specific questions about what is hard, with what you already tried
      - description: Submitted on time
        one: The draft is 3 or more days late, or never submitted
        two: The draft is 1 to 2 days late
        three: The draft is submitted by its due date
      - description: Documentation
        one: There is no README or notes, and the code has no comments
        two: Some notes or comments exist, but they leave out how to run the draft or what is still unfinished
        three: A README or notes say what works, what does not work yet and how to run the draft, and each section written so far has comments
      - description: Files and organization
        one: The draft is not on GitHub, or the repository is missing files or cluttered
        two: The draft is pushed, but one expected file is missing or one stray item (such as `__pycache__` or an old copy) is present
        three: The draft is pushed to the GitHub Classroom repository with the files written so far, in a clear layout, with nothing extraneous
      - description: Naming
        one: 'Names ignore the names the assignment specifies, or are single letters or defaults such as `untitled.py`'
        two: 'Mostly consistent names, with one wrong required name or one name that breaks your convention'
        three: 'Every name the assignment specifies is used exactly, and all other names follow a reasonable convention of your choosing, applied consistently; commit messages describe each change'
  rubric:
    - weight: 6
      description: Key generation inputs
      preemerging: The program does not read the primes
      beginning: A and B are typed in but not stored under the named variables, or are not prime
      progressing: A and B are read, but they are hard-coded in one place, or the 2 to 3 digit limit is not respected
      proficient: The key program asks for two primes A and B from the keyboard, each 2 or 3 digits, and stores them in variables `A` and `B`
    - weight: 6
      description: C and M computed
      preemerging: Neither `C` nor `M` is computed
      beginning: '`C` or `M` is computed with the wrong formula'
      progressing: '`C` and `M` are right, but nothing checks that C covers all characters'
      proficient: '`C = A * B` is computed and is larger than 127 (or 255 for extended characters), and `M = (A - 1) * (B - 1)` is computed and printed or checked against the totient'
    - weight: 9
      description: Public and private key computed
      preemerging: Neither `E` nor `D` is computed
      beginning: '`E` is computed but `D` is not, or `D` is wrong'
      progressing: '`E` and `D` are computed and printed, but one has an error for some inputs (for example `E` shares a factor with `M`)'
      proficient: '`E` is co-prime to `M` (using `coprime`), `D` is the modular inverse of `E`, and the program prints `E`, `D` and `C`; the decryption round trip proves the pair works'
    - weight: 9
      description: Encryption program
      preemerging: There is no encryption program
      beginning: The program reads a character but the encrypted number is wrong
      progressing: The program encrypts, but uses the wrong key (for example your own `C`) or only handles one fixed character
      proficient: A separate program reads a classmate's `E` and `C`, reads one character, converts it with `ord()`, and prints the encrypted number (`ord ** E % C`)
    - weight: 9
      description: Decryption program
      preemerging: There is no decryption program
      beginning: The program applies a formula but prints a number or the wrong character
      progressing: The program decrypts, but fails for some characters or uses the wrong `C`
      proficient: A separate program reads an encrypted number, applies your private key `D` with your own `C`, and prints the original character with `chr()`; a character encrypted with your public key decrypts back to itself
    - weight: 9
      description: Cracking program
      preemerging: There is no cracking program
      beginning: The program factors `C` but does not reach `D`
      progressing: The program recovers `D` for small values but not in general, or does not report whether it matched
      proficient: A program takes a public key `E` and `C`, factors `C` into A and B, computes `M` and `D`, and prints the recovered private key; the README says whether it matched
    - weight: 6
      description: README questions
      preemerging: The questions are not answered
      beginning: One question is answered, vaguely
      progressing: Both questions are addressed, but one answer is incomplete
      proficient: The README answers the bolded question about encrypting with a private key (anyone can decrypt it, which proves who sent it) and why cracking real keys is hard (huge primes make factoring slow)
    - weight: 8
      description: Code quality, indentation and spacing
      preemerging: Pylint was not run and the code is not consistently indented, is hard to read, or is full of unused and dead code
      beginning: Many pylint warnings remain, or indentation and spacing are inconsistent in several places and hurt readability
      progressing: A few pylint warnings remain (for example an unused variable or a long line), or one place has inconsistent indentation or spacing
      proficient: Pylint reports no significant warnings (or any left are explained in a comment); code is indented with four spaces throughout, with spacing around operators and blank lines between functions; no unused variables, unused imports or dead code
    - weight: 5
      description: Submitted on time
      preemerging: Final work arrives 5 or more days late (the deliverable closes 10 days after its due date), or is never submitted
      beginning: Final work arrives 2 to 4 days late
      progressing: Final work arrives 1 day late (10% late penalty tier)
      proficient: Final work is submitted on or before the due date and time
    - weight: 4
      description: Submission logistics
      preemerging: Nothing is pushed, the repository is empty, or its address does not open
      beginning: 'The work is on GitHub but not as directed: the repository was not created from the Classroom link, work is split across more than one repository, or the final version exists only on the computer'
      progressing: 'The final work is pushed and visible, with one minor slip: for example a last change was committed but not pushed until after the check, or a link in the README is broken'
      proficient: The repository was created from the GitHub Classroom link, the final work is pushed, it is visible on github.com in a browser, and there is exactly one submission (no duplicate repositories or forks)
    - weight: 5
      description: Documentation
      preemerging: There is no README (or it is blank or only a template) and the code has no comments
      beginning: 'The README or comments are thin: they restate the code line by line, leave out how to run the program, or leave several functions undocumented'
      progressing: The README and comments are present and mostly complete, with one gap such as one undocumented function or one missing README item
      proficient: A `README.md` answers every bolded question on the page, describes in a few paragraphs what you did and how, says how to install what is needed and run each program, and explains each function you wrote; every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: Every Python program for key generation, encryption, decryption and cracking, and `README.md`'
    - weight: 3
      description: Nothing extraneous
      preemerging: The submission is mostly clutter, or includes a virtual environment, large unrelated downloads, or a password or key
      beginning: Several stray items clutter the submission, such as editor settings, a virtual environment, or multiple old versions of the same program
      progressing: One or two stray items are included, such as a `__pycache__` folder or one old copy of a file
      proficient: 'No extra files: no build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), or large downloaded data, no duplicate or old copies of files, no passwords or keys'
    - weight: 3
      description: Organization
      preemerging: There is no discernible structure; everything is in one place with no order
      beginning: 'The layout is confusing: files are scattered, sections are out of order, or formatting changes from file to file'
      progressing: The layout is mostly clear, with one file in an odd place or one section out of order
      proficient: One program per step (or one clearly sectioned file), with `totient` and `coprime` defined once and reused; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'The key values use the names `A`, `B`, `C`, `D`, `E`, `M` from the page, and any other names follow a reasonable convention of your choosing, applied consistently (including the program file names); commit messages describe each change'
    - weight: 10
      description: Use of first-draft feedback
      preemerging: No sign that the first-draft feedback was read, and the revision does not mention it.
      beginning: The feedback is mentioned, but the revision changes little.
      progressing: The revision changes things in response to the feedback, and a short note says what changed and why.
      proficient: The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why.
tags:
  - python
  - math
  - cryptography
  
---

## Purpose

Every time you shop online, send a private message, or log into a website, cryptography like the RSA algorithm you'll build here keeps your information safe from eavesdroppers.  In this assignment, you will implement a miniature version of that real-world system in Python: you'll generate your own public and private keys, exchange secret messages with your classmates, and even see for yourself why small keys can be cracked - and why real keys are hundreds of digits long.  Along the way, you'll practice translating mathematical formulas into code and iterating over the characters of a text message.

This assignment is adapted from Prof. Mongan's assignments in communications and introductory cryptography \[[^1], [^2], [^3]\], and from the CS Unplugged Public Key Encryption lesson module \[[^4]\].

[^1]: William M. Mongan. 2012. An integrated introduction to network protocols and cryptography to high school students (abstract only). In Proceedings of the 43rd ACM technical symposium on Computer Science Education (SIGCSE ’12). Association for Computing Machinery, New York, NY, USA, 664. DOI:[https://doi.org/10.1145/2157136.2157364](https://doi.org/10.1145/2157136.2157364)
[^2]: William M. Mongan. 2011. Networking Applications, Protocols, and Cryptography with Java. Google CS4HS Workshop at the University of Pennsylvania, Philadelphia, PA.
[^3]: William M. Mongan. 2012. Networking Applications, Protocols, and Cryptography with Java. Tapia Workshop at the University of Pennsylvania, Philadelphia, PA.
[^4]: Bell, Witten, and Fellows. 1998. Computer Science Unplugged - Public Key Encryption. Available at [https://classic.csunplugged.org/public-key-encryption/](https://classic.csunplugged.org/public-key-encryption/)

## Getting Started with GitHub

Accept the assignment invitation using the GitHub Classroom link, and clone your repository to your computer to get started.  As you work, commit your changes early and often with meaningful messages, and push them before the deadline: your latest pushed commit is what is graded.  If this is new to you, the [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module) modules walk you through it step-by-step.

Your Code Quality score is informed by pylint: see the [Code Quality and Linting module](../Modules/Pylint/Module) for how to run it and read its output.

## Step 1: Encrypting Characters Using A Public/Private Key that We Create

### Identify Two Prime Numbers from which to Calculate our Public and Private Key
Write a function to generate a public and private key pair and print these to the screen.  

A number N is prime if no number from 2 to N-1 divides evenly into it.  In mathematical terms, we write: <span>\\((N (mod \; k)) \ne 0\\)</span> for all <span>\\(k \in [2, N-1]\\)</span>, but we just mean that no number has a remainder when divided into N (that is, the modulus is never 0), and thus N is prime.  We need two prime numbers to form our keys.

The larger the prime numbers, the harder it is to break your key.  We'll explore this later, but the idea is that it is very easy to figure out that 21 has two prime factors (7 and 3), but much harder to factor larger numbers because you basically have to try every possibility.  In practice, prime numbers that are hundreds of digits long are not uncommon!  The community is actively searching for larger prime numbers to improve the secrecy of the key.   For our program, prime numbers between about 17 and 997 are sufficient.  We want to be able to encrypt every character in the standard western keyboard set, and the [ASCII Table](https://www.rapidtables.com/code/text/ascii-table.html) provides for 127 such characters.  Extensions to the ASCII table support additional characters and character sets, so really we should plan on much larger keys, but this is usually not a concern since we want to use large prime numbers to form our keys, anyway.  Go ahead and choose two prime values from [this list](https://en.wikipedia.org/wiki/List_of_prime_numbers).

Once you generate those prime numbers (let's call them A and B), you can generate your public key (E, C) and private key (D, C).  Recall that the value C is shared between the public and private key, and that E and C are made available to others so that they can encrypt data to you.  Your private key (D, C) is needed to decrypt those values, so you must keep the value D a secret!

### Generate a Public/Private Key Pair
These prime numbers are not actually your keys, but rather, we will use these prime numbers to generate a public and private key value that are inverses of each other.

To generate your public key:

1. Choose two prime numbers A and B.  Make these prime numbers at least 2 digits in length, but no more than 3 digits.  In practice, the values are much larger, but this is a demonstration.  You've done this already!  Ask the user to input these values from the keyboard and assign them to variables called `A` and `B`.
2. Compute <span>\\(C = AB\\)</span>.  Since the ASCII table contains 128 entries (numbered 0 through 127), C should be larger than 127, so that all these characters can be represented.  If you send messages with characters from the extended ASCII table, C should be greater than 255.
3. Compute <span>\\(M = \phi(C)\\)</span> by computing `(A-1)*(B-1)`.  <span>\\(\phi\\)</span> is known as [Euler's Totient Function](https://en.wikipedia.org/wiki/Euler%27s_totient_function), a mathematical function with properties that enable us to ensure that the public and private key are inverses of one another.  When `C` is the product of two prime numbers (as ours is), you can simply calculate `(A-1)*(B-1)`, which is much faster than computing it manually as we would for other values.  
 
However, you can compute it by calling `totient(C)` from a Python program, assuming you have imported this library: `from sympy.ntheory.factor_ import totient`.  Additionally, you could write your own totient function using a loop:
```python
def totient(n):
  answer = 1

  for i in range(2, n):
    if math.gcd(n, i) == 1:
      answer = answer + 1

  return answer
```

Verify that your totient of `C` is equal to `(A-1)*(B-1)` by printing both values to the screen!
4. Compute E, a value co-prime to M.  The `coprime(X)` function can help you do this, and you can copy it into your program.
5. Compute D, the modular inverse of <span>\\(E (mod \; M)\\)</span>.  The formula to compute the modular inverse uses the Euler's Totient function that we saw earlier, and is: <span>\\(E^{\phi(M)-1} (mod M)\\)</span>.  Recall that the `**` operator will raise to an exponent, and the `%` operator will compute the modulus.

Here is a `coprime` function that you can paste into your program and use:
```python
def coprime(M):
  result = 2 * M + 1001 # int(random.uniform(M, 2*M))

  while math.gcd(M, result) != 1:
    result = result + 1

  return result
```

Print `E`, `D`, and `C` to the screen.  All the other variables are no longer needed!  

`E` and `C` make up your public key.  You can share these values with the world.  `D` is your private key, and will be used to invert the values people encrypt to you back to their original message.  Share `E` and `C` on the discussion board for others to see!

## Step 2: Communicating Secret Messages to a Classmate Using Only Their Public Key
Now, create a new file, and write a program to input your classmate's public key.  You can exchange keys via the discussion board.  Ask the user to enter a character on the keyboard.  To convert this to its ASCII numeric value, you can create a variable whose value is `ord(x)`, where `x` is the character variable value you just obtained from the user.  Run your program and enter characters, one by one, to obtain their encrypted values.  

The formula to encrypt a value is:

<span>\\(x^{E} (mod C)\\)</span>

Post those encrypted values on the board to your classmate so they can decrypt your message.  The idea is that no one can decrypt these values unless they know the value of `D`, which only your buddy knows!  

## Step 3: Receiving and Decrypting a Message from Your Partner Using Your D and C Key Values

Similarly, create another program, and this time, accept your own private key (D and C) as parameters.  Input a numeric value (that you received from a classmate).  You can use the `int()` function to convert the input to a numeric value, and then use `chr()` to convert it from its ASCII value to the corresponding letter.  

The formula to decrypt is:

<span>\\(x^{D} (mod C)\\)</span>

Print that to the screen.  It should be the message intended for you!  Post the result to the message board, and when someone posts your message, let them know if they decrypted it correctly!

**Notice that you always encrypt with the public key, and always decrypt with the private key.  But notice that the formulas are symmetrical, and invert one another!  What do you think would happen if you encrypt something with your own private key.  Who could decrypt it?  Why might you ever want to do this (hint - what information do you know if you are able to decrypt something that was encrypted with a particular person's public key)?**

## Step 4: Cracking a Public Key to Calculate the Private Key
Because we used small key values, it is actually possible to recover someone's private key from their public key.  It is important to choose a key that is so large that this is computationally infeasible!  In our example, the keys were small, and so it is rather easy to do.

To compute the private key that goes with a public key, recall the formula:

<span>\\(E^{\phi(M)-1} (mod M)\\)</span>

You know `E`, but you don't know `M`.  What is the formula for `M`?  It is the Euler's Totient of `C`.  You do know the value of `C`, so using Part 1 as a guide, compute the Totient of `C`, call that value `M`, and use that to compute `D` using the formula above.  The larger the key, the longer this will take, but the code and the math are the same regardless.  

Display on the screen, and then post, the private key of your buddies to the discussion board too - and confirm with one another if you got it right!

## Summary

As a summary, here is what to do.  You might want to write a separate program (file) for each of these steps, all committed to the same GitHub repository.  It's up to you!

- Generate a key to share with the class.  Share your `E` and `C` public key with the class, but keep your `D` private key value a secret that you will use later!
- Use someone else's public key (`E` and `C`) to encrypt a secret message to them, one character at a time.  Share your encrypted numeric values with that person.
- When someone shares a message with you, use your own private key (`D` and `C`) to decrypt them to characters, one by one, and print them to the screen.  What message did you get?  Note that this `C` is different than the one you used to encrypt something to your classmate in the prior step: you used their `C` value instead!  Here, you are using your own value of `C`.
- Take someone's public key (`E` and `C`) and compute `M` and `D` from it.  Did it match their private key?  Why is this hard to do with actual public keys on the internet?

## What to Turn In

- Submit by pushing your work to the repository GitHub Classroom created for this assignment. Your latest pushed commit before the deadline is graded, so there is no ZIP file and nothing else to upload. If Canvas posts a link for this assignment, you may also paste your repository URL there to confirm.
- Files in the repository: every Python program for key generation, encryption, decryption and cracking (for example `keygen.py`, `encrypt.py`, `decrypt.py`, `crack.py`), and `README.md`.
- Naming: use the file and function names this page gives. Where the page gives none, name files clearly and use the same convention throughout.
- Do not include build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), old or duplicate copies of your files, or passwords and keys. Add a `.gitignore` file to your repository so these stay out.
- This is an individual assignment: you submit your own repository.

When you're done, write a `README.md` file in your repository, save all your files, and commit and push everything (all of your Python programs and your README) to GitHub.  There is no need to export your project to ZIP: your pushed repository is your submission, and your latest pushed commit before the deadline is what will be graded.  If a Canvas submission link is posted, you may also paste your repository's URL there as a secondary confirmation.  **In your README, answer any bolded questions presented on this page.**  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program.  If your program requires the user to type something in, describe that here.  If you wrote functions to help solve your problem, what are they, and what do they do?  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?

## Before You Submit: Self-Check

Before you submit, walk through this checklist - if you can check every box, you're in great shape!

- [ ] Each program runs from top to bottom without errors when I run it fresh.
- [ ] My key-generation program reads two primes and prints `E`, `D`, and `C`, and it verifies that the totient of `C` equals `(A-1)*(B-1)`.
- [ ] My encryption program converts a typed character with `ord()` and prints its encrypted value using my classmate's public key.
- [ ] My decryption program takes an encrypted number, applies my private key, and prints the original character with `chr()` - I tested that a character I encrypt decrypts back to itself.
- [ ] My Step 4 cracking program recovers a private key `D` from a public key `E` and `C`.
- [ ] I ran my code through pylint and addressed the warnings (see the [Code Quality and Linting module](../Modules/Pylint/Module)).
- [ ] Every function (including `totient` and `coprime`) has a comment or docstring explaining its purpose, inputs, and output.
- [ ] My `README.md` answers the bolded question and explains how to run each program.
- [ ] I committed AND pushed my work to GitHub, and I can see my final version on github.com in my browser.

## A Note About Export Controls

Some governments, including the United States, have [export controls on cryptographic technologies](https://en.wikipedia.org/wiki/Export_of_cryptography_from_the_United_States). 
