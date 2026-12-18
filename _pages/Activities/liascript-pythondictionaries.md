<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythondictionaries.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Dictionaries in Python

A list finds things by position. A dictionary finds things by name. Today we look things up the way we do in a phone book.

**By the end of today you can:**

- Create a dictionary and add, update and look up pairs
- Check whether a key exists before you use it
- Loop over a dictionary's keys and values
- Count things with a dictionary
- Choose between a list and a dictionary

<details><summary>Speaker notes</summary>

You already know lists, loops and `if`. Nothing today is new syntax for those. Dictionaries are the tool you reach for when the thing you know is a label, like a name or a course number, and the thing you want is what goes with it.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Data maps | Compare a phone book and a dictionary |
| Pairs | Create, update and look up pairs; check keys with `in` |
| Loops | Visit every pair |
| Counting | Trace the counting pattern, then change it |
| Wrap-up | Nested dictionaries and list or dictionary choices |

**Do:** Move to your team. Have a Python editor open, and run every example before you discuss it.

<details><summary>Speaker notes</summary>

Run each example on your own machine before we talk about it. Tracing on paper counts as running it. After class, the practice deck has four exercises with solutions you can reveal when you are ready.

</details>

## Data Maps

<a title="Larousse / Public domain" href="https://commons.wikimedia.org/wiki/File:Nouveau_Dictionnaire_Larousse_page.JPG"><img width="360" alt="Nouveau Dictionnaire Larousse page" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Nouveau_Dictionnaire_Larousse_page.JPG"></a>
<a title="© 2010 by Tomasz Sienicki [user: tsca, mail: tomasz.sienicki at gmail.com] / CC BY (https://creativecommons.org/licenses/by/3.0)" href="https://commons.wikimedia.org/wiki/File:Telefonbog_ubt-1.JPG"><img width="360" alt="Telefonbog ubt-1" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Telefonbog_ubt-1.JPG"></a>

A phone book and a dictionary both let you use one piece of data to find another. In computing, we say they **map** keys to values.

**Discuss:**

- When you look something up in each of them, what are you looking up, and what are you looking *for*? What are the data types?
- How are the data organized, and what part of the data is organized that way?
- A phone book maps ______ to ______, and a dictionary maps ______ to ______. Which is the key and which is the value in each?

**Do:** Write your answers on the board so the other teams can compare.

<details><summary>Speaker notes</summary>

You would never read a phone book from the top until you hit your friend's name. You use what you know, their name, to jump to what you want, their number. That jump is a lookup. In Python the structure is a dictionary: a collection of key-value pairs. Keys are unique, like names in a phone book. Many keys may share one value.

</details>

## Dictionary or List?

A list numbers its elements for you: index 0, 1, 2. A dictionary lets *you* pick the labels.

- Use a **list** when the data is a numbered sequence and the position matters.
- Use a **dictionary** when you look things up by a meaningful label, such as `courses["CS170"]`.
- Use a **dictionary** when you do not know ahead of time which items will show up, because you can add keys as you find them.

**Discuss:** You store the readings from a sensor, one every second. List or dictionary? You store each student's favorite color by name. List or dictionary? Why?

**Do:** Make up one more example of each and share it with the next team.

<details><summary>Speaker notes</summary>

The question to ask yourself is always: how will I look things up? By position, use a list. By label, use a dictionary. We will come back to this choice at the end.

</details>

## Creating a Dictionary and Adding Pairs

We write a dictionary with *curly* braces `{}`. We can start empty and add pairs, or write the pairs inside the braces with a colon between each key and its value.

<!-- run: id=cs170-activity-pythondictionaries-1 viz=env -->
```python
phonebook = {}                     # an empty dictionary
phonebook["Taylor"] = "555-1234"   # add a key-value pair
phonebook["Jordan"] = "555-9876"   # add another
print(phonebook)

# or, all at once:
menu = {"coffee": 3, "bagel": 2, "muffin": 4}
print(menu)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythondictionaries-1) <!-- code-viz link -->

**Discuss:** What do you think happens if you assign to a key that is *already* in the dictionary?

**Do:** Run it. Then add one more pair to `phonebook` and print it again.

<details><summary>Speaker notes</summary>

Adding a pair looks like assigning to a list index, except the index is a key we made up. Curly braces make a dictionary, square brackets make a list. Mixing those up is the most common slip today. Let teams guess about the repeated key before the next slide answers it.

</details>

## Looking Up and Updating Values

To look up a value, put the key in square brackets. To update a value, assign to that key again.

<!-- run: id=cs170-activity-pythondictionaries-2 viz=env -->
```python
menu = {"coffee": 3, "bagel": 2, "muffin": 4}

print("A bagel costs ${}".format(menu["bagel"]))

menu["coffee"] = 4          # the price of coffee went up!
menu["tea"] = 2             # a brand new key: this ADDS a pair

print(menu)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythondictionaries-2) <!-- code-viz link -->

Both assignments use the same syntax. Python checks whether the key already exists: if it does, the value is *replaced*, and if it does not, a pair is *added*.

**Discuss:** What will `menu["pizza"]` do? How would you avoid that?

**Do:** Predict the printed dictionary, then run the code. Then try `print(menu["pizza"])` and read the error.

<details><summary>Speaker notes</summary>

Keys are unique, so assigning to an existing key replaces the value. It never makes a second copy. A missing key stops the program with a KeyError, the dictionary cousin of the list's IndexError. Next slide gives us a way to ask first.

