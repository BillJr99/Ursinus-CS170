---
layout: assignment
permalink: /Assignments/FederalistPapers
title: "CS170: Programming for the World Around Us - Analyzing the Federalist Papers"


info:
  coursenum: CS170
  purpose: "Each of us writes in a style of our own, and a program can learn to spot it. In this assignment you count words, compare styles and predict which Founding Father wrote each Federalist Paper, and you see how text analysis can answer questions in the humanities."
  points: 100
  goals:
    - To use natural language processing and models to classify text
    - To apply text processing algorithms to problems in the humanities
    - To use dictionaries to associate related data in Python
    - To visualize data programmatically using a Python library
  rubric:
    - weight: 10
      description: Reading and splitting the papers
      preemerging: The program does not download or split the papers
      beginning: It returns text, but often the wrong paper or extra text from the next one
      progressing: It works for normal papers but fails on the last paper or a missing paper
      proficient: '`get_federalist_paper` downloads the text and returns the right paper for the first paper, a middle paper, the last paper (no next marker) and a paper number that does not exist, without crashing'
    - weight: 8
      description: Authors found and text cleaned
      preemerging: No author is identified
      beginning: Only some authors are identified
      progressing: Authors are found, but boilerplate stays in the text or the joint papers are mislabeled
      proficient: Each paper is assigned to Madison, Hamilton or Jay (jointly authored papers go in a "MADISON, HAMILTON" bucket), and the names and "PUBLIUS" are stripped before analysis
    - weight: 10
      description: Word frequency per author
      preemerging: No word frequencies are computed
      beginning: Counts are made for a single paper only
      progressing: Counts are accumulated, but combined across authors or computed for only some papers
      proficient: Word counts are accumulated per author across all that author's papers (with `count_words_fast`, cited to its source), as a dictionary of counts
    - weight: 10
      description: '`predict_author` function'
      preemerging: There is no `predict_author` function
      beginning: The function runs but always predicts the same author
      progressing: The function returns a prediction but not the actual author, or uses the paper itself in the training counts
      proficient: '`predict_author` takes the papers, author counts and a paper number, and returns the actual and predicted author, using the rank-difference score'
    - weight: 8
      description: Predictions for all 85 papers and accuracy
      preemerging: No predictions are printed
      beginning: Predictions print for a few papers
      progressing: Predictions print for most papers, or accuracy is missing
      proficient: A loop prints the actual and predicted author for all 85 papers and the overall accuracy percentage
    - weight: 8
      description: Top-10 word bar chart
      preemerging: No chart
      beginning: A chart is attempted but fails to display
      progressing: The chart appears but shows only one or two authors or lacks labels
      proficient: A bar chart shows the top 10 most common words for each of the three authors, with labeled axes and a legend or titles
    - weight: 5
      description: 'README: training approach'
      preemerging: Not answered
      beginning: The questions are answered in a sentence each
      progressing: One of the follow-up questions is answered well
      proficient: The README answers the Follow-Up questions about learning style without known authorship and removing the unknown paper from the training set
    - weight: 5
      description: 'README: writing style implications'
      preemerging: Not discussed
      beginning: One sentence of discussion
      progressing: A discussion is present but generic
      proficient: The README discusses what the results say about each author's writing style and what the limits of the method are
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
      proficient: A `README.md` answers every bolded question on the page, describes in a few paragraphs what you did and how, says how to install what is needed and run each program, and explains each function you wrote (including the Follow-Up answers); every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: The Python program(s), the saved bar chart if you saved one, and `README.md`'
    - weight: 3
      description: Nothing extraneous
      preemerging: The submission is mostly clutter, or includes a virtual environment, large unrelated downloads, or a password or key
      beginning: Several stray items clutter the submission, such as editor settings, a virtual environment, or multiple old versions of the same program
      progressing: One or two stray items are included, such as a `__pycache__` folder or one old copy of a file
      proficient: 'No extra files: no build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), or large downloaded data, and no copy of the downloaded book text, no duplicate or old copies of files, no passwords or keys'
    - weight: 3
      description: Organization
      preemerging: There is no discernible structure; everything is in one place with no order
      beginning: 'The layout is confusing: files are scattered, sections are out of order, or formatting changes from file to file'
      progressing: The layout is mostly clear, with one file in an odd place or one section out of order
      proficient: Reading, counting, predicting and plotting are separate functions in a logical order, with the main flow at the bottom; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: 'Functions are named as the page does (`get_federalist_paper`, `count_words_fast`, `predict_author`), and any other names follow a convention you choose and apply consistently; commit messages describe each change'
      
