---
layout: assignment
permalink: /Assignments/MiniCrypto
title: "CS170: Programming for the World Around Us - Mini RSA Cryptography"


info:
  coursenum: CS170
  purpose: "Every time you shop online, send a private message or log into a website, cryptography like RSA keeps your information safe from eavesdroppers. Here you build a miniature RSA in Python: you make your own keys, swap secret messages with classmates, and see why small keys can be cracked and why real keys are hundreds of digits long."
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
        one: Submitted two or more days late, or not at all.
        two: Submitted up to one day late.
        three: Submitted on or before the due date and time.
      - description: Documentation
        one: There is no README or notes, and the code has no comments
        two: Some notes or comments exist, but they leave out how to run the draft or what is still unfinished
        three: A README or notes say what works, what does not work yet and how to run the draft, and each section written so far has comments
      - description: Files and organization
        one: The draft is not on GitHub, or the repository is missing files or cluttered
        two: The draft is pushed, but one expected file is missing or one stray item (such as `__pycache__` or an old copy) is present
        three: The draft is pushed to the GitHub Classroom repository with the files written so far, in a clear layout, with nothing extraneous
      - description: Naming
        one: 'Names do not match what the assignment specifies, or are single letters or defaults such as `untitled.py`'
        two: 'Mostly consistent names, with one wrong required name or one name that breaks your own convention'
        three: 'Every name the assignment specifies is used exactly, and all other names follow a convention you choose and apply consistently; commit messages describe each change'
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
      preemerging: Not submitted before it closes, 10 days after the due date.
      beginning: Submitted two or more days late, before it closes. The 10% per day late penalty also applies.
      progressing: Submitted up to one day late. The 10% late penalty also applies.
      proficient: Submitted on or before the due date and time.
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
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: 'The key values use the names `A`, `B`, `C`, `D`, `E`, `M` from the page, and any other names follow a convention you choose and apply consistently (including the program file names); commit messages describe each change'
    - weight: 10
      description: Revision from the first draft
      preemerging: No sign that the first-draft feedback was read, and the revision does not mention it.
      beginning: The feedback is mentioned, but the revision changes little.
      progressing: The revision changes things in response to the feedback, and a short note says what changed and why.
      proficient: The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why.
tags:
  - python
  - math
  - cryptography
  
---

This assignment is adapted from Prof. Mongan's assignments in communications and introductory cryptography \[[^1], [^2], [^3]\], and from the CS Unplugged Public Key Encryption lesson module \[[^4]\].

## What to Do

You will write four small programs: one makes keys, one encrypts, one decrypts and one cracks a key. You might put each in its own file, all in the same GitHub repository. It is up to you.

### Part 0: Set Up GitHub

1. Accept the assignment with the GitHub Classroom link and clone your repository. Your instructor gives the link for this term with the assignment.
2. Commit early and often with a message that says what changed, and push before the deadline. Your latest pushed commit is what we grade.
3. New to Git? The [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module) modules walk through it.
4. We also run pylint on your code. The [Code Quality and Linting module](../Modules/Pylint/Module) shows how to run it and read its output.

### Part 1: Make a Key Pair

Our idea: share a public key with everyone, and keep a private key that only you know. Anyone can lock a message with your public key, but only your private key can unlock it.

We start with two prime numbers. A number N is prime if no number from 2 to N-1 divides evenly into it. In math, <span>\\((N (mod \; k)) \ne 0\\)</span> for all <span>\\(k \in [2, N-1]\\)</span>. In words: dividing any of those numbers into N always leaves a remainder.

Why does size matter? It is easy to see that 21 has two prime factors (7 and 3). It is much harder to factor a large number, because you basically have to try every possibility. In practice, primes are hundreds of digits long, and people are still searching for larger ones to keep keys secret. For our program, primes between about 17 and 997 are enough.

