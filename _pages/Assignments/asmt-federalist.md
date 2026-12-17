---
layout: assignment
permalink: /Assignments/FederalistPapers
title: "CS170: Programming for the World Around Us - Analyzing the Federalist Papers"


info:
  coursenum: CS170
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
      preemerging: 'Names ignore the names the assignment specifies, or are default names such as `untitled.py`'
      beginning: 'Several names do not follow the assignment, or no consistent naming convention is evident (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: one name the assignment specifies is wrong, or one name breaks your own convention'
      proficient: 'Functions are named as the page does (`get_federalist_paper`, `count_words_fast`, `predict_author`), and any other names follow a reasonable convention of your choosing, applied consistently; commit messages describe each change'
      
tags:
  - python
  - nlp
  - dictionaries
  
---

The Federalist Papers are a series of articles written by three of the Founding Fathers (James Madison, Alexander Hamilton, and John Jay) during the adoption period of the United States Constitution.  They used a pseudonum known as "Publius" to maintain anonymity.  Often, it is important to maintain anonymity for one's own safety, to avoid persecution resulting from one's speech; other times, anonymity allows one to avoid revealing their own beliefs in their writing.  But if you've ever read e-mails or text messages from your friends, you have probably found that you can guess who wrote something before you even see the person's name.  That's because we have unique writing styles that can help identify an author over time.  Sure enough, some of the previously unknown authors of the Federalist Papers were identified through stylometry (the study of one's linguistic style).  In this assignment, we will write a program to do just this.

<p align="center">
<img src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/The_Federalist_%281st_ed%2C_1788%2C_vol_I%2C_title_page%29_-_02.jpg" alt="The Federalist Papers" style="max-width:100%;">
</p>

## Stylometric Features

Before we begin, brainstorm in groups the types of things you might look for when guessing who wrote an e-mail, text message, or paper.  What kinds of things do we do that are unique - for example, does somebody write long sentences or use bigger words?  What could help you make a better guess?  

Our approach will be to read a lot of examples of writing from each author, and then comparing their style to the style of the unknown paper.  Whoever best matches that style will be our guess.  

## Making a Plan

The first step to writing any program is making a plan.  We want to break the problem down into small steps that are easier for us to manage, and then tackle those steps one-by-one.  Here's what we'll do:

1. Read all of the Federalist Papers and group them by their author
2. For each author, scan through their papers and count how many times they use each word (this is called the word frequency)
3. We'll pick one of the Federalist Papers and pretend that we don't know who wrote it.  Then, we'll compute its word frequency and compare it to the three potential authors that we know about.  Whichever author has the most similar word frequency will be our prediction.
4. To visualize our results, we'll make a bar graph of the top 10 most common words for each author.

As you can see, each of these steps would be quite labor intensive to do by hand!  Using a computer program, we'll automate this process so that we can do this much more quickly and easily.

## Getting Started with GitHub

Accept the assignment invitation using the GitHub Classroom link, and clone your repository to your computer to get started.  As you work through the steps below, commit your changes early and often with meaningful messages, and push them before the deadline: your latest pushed commit is what is graded.  If this is new to you, the [Using Git and GitHub](../Modules/Github/Module) and [Cloning an Assignment with GitHub Classroom](../Modules/GithubClassroom/Module) modules walk you through it step-by-step.

Your Code Quality score is informed by pylint: see the [Code Quality and Linting module](../Modules/Pylint/Module) for how to run it and read its output.

## The Program
It is helpful to think of these steps as &quot;functions&quot;, so that we can describe how each step works in isolation from the others.  That way, we can focus on each step of the process, one at a time.