</details>

## Checking Membership with `in`

`key in dictionary` is `True` if the key is present and `False` if it is not.

<!-- run: id=cs170-activity-pythondictionaries-3 viz=env -->
```python
menu = {"coffee": 3, "bagel": 2, "muffin": 4}

if "pizza" in menu:
    print("Pizza costs ${}".format(menu["pizza"]))
else:
    print("Sorry, we don't sell pizza.")

print("coffee" in menu)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythondictionaries-3) <!-- code-viz link -->

**Watch out:** `in` checks the *keys*, not the values.

**Discuss:** What does `3 in menu` print, and why?

**Do:** Run it, then check your prediction for `3 in menu` in a new line.

<details><summary>Speaker notes</summary>

The check protects us from the KeyError. Say it out loud: ask first, then look up. And remember there is no direct way to ask which item costs 3. For that you would loop and compare.

</details>

## Looping Over a Dictionary

Loop over a dictionary directly and Python gives you each *key*. Use `.items()` to get each key and value together.

<!-- run: id=cs170-activity-pythondictionaries-4 viz=env -->
```python
menu = {"coffee": 3, "bagel": 2, "muffin": 4}

for item in menu:                  # loops over the KEYS
    print("{} costs ${}".format(item, menu[item]))

for item, price in menu.items():   # keys AND values together
    print("{}: ${}".format(item, price))
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythondictionaries-4) <!-- code-viz link -->

**Discuss:** Both loops visit the same pairs. Which one reads more clearly to you?

**Do:** Here is a second example from our course list. Run it, then change it to store each course's *enrollment* instead of its instructor.

<!-- run: id=cs170-activity-pythondictionaries-10 viz=env -->
```python
courses = {}

courses["CS170"] = "Prof. Mongan"
courses["CS174"] = "Prof. Tralie"
courses["CS274"] = "Prof. Schilling"

print("CS170 is taught by: {}".format(courses["CS170"]))

for key, value in courses.items():
    print("{} is taught by: {}".format(key, value))
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythondictionaries-10)

<details><summary>Speaker notes</summary>

`.items()` just saves you the lookup inside the loop. Use whichever you can read at a glance. For the enrollment change, only the values need to change, and the loop stays the same. Here is a real use: a web browser can cache pages so it only fetches each page once. Ask your team what the key would be and what the value would be.

</details>

## Counting Things with a Dictionary

Here is one of the most useful patterns in programming. The keys are the things we have seen, and the values are how many times.

<!-- run: id=cs170-activity-pythondictionaries-5 viz=env -->
```python
words = ["duck", "duck", "goose", "duck"]
counts = {}

for word in words:
    if word in counts:
        counts[word] = counts[word] + 1   # seen it before: add one
    else:
        counts[word] = 1                  # first sighting: start at 1

print(counts)
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-pythondictionaries-5) <!-- code-viz link -->

**Discuss:** Why do we need the `if word in counts` check? What would happen on the first `"duck"` without it?

**Do:** Copy this table and fill in `counts` after each pass.

| Pass | `word` | In `counts` yet? | `counts` after |
|---|---|---|---|
| 1 | `"duck"` | | |
| 2 | `"duck"` | | |
| 3 | `"goose"` | | |
| 4 | `"duck"` | | |

<details><summary>Speaker notes</summary>

Check in, then add or update. This shows up everywhere: counting votes, tallying grades, tracking how many times each micro:bit ID has sent us a radio message. When a team can fill in the table without running the code, they have it. Check the finished table against the program's output.

</details>

## Dictionaries Inside Dictionaries

A value can be a list or even another dictionary.

```python
courses = {}

courses["CS170"] = {}
courses["CS170"]["instructor"] = "Prof. Mongan"
courses["CS170"]["enrollment"] = 15
courses["CS170"]["students"] = []
courses["CS170"]["students"].append("Alex")
courses["CS170"]["students"].append("Lee")
```
@LIA.eval(`["main.py"]`, `none`, `python3 main.py`)

**Discuss:** If you need several values under one key, what should the value be?

**Do:** Add a few more courses. Then write a loop that prints the instructor, the enrollment and all the students in every course.

<details><summary>Speaker notes</summary>

Assigning to an existing key never makes a second pair, so a list as the value is how we store many things under one key. Read `courses["CS170"]["students"]` from left to right: the course, then its students list. Nothing prints in this first block, so the next step is yours.

</details>

## Common Mistakes

- **`KeyError`:** you looked up a key that is not there. Check with `in` first.
- **`[]` instead of `{}`:** square brackets make a list. Then `menu["coffee"] = 3` fails.
- **Keys and values mixed up:** you look up by key to get a value, not the other way around.
- **Expecting a position:** there is no `menu[0]`.
- **Expecting `in` to check values:** it checks keys.

**Discuss:** Which of these will you most likely do? How will you catch it?

**Do:** Open the practice deck and start Exercise 1.

<details><summary>Speaker notes</summary>

For a longer read, see the Runestone chapter on dictionaries. Keep the practice deck open next to your editor. The solutions are hidden until you click, so try each one first.

</details>

## After Class

- [Dictionaries: Practice](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-pythondictionaries-practice.md) has four exercises with solutions
- [Runestone: Dictionaries](https://runestone.academy/ns/books/published/py4e-int/dictionaries/toctree.html)