We also need the key to cover every character on a standard western keyboard. The [ASCII Table](https://www.rapidtables.com/code/text/ascii-table.html) has 128 entries (numbered 0 through 127). Extensions of ASCII support more characters, so real keys need to be much larger, but large primes give us that anyway.

Write a program that builds your keys, step by step. The primes are not the keys. We use them to make a public and a private value that undo each other.

1. Pick two primes A and B from [this list](https://en.wikipedia.org/wiki/List_of_prime_numbers). Make each at least 2 digits and no more than 3. Ask the user to type them in, and store them in variables called `A` and `B`.
2. Compute <span>\\(C = AB\\)</span>. C must be larger than 127 so every ASCII character fits. If you want extended ASCII characters, C must be larger than 255.
3. Compute <span>\\(M = \phi(C)\\)</span>. The symbol <span>\\(\phi\\)</span> is [Euler's Totient Function](https://en.wikipedia.org/wiki/Euler%27s_totient_function). It has properties that make the public and private keys inverses of each other. Since C is a product of two primes, you can compute it quickly as `(A-1)*(B-1)`.
4. Check your work. You can also get the totient by calling `totient(C)` after `from sympy.ntheory.factor_ import totient`, or by writing your own function with a loop (this one needs `import math`):

   ```python
   def totient(n):
     answer = 1

     for i in range(2, n):
       if math.gcd(n, i) == 1:
         answer = answer + 1

     return answer
   ```

   Print both `totient(C)` and `(A-1)*(B-1)`. Predict: will they match?
5. Compute E, a value co-prime to M. Paste this `coprime` function into your program and call it:

   ```python
   def coprime(M):
     result = 2 * M + 1001 # int(random.uniform(M, 2*M))

     while math.gcd(M, result) != 1:
       result = result + 1

     return result
   ```

6. Compute D, the modular inverse of E modulo M. Its formula uses the totient again: <span>\\(E^{\phi(M)-1} (mod M)\\)</span>. The `**` operator raises to a power, and `%` computes the remainder.
7. Print `E`, `D` and `C`. You do not need the other variables any more.

`E` and `C` are your public key. Post them on the discussion board for everyone. `D` and `C` are your private key. Keep `D` a secret!

### Part 2: Encrypt a Message

1. In a new file, ask the user for your classmate's public key (`E` and `C`). You can swap keys on the discussion board.
2. Ask for one character. Convert it to its ASCII number with `ord(x)`, where `x` is the character.
3. Encrypt it with this formula, using your classmate's `E` and `C`:

   <span>\\(x^{E} (mod C)\\)</span>

4. Print the result. Run the program once per character of your message.
5. Post the encrypted numbers on the board for your classmate. No one can decrypt them without `D`, which only your classmate knows.

### Part 3: Decrypt a Message

1. In another new file, ask for your own private key (`D` and `C`) and for one number you received. Use `int()` to convert what the user types.
2. Decrypt it with this formula, using your own `D` and `C`:

   <span>\\(x^{D} (mod C)\\)</span>

3. Convert the result back to a letter with `chr()`, and print it. It should be the message meant for you!
4. Post what you decrypted on the board. When someone decrypts your message, tell them whether they got it right.

Note: this `C` is your own, not the classmate's `C` from Part 2.

**You always encrypt with the public key and decrypt with the private key, but the formulas are symmetrical and undo each other. What do you think would happen if you encrypted something with your own private key? Who could decrypt it? Why might you ever want to do this? (Hint: what do you know if you can decrypt something that was encrypted with a particular person's public key?)** Answer this in your README.

### Part 4: Crack a Key

Small keys can be cracked. Given someone's public key, you can recover their private key. Real keys are large enough that this is computationally infeasible.

1. In a new file, ask for a public key (`E` and `C`).
2. Recall the private key formula: <span>\\(E^{\phi(M)-1} (mod M)\\)</span>. You know `E`, but not `M`. What is the formula for `M`? (Hint: it uses `C`.)
3. Using Part 1 as a guide, compute `M`, then compute `D`. The larger the key, the longer this takes, but the code and the math are the same.
4. Print `D`. Post your buddies' private keys on the discussion board too, and confirm with each other whether you got them right.

Did your `D` match theirs? **Why is this hard to do with real public keys on the internet?** Answer this in your README.

## What to Turn In

1. Push your work to the repository GitHub Classroom created for you. Your latest pushed commit before the deadline is graded, so there is no ZIP file and nothing else to upload. If Canvas posts a link, you may also paste your repository URL there to confirm.
2. Put these files in the repository: every Python program for key generation, encryption, decryption and cracking (for example `keygen.py`, `encrypt.py`, `decrypt.py`, `crack.py`) and `README.md`.
3. Choose clear names and use the same convention throughout.
4. Leave out build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), old copies of your files, and passwords or keys. A `.gitignore` file keeps these out.
5. Write the `README.md`. Answer both bolded questions, say in a few paragraphs what you did and how, and say how to run each program, including what it asks the user to type. Describe each function you wrote (such as `totient` and `coprime`): what would you have wished to know if another student had given it to you?
6. Submit a first draft by its due date too, by pushing what you have. You will get feedback to use in your final draft.

This is an individual assignment.

## Self-Check

- [ ] Each program runs from top to bottom without errors on a fresh run.
- [ ] My key program reads two primes, prints `E`, `D` and `C`, and checks that the totient of `C` equals `(A-1)*(B-1)`.
- [ ] My encryption program turns a typed character into a number with `ord()` and prints its encrypted value using my classmate's public key.
- [ ] My decryption program applies my private key and prints the original character with `chr()`. A character I encrypt decrypts back to itself.
- [ ] My cracking program recovers a private key `D` from a public key `E` and `C`.
- [ ] I ran pylint and addressed the warnings.
- [ ] Every function has a comment or docstring giving its purpose, inputs and output.
- [ ] My `README.md` answers both bolded questions and explains how to run each program.
- [ ] I committed and pushed my work, and I can see my final version on github.com.

## A Note About Export Controls

Some governments, including the United States, have [export controls on cryptographic technologies](https://en.wikipedia.org/wiki/Export_of_cryptography_from_the_United_States).

## References

[^1]: William M. Mongan. 2012. An integrated introduction to network protocols and cryptography to high school students (abstract only). In Proceedings of the 43rd ACM technical symposium on Computer Science Education (SIGCSE ’12). Association for Computing Machinery, New York, NY, USA, 664. DOI:[https://doi.org/10.1145/2157136.2157364](https://doi.org/10.1145/2157136.2157364)
[^2]: William M. Mongan. 2011. Networking Applications, Protocols, and Cryptography with Java. Google CS4HS Workshop at the University of Pennsylvania, Philadelphia, PA.
[^3]: William M. Mongan. 2012. Networking Applications, Protocols, and Cryptography with Java. Tapia Workshop at the University of Pennsylvania, Philadelphia, PA.
[^4]: Bell, Witten, and Fellows. 1998. Computer Science Unplugged - Public Key Encryption. Available at [Kid Krypto (PDF)](https://raw.githubusercontent.com/uccser/cs-unplugged-classic/90578e4130f6ee9e53e20d551dec7512ad48296b/static/documents/activities/public-key-encryption/unplugged-18-public_key_encryption_0.pdf)