### Step 1: Reading the Federalist Papers
We will read the Federalist Papers from the Internet.  They are available at [https://www.gutenberg.org/cache/epub/1404/pg1404.txt](https://www.gutenberg.org/cache/epub/1404/pg1404.txt).  Python provides a library called `urllib` that can read data from the web.  Here is a function to do just that, returning the result as plain text (called <strong>utf-8</strong>) that we can read later.

```python
def read_web(url):
  page = urllib.request.urlopen(url)
  data = page.read()
  page.close()
  return data.decode("utf-8")
```

Now, we can turn our attention to grouping the papers by their author.  We want to put each of the 85 Federalist Papers into three piles: one pile for each of the three authors.  That way, we can analyze the linguistic style of the papers written by each author.  We'll begin by calling the `read_web` function we just wrote and providing it with the URL of the Federalist Papers we saw earlier.  That provides us with a variable with all the text of the Federalist Papers inside.

```python
def read_federalist_papers():
  allfeds = read_web("https://www.gutenberg.org/cache/epub/1404/pg1404.txt")
```

Next, we will create an <strong>array</strong> of these papers, pull out the text of just that paper, and find its author.  That sounds like a lot of work, so let's pretend we have a function to do it.  We'll call it `get_federalist_paper` and it will take in the whole body of Federalist Papers, and the number of the paper we want back.  In response, this magic function can give us the text of the paper and the author that wrote it.

If we had that function, we could call it on paper 1, 2, 3, all the way up to 85.  The `range(a, b)` function gives us the set of all numbers from `a` to `b-1`, so you can loop from 1 to 86.

Finally, we can create a `dict` structure, which is kind of like an array, but allows us to tag elements of a single variable.  So we can group the author and the text together into a single variable.  Dictionaries in Python are declared with the `dict()` or `{}` notation.  We'll add each paper and author to our array of individual Federalist Papers, and return that array of dictionaries:

```python
  feds = [] # the list of federalist papers
  
  # in your loop...
    fed = {}
    fed['author'] = author
    fed['text'] = text
    feds.append(fed)
```

Our array will look something like this (figure generated at [https://pythontutor.com/](https://pythontutor.com/)):

<p align="center">
<img style="max-width:100%;" alt="An Array of Dictionaries Representing Each Federalist Paper" src="../files/asmt-federalist/dictionary-visualizer.png">
</p>

#### Writing that Magic Function

Earlier, we relied on a &quot;magic function&quot; to ease our workload.  This function was to take in the Federalist Papers text, and the paper number we want, and then find and return the text of that paper along with the author.  Let's call that function `get_federalist_paper`, and set up variables to hold the text of the paper and the author (the two items we promised to return):

```python
def get_federalist_paper(allfeds, fedno):
  data = ""
  author = ""
```

If we look at the text of the Federalist Papers document we downloaded, you'll see that each paper begin with the line `FEDERALIST No. 1` (or whatever number).  We can use this to extract the paper we want.  If we want paper 5, we can pull all the text from `FEDERALIST No. 5` up to `FEDERALIST No. 6`.  Let's look for those two strings of text, using the `text.find()` function.  Notice that the `6` in `FEDERALIST No. 6` is one more than the paper number `5` that we're actually looking for!

If we can't find the beginning of the paper, it probably doesn't exist, so we'll just return nothing.  The `find` function returns `-1` if it can't find the text we're looking for:

```python
  # Paper not found?
  if start == -1:
    return ""
```

There is the question of what to do if we can't find the beginning of the <strong>next</strong> paper, though.  When can that happen?  If we're looking for the last paper, there won't be a &quot;start of the next one&quot; - so we can read until the end of the file in that case.  Do you think you might have missed that detail?  This is why it's so important to <strong>test</strong> programs using lots of possibilities; try to think of the ways you can break the program, and make sure it works.  Try getting the first paper, the second paper, the last paper, a paper that doesn't exist, and so on.  This is what software testers do!  They get to think like a contrarian to help make software more robust.

If we can't find the end paper, let's look for the ending text: scrolling to the bottom, it looks like this line marks the end: `*** END OF THE PROJECT GUTENBERG EBOOK THE FEDERALIST PAPERS ***`.

```python    
  # Find the end of the paper, or the end marker of the last paper, or the end of the file
  if end == -1:
    end = allfeds.find("*** END OF THE PROJECT GUTENBERG EBOOK THE FEDERALIST PAPERS ***")
    if end == -1:
      end = len(allfeds)
```

To help avoid biasing our analysis, let's remove some of the boilerplate text (like `FEDERALIST No. 1`, by moving our starting position beyond it:

```python
  # Remove the starting number
  start = start + len("FEDERALIST No. " + str(fedno))
```

Now, let's get just the text in between these two markers.  Python gives us a nice way to do this, by specifying the starting and ending position of the text that we want to extract:

```python
  data = allfeds[start:end]
```

If `MADISON` is in this data set, then you know it was written by Madison.  Check for Madison, Hamilton, and Jay, and set a variable to the author's name so you know the right answer.  Then, strip out text like "PUBLIUS" and the author's names, since they're not really intended to be in the text we're analyzing.  

We can pull all data from the text following the line with PUBLIUS like this:

```python
  # Stop at the signature at the end ("PUBLIUS"), if present
  publiuslocation = data.find("PUBLIUS")
  if publiuslocation > -1:
    data = data[:publiuslocation]
```

The `data.replace()` function can replace one string with another (so you can replace `"MADISON"` with `""`, and so on).

Sometimes, two authors wrote a federalist paper, if you notice that in the code above.  We'll put them into their own dictionary &quot;bucket&quot;.

### Step 2: Calculating the Word Frequency for Each Author

Let's make another dictionary, with one entry for each author, and loop over the array of Federalist Paper dictionaries we just created:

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

Now, we're ready to count the words.  Let's make another magic function for that so we can come back to it later:

```python    
    word_counts[author] = count_words_fast(text, word_counts=word_counts[author], minlen=MINLEN)
```

The website [https://www.geeksforgeeks.org/text-analysis-in-python-3/](https://www.geeksforgeeks.org/text-analysis-in-python-3/) provides a nice article on a method to read text and quickly count the word frequency inside.  We'll adapt this approach and cite it accordingly:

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

This function returns a python `Counter` variable, which is exactly the frequency analysis we need.  Think of this like a dictionary, where each element (<strong>key</strong>) is a word, and the value is the number of times the author used that word in this text.  I've modified the function in the article to create the `Counter` the first time we provide it with a paper to count, and to update the count every other time.  That way, we keep a running total of all the words that each author uses across all of their papers.  In other words, we don't want 85 word counts (one for each paper), but rather 3 (one for each author, with the total word counts over all their papers).

I've also modified this program to only count words that are greater than a certain length (say, 5 letters).  Why might it be helpful to exclude short words when learning the linguistic style of the authors?

### Step 3: Predicting the Author

Finally, we can predict the author of a paper.  We'll write a function called `predict_author` to do the work for us: it will take in the set of papers, the set of counts for our authors, and the paper we want to analyze.  It will return the name of the author that actually wrote the paper, and our predicted author.  To test things out, we'll call this function on every paper using a loop.  Finally, we'll print out the prediction and the actual answer (known as the <strong>ground truth</strong>), to see how we do.

```python
  for i in range(len(feds)):
    # i+1 because element 0 of the array is Federalist Paper 1
    predicted, actual = predict_author(feds, word_counts, i+1) 
    
    print("FEDERALIST No. {} was written by {}, and I predicted {}".format(str(i+1), actual, predicted))
```

Now, let's fill in this function.  We know we want to return the prediction, and we know from our earlier work who wrote each article (the actual author), so we'll set up our parameter inputs and results as a first step:

```python
def predict_author(feds, word_counts, fedno):
  predicted = ""
  text = feds[fedno-1]['text']
  actual = feds[fedno-1]['author']
```

Now, let's do the same work we did with each Federalist Paper when we learned about each author's word counts.  This time, we just don't know which author to attribute the paper to.  You can re-use the `count_words_fast` function to do this, and we'll compare the result to the word counts we trained on back when we knew each author's identity.

The final step is to decide which of the three authors has a word frequency that is most similar to this unknown paper's word frequency.  There are many ways to do this, as you saw at the beginning.  Should we see how long each author's words and sentences are?  Should we look for compound sentences, or certain word styles?  These ideas are called <strong>features</strong>, and we can use one or more of them to help us decide.  Either way, we'll compute a number that specifies how similar each author's style is to the unknown paper, and we'll select the author with the highest score as our prediction.  It's important that we select an idea that gives a valid score - one that we can use to correctly predict the author.  For this example, I'm going to look at the rank of each author's word frequency.  So, if Alexander Hamilton uses the word &quot;country&quot; most often in his works, and the word &quot;country&quot; appears as the second-most used word in this unknown paper, that's a good indicator.  We'll subtract rank 2 from rank 1 and add it to Hamilton's score for that paper.  We'll do that for the top N words for each author, and compare their scores.  

we'll write a placeholder function `compute_score` to do this for us:

```python
  scores = {}
  for author in ["JAY", "MADISON", "HAMILTON"]:
    score = compute_score(counts, word_counts[author])
    scores[author] = score
  
  # highest score wins
  predicted = max(scores, key=scores.get)
  
  return predicted, actual
```

The `compute_score` function looks at the rank difference feature for the most common N words by each author.  Whoever has the lowest total rank difference wins.  We'll begin by getting the most common 100000 words (which is probably all of them!), sorted by most common to least common, using a function called `most_common`.  We'll separate them into their individual words and frequencies using the `zip` function.

```python
def compute_score(textcount, corpuscount, words=100000):
  textcommon = textcount.most_common(words)
  corpuscommon = corpuscount.most_common(words)
  
  items, freqs = zip(*textcommon)
  corpusitems, corpusfreqs = zip(*corpuscommon)
```
  
Now, let's compute the score.  We'll start with a score of 0, and add the difference in rank for each of the author's words and the rank that the word appears in the paper.  We'll take the absolute value of this difference so that negataive numbers don't reduce the score (after all, they're differences too!):

```python`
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
In this case, a higher score is actually worse: it means that their ranks were more different.  That's no problem: we could always take the lowest score as the winner, like in the game of golf.  But I like high scores to win, so how can we turn a large number into a small number?  We'll take the algebraic inverse (for example: `score = 1 / total`). 

```python
  # make higher scores represent better quality predictions by taking the inverse of the difference of the ranks
  return 1.0 / score 
``` 

### Step 4: Visualizing the Word Frequencies

For fun, we can create a bar chart of each author's top 10 word frequencies.  Here is a function to do this, and the resulting output:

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
 
What do you notice about the writing style of each author, and what might it say about their worldview?
 
<p align="center">
<img style="max-width:100%;" alt="Word Frequencies of Common Words by Each Author" src="../files/asmt-federalist/wordcounts.png">
</p>

### Accuracy

Compute and print out the percentage of the predictions that you made that were correct.

## Follow-Up

Address the following questions in your README:

### Scrutinizing the Training Approach

You might have noticed that we cheated here a little.  We used the Federalist Papers to learn the writing style of the authors, and then applied that style to the unknown paper!  This is a common danger with machine learning algorithms: using the training data to learn about the writing styles, and then applying it to itself.  What can we do about this?  There are at least two possibilities:

1. Pretend we don't know the authorship of any of the Federalist Papers, and learn the writing style of the potential authors through other essays
2. Remove the unknown paper from the training set

How might you modify this program to implement the second idea?

### Implications of Writing Style

In historical context, can you infer who had more common values from their word frequencies?  For example, which of the authors likely favored State powers over Federal powers, and vice-versa?  Sometimes, it was determined that two of the authors co-wrote some of the Federalist Papers.  From their most common word frequencies, can you guess which two likely collaborated on these?  

## What to Turn In

- Submit by pushing your work to the repository GitHub Classroom created for this assignment. Your latest pushed commit before the deadline is graded, so there is no ZIP file and nothing else to upload. If Canvas posts a link for this assignment, you may also paste your repository URL there to confirm.
- Files in the repository: your Python program(s), the saved bar chart if you saved one, and `README.md` (with your answers to the Follow-Up questions).
- Naming: use the file and function names this page gives. Where the page gives none, name files clearly and use the same convention throughout.
- Do not include build output, `__pycache__` folders, `.venv` folders, editor or operating-system files (`.DS_Store`, `.vscode`), old or duplicate copies of your files, or passwords and keys. Add a `.gitignore` file to your repository so these stay out.
- This is an individual assignment: you submit your own repository.

When you're done, write a `README.md` file in your repository, save all your files, and commit and push everything (your Python files and your README) to GitHub.  There is no need to export your project to ZIP: your pushed repository is your submission, and your latest pushed commit before the deadline is what will be graded.  If a Canvas submission link is posted, you may also paste your repository's URL there as a secondary confirmation.  **In your README, answer any bolded questions presented on this page,** including the Follow-Up questions above.  In addition, write a few paragraphs describing what you did, how you did it, and how to use your program.  If your program requires the user to type something in, describe that here.  If you wrote functions to help solve your problem, what are they, and what do they do?  Imagine that you are giving your program to another student in the class, and you want to explain to them how to use it.  What would you tell them?  Imagine also that another student had given you the functions that you wrote for your program: what would you have wished that you knew about how to call those functions?

## Before You Submit: Self-Check

Before you submit, walk through this checklist - if you can check every box, you're in great shape!

- [ ] My program runs from top to bottom without errors when I run it fresh, downloading the Federalist Papers from the web.
- [ ] `get_federalist_paper` works on the tricky cases: the first paper, the last paper (which has no "next paper" marker), and a paper number that doesn't exist.
- [ ] Boilerplate text like "PUBLIUS" and the author names is stripped out before analysis, and jointly authored papers go into their own "MADISON, HAMILTON" bucket.
- [ ] My program prints a prediction and the actual author for all 85 papers, plus the overall accuracy percentage.
- [ ] The top-10 word frequency bar chart displays for all three authors.
- [ ] I ran my code through pylint and addressed the warnings (see the [Code Quality and Linting module](../Modules/Pylint/Module)).
- [ ] Every function has a comment or docstring explaining its purpose, inputs, and output, and the adapted `count_words_fast` code is cited.
- [ ] My `README.md` addresses the Follow-Up questions about the training approach and each author's writing style.
- [ ] I committed AND pushed my work to GitHub, and I can see my final version on github.com in my browser.