tags:
  - python
  - nlp
  - dictionaries

---

The Federalist Papers are 85 essays written by Madison, Hamilton and Jay while the United States Constitution was being adopted. They signed as "Publius" to stay anonymous. Anonymity can protect a writer from persecution, or hide what the writer believes. But you can often guess who sent a text before you see the name, because each of us writes in a style of our own. Some of the unknown authors of the Federalist Papers were identified this way, through stylometry (the study of linguistic style). In this assignment we write a program that does it.

<p align="center">
<img src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/The_Federalist_%281st_ed%2C_1788%2C_vol_I%2C_title_page%29_-_02.jpg" alt="The Federalist Papers" style="max-width:100%;">
</p>

## What to Do

### Warm-Up: Stylometric Features

With your group, brainstorm how you would guess who wrote an e-mail or a text message. Does someone write long sentences or big words? What else is unique about how people write? Our plan is to read many examples from each author, then compare the style of an unknown paper to each. The best match is our guess.

### The Plan

Break the problem into steps and do them one at a time:

1. Read all the papers and group them by author.
2. For each author, count how often each word is used (the word frequency).
3. Pick one paper and pretend we do not know its author. Compute its word frequency and compare it to the three known authors. The most similar author is our prediction.
4. Make a bar graph of the top 10 words for each author.

Each step is a function. That lets us work on one step without worrying about the others.

Set up first: accept the GitHub Classroom link and clone your repository. Your instructor gives the link for this term with the assignment. Commit often and push before the deadline, since your latest pushed commit is graded. If Git is new to you, see [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module). Pylint informs your Code Quality score: see [Code Quality and Linting](../Modules/Pylint/Module).

### Step 1: Read the Papers

The papers are at [https://www.gutenberg.org/cache/epub/1404/pg1404.txt](https://www.gutenberg.org/cache/epub/1404/pg1404.txt). Python's `urllib` library reads from the web. This function returns the page as text (utf-8):

```python
def read_web(url):
  page = urllib.request.urlopen(url)
  data = page.read()
  page.close()
  return data.decode("utf-8")
```

Next we put each of the 85 papers into one of three piles, one per author. Call `read_web` on the URL above to get all the text:

```python
def read_federalist_papers():
  allfeds = read_web("https://www.gutenberg.org/cache/epub/1404/pg1404.txt")
```

Now we need a list of papers, each with its text and author. Pretend a function `get_federalist_paper` exists. It takes the whole text and a paper number, and returns that paper's text and its author. Call it for paper 1 up to paper 85. `range(a, b)` counts from `a` to `b-1`, so use `range(1, 86)`.

A `dict` tags the parts of one variable, so we can keep each paper's author and text together. Make one with `dict()` or `{}`, and append it to a list:

```python
  feds = [] # the list of federalist papers
  
  # in your loop...
    fed = {}
    fed['author'] = author
    fed['text'] = text
    feds.append(fed)
```

The list looks like this (figure from [https://pythontutor.com/](https://pythontutor.com/)):

<p align="center">
<img style="max-width:100%;" alt="An Array of Dictionaries Representing Each Federalist Paper" src="../files/asmt-federalist/dictionary-visualizer.png">
</p>

#### Writing the Magic Function

Start with variables for the two things we promise to return:

```python
def get_federalist_paper(allfeds, fedno):
  data = ""
  author = ""
```

In the downloaded text, each paper starts with a line such as `FEDERALIST No. 1`. To get paper 5, take the text from `FEDERALIST No. 5` up to `FEDERALIST No. 6`. Find both with `text.find()`. Notice that the `6` is one more than the paper number you want.

`find` returns `-1` when it finds nothing. If the start is missing, the paper does not exist, so return empty values:

```python
  # Paper not found?
  if start == -1:
    return "", ""
```

What if the next paper's start is missing? That happens for the last paper. Then the paper ends at this marker near the bottom of the file, `*** END OF THE PROJECT GUTENBERG EBOOK THE FEDERALIST PAPERS ***`:

```python    
  # Find the end of the paper, or the end marker of the last paper, or the end of the file
  if end == -1:
    end = allfeds.find("*** END OF THE PROJECT GUTENBERG EBOOK THE FEDERALIST PAPERS ***")
    if end == -1:
      end = len(allfeds)
```

Did you think of that case? That is why we test programs on many inputs: try the first paper, the second, the last, and one that does not exist. Testers think like contrarians to break software before users do.

Skip past the `FEDERALIST No. 1` title so it does not bias the analysis:

```python
  # Remove the starting number
  start = start + len("FEDERALIST No. " + str(fedno))
```

Then take the text between the two markers:

```python
  data = allfeds[start:end]
```

If `MADISON` appears in the text, Madison wrote it. Check for Madison, Hamilton and Jay, and set `author`. Some papers have two authors, so give them their own bucket, `"MADISON, HAMILTON"`. Then remove the author names and "PUBLIUS" from the text with `data.replace()` (for example, replace `"MADISON"` with `""`). Cut the text at the signature line like this:

```python
  # Stop at the signature at the end ("PUBLIUS"), if present
  publiuslocation = data.find("PUBLIUS")
  if publiuslocation > -1:
    data = data[:publiuslocation]
```

### Step 2: Count Words for Each Author

Make a dictionary with one entry per author, and loop over the list of papers:

```python
  word_counts = {}
  word_counts["JAY"] = None
  word_counts["HAMILTON"] = None
  word_counts["MADISON"] = None
  word_counts["MADISON, HAMILTON"] = None
  
  for i in range(len(feds)):
    fed = feds[i]
    author = fed["author"]
    text = fed["text"]
```

Inside the loop, call another function that we write next:

```python    
    word_counts[author] = count_words_fast(text, word_counts=word_counts[author], minlen=MINLEN)
```

This function adapts [an article on text analysis](https://www.geeksforgeeks.org/text-analysis-in-python-3/), so cite it in a comment:

```python
# https://www.geeksforgeeks.org/text-analysis-in-python-3/
def count_words_fast(text, word_counts=None, minlen=None):    
    text = text.lower()
    skips = [".", ", ", ":", ";", "'", '"', "-", "?", "!", "\r\n", "\r", "\n"]
  
    for ch in skips:
      text = text.replace(ch, " ")

    text = text.strip()

    input = text.split(" ")

    # remove small words
    if not (minlen is None):
      input = [x for x in input if len(x) >= minlen]

    # Create the Counter the first time, and update it the second time
    if word_counts is None:
      word_counts = Counter(input)
    else:
      word_counts.update(input)

    return word_counts
```

It returns a `Counter`. Think of a dictionary where each key is a word and each value is how many times the author used it. I changed the article's code in two ways. It creates the `Counter` on the first paper and updates it after that, so each author keeps one running total across all their papers (3 counts, not 85). It also counts only words of at least `minlen` letters (say, 5). Why might leaving out short words help us learn an author's style?

### Step 3: Predict the Author

Write `predict_author`. It takes the papers, the author counts and a paper number, and returns the predicted author and the actual one. Call it on every paper in a loop and print both. The true answer is called the ground truth.

```python
  for i in range(len(feds)):
    # i+1 because element 0 of the array is Federalist Paper 1
    predicted, actual = predict_author(feds, word_counts, i+1) 
    
    print("FEDERALIST No. {} was written by {}, and I predicted {}".format(str(i+1), actual, predicted))
```

Start the function by setting up its inputs and results:

```python
def predict_author(feds, word_counts, fedno):
  predicted = ""
  text = feds[fedno-1]['text']
  actual = feds[fedno-1]['author']
```

Next, count this paper's words with `count_words_fast`, the same way as before. Then compare the result to each author's counts.

How do we compare? We could use sentence length or word length, or look for compound sentences. Each idea is a feature, and we can use one or more. Whatever you pick must give a score that really predicts the author. Here we use word rank. If Hamilton uses "country" most often, and "country" is second in the unknown paper, that is a good sign. We add up the differences in rank for each word, and the author with the best score wins. Write a placeholder `compute_score` for that:

```python
  scores = {}
  for author in ["JAY", "MADISON", "HAMILTON"]:
    score = compute_score(counts, word_counts[author])
    scores[author] = score
  
  # highest score wins
  predicted = max(scores, key=scores.get)
  
  return predicted, actual
```

`compute_score` sums the rank differences for the most common words. Get the most common 100000 words (probably all of them) with `most_common`, and split them into words and frequencies with `zip`:

```python
def compute_score(textcount, corpuscount, words=100000):
  textcommon = textcount.most_common(words)
  corpuscommon = corpuscount.most_common(words)
  
  items, freqs = zip(*textcommon)
  corpusitems, corpusfreqs = zip(*corpuscommon)
```

Now add up the scores. Start at 0. For each word in the paper, find its rank for the author, and add the absolute difference of the two ranks. (The absolute value keeps negative differences from cancelling positive ones.) A word the author never uses gets the worst rank:

```python
  score = 0
  
  for i in range(len(items)):
    word = items[i]
        
    if word in corpusitems:
      corpusidx = corpusitems.index(word)
    else:
      corpusidx = words # max score
    
    diff = abs(i - corpusidx)

    score = score + diff
```

A big total here means the ranks differed a lot, so higher is worse. We want higher to be better, so we take the inverse (`1 / total`):

```python
  # make higher scores represent better quality predictions by taking the inverse of the difference of the ranks
  return 1.0 / score 
```

### Step 4: Plot the Top Words

For fun, graph each author's top 10 words:

```python
def plot_counts(word_counts):
  fig, ((ax0, ax1, ax2)) = plt.subplots(nrows=3, ncols=1)
  
  hamilton_labels, hamilton_values = zip(*(word_counts["HAMILTON"]).most_common(10))
  madison_labels, madison_values = zip(*(word_counts["MADISON"]).most_common(10))
  jay_labels, jay_values = zip(*(word_counts["JAY"]).most_common(10))

  ax0.bar(hamilton_labels, hamilton_values)
  ax0.set_ylabel("Hamilton")
  
  ax1.bar(madison_labels, madison_values)
  ax1.set_ylabel("Madison")
  
  ax2.bar(jay_labels, jay_values)
  ax2.set_ylabel("Jay")

  plt.setp(ax0.get_xticklabels(), rotation=15, horizontalalignment='right')
  plt.setp(ax1.get_xticklabels(), rotation=15, horizontalalignment='right')
  plt.setp(ax2.get_xticklabels(), rotation=15, horizontalalignment='right')
  fig.subplots_adjust(hspace=.5)
  plt.show()
```

What do you notice about each author's style, and what might it say about their worldview?

<p align="center">
<img style="max-width:100%;" alt="Word Frequencies of Common Words by Each Author" src="../files/asmt-federalist/wordcounts.png">
</p>

### Accuracy

Compute and print the percentage of your predictions that were correct.

### Follow-Up Questions

Answer these in your README.

**Scrutinizing the training approach.** We cheated a little: we learned each author's style from the Federalist Papers, then applied it to a paper that was part of that same data. Machine learning calls this training on the test data. There are at least two fixes:

1. Pretend we do not know the author of any Federalist Paper, and learn the authors' styles from other essays.
2. Remove the unknown paper from the training counts.

How might you change your program to do the second one?

**Implications of writing style.** Can you tell from word frequencies which authors held values in common? For example, which author likely favored State powers over Federal powers, and which the reverse? Two of the authors co-wrote some papers. From their most common words, which two do you think collaborated?

## What to Turn In

- Push your work to the GitHub Classroom repository for this assignment. There is no ZIP file. If Canvas posts a link, you may also paste your repository URL there.
- Files: your Python program(s), the saved bar chart if you saved one, and `README.md` with your Follow-Up answers.
- Names: use the function names this page gives (`get_federalist_paper`, `count_words_fast`, `predict_author`). Where it gives none, name files clearly and keep one convention throughout.
- Leave out build output, `__pycache__`, `.venv`, editor or system files (`.DS_Store`, `.vscode`), a copy of the downloaded book, old copies, and passwords or keys. A `.gitignore` file keeps them out.
- This is an individual assignment.

Your README answers the Follow-Up questions, describes what you did and how to run your program, and says what each function does and what a caller needs to know to use it.

## Self-Check

- [ ] My program runs from top to bottom on a fresh run, downloading the papers from the web.
- [ ] `get_federalist_paper` works on the first paper, the last paper (no "next paper" marker) and a paper number that does not exist.
- [ ] "PUBLIUS" and the author names are removed before analysis, and joint papers go in the `"MADISON, HAMILTON"` bucket.
- [ ] My program prints the prediction and actual author for all 85 papers, plus the accuracy percentage.
- [ ] The top-10 bar chart displays for all three authors.
- [ ] I ran pylint and fixed the warnings.
- [ ] Every function has a comment or docstring with purpose, inputs and output, and I cited `count_words_fast`.
- [ ] My `README.md` answers both Follow-Up questions.
- [ ] I committed AND pushed, and I can see my final version on github.com.
