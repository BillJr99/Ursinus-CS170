---
layout: assignment
permalink: /Labs/MachineLearning
title: "CS170: Programming for the World Around Us - Machine Learning"


info:
  coursenum: CS170
  points: 100
  purpose: "To train, test and visualize two machine learning classifiers, so we can see how a computer learns to predict from data."
  goals:
    - To use Python scientific computing and statistical libraries to perform machine learning classifications on data
    - To explore the automatic separability of data for making predictions
    - To visualize data
  rubric:
    - weight: 6
      description: 'Part 1: Iris data loaded with two features'
      preemerging: The data is not loaded
      beginning: The data loads but is not split into `X` and `y`
      progressing: The data loads, but the wrong columns are selected
      proficient: The Iris dataset is loaded with scikit-learn and the sepal length and petal length columns (0 and 2) are selected as `X`, with the species as `y`
    - weight: 8
      description: 'Part 1: decision tree trained'
      preemerging: No classifier is created
      beginning: The classifier is created but never trained
      progressing: The classifier is trained with a different depth, or `fit` is called with the arguments reversed
      proficient: A `DecisionTreeClassifier` with `max_depth=4` is created and trained with `fit(X, y)`
    - weight: 7
      description: 'Part 1: predictions and accuracy'
      preemerging: No predictions are made
      beginning: Accuracy is printed from a wrong comparison
      progressing: Predictions are made but accuracy is not scored
      proficient: Predictions are made and `accuracy_score` is printed as a percentage
    - weight: 5
      description: 'Part 1: decision boundary plot'
      preemerging: There is no plot
      beginning: The plot code runs but nothing appears
      progressing: The plot displays but without the training points or labels
      proficient: '`DecisionBoundaryDisplay` and `matplotlib` show the cutoff regions with the training points, and the plot displays'
    - weight: 5
      description: 'Part 1: decision tree displayed'
      preemerging: There is no tree plot
      beginning: The tree is drawn incorrectly
      progressing: The tree shows, but without names
      proficient: '`plot_tree` shows the tree with feature and class names'
    - weight: 8
      description: 'Part 1: README questions'
      preemerging: No questions are answered
      beginning: One or two questions are answered
      progressing: Most questions are answered; one is thin
      proficient: 'The README answers the bolded Part 1 questions: the ''guess who'' questions, the four questions seen in the boundary graph, why sample counts shrink with depth, and what changing `max_depth` did with the values you tried'
    - weight: 3
      description: 'Part 2: Breast Cancer data loaded'
      preemerging: The data is not loaded
      beginning: The data is loaded but not used
      progressing: The data loads but the features and labels are mixed
      proficient: The breast cancer dataset is loaded with features and labels separated into variables
    - weight: 8
      description: 'Part 2: your own train/test split function'
      preemerging: There is no split function
      beginning: The function uses `train_test_split` from the library instead of your own
      progressing: The function splits, but the proportion or the labels do not line up
      proficient: Your own function splits features and labels by removing the first 33% of the rows for testing, and returns the four pieces
    - weight: 5
      description: 'Part 2: Naive Bayes trained'
      preemerging: No classifier
      beginning: A classifier is created but not trained
      progressing: It is trained on all rows, including the test rows
      proficient: A `GaussianNB` classifier is trained only on the training rows
    - weight: 4
      description: 'Part 2: accuracy on the test set'
      preemerging: No accuracy is reported
      beginning: Predictions are made without a score
      progressing: Accuracy is printed from the training rows
      proficient: Predictions are made on the test rows and the accuracy score is printed
    - weight: 5
      description: 'Part 2: boundary plot and README'
      preemerging: Neither is done
      beginning: The plot code runs but nothing appears and the answer is vague
      progressing: The plot displays or the question is answered, not both
      proficient: The radius and texture decision boundary plot displays, and the README answers why a random split is better than taking the first third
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
      proficient: A `README` answers every bolded question on the page, describes in a few paragraphs what you did, how and how to use the program (including any input it asks for), and explains each function you wrote (including your answers about the decision tree and the random split); every file and function has a comment or docstring giving its purpose, inputs and output, and comments explain non-obvious steps instead of repeating the code
    - weight: 4
      description: All required files included
      preemerging: Most required files are missing, or the submission is empty
      beginning: Several required files are missing, so the work cannot run or be read without repairs
      progressing: One required file is missing or will not open (for example a missing image, data file or README) while the rest still works
      proficient: 'Every required file is present and opens: The Part 1 program, the Part 2 program, any saved plots, and the README'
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
      proficient: Part 1 and Part 2 are separate files; each follows the page's order of load, train, predict, score, plot; the layout is easy to follow, files are grouped logically and formatting is consistent
    - weight: 4
      description: Naming
      preemerging: 'Names do not match what the assignment specifies, or are defaults such as `untitled.py`'
      beginning: 'Several names do not match the assignment, or you do not use one naming convention throughout (for example `x`, `a1`, `final2`)'
      progressing: 'Names are mostly correct and consistent, with one slip: a required name is wrong, or one name breaks your own convention'
      proficient: 'The variables follow the page (`X`, `y`, `iris`, `clf`), and any other names follow a convention you choose and apply consistently (including the file names)'
    
tags:
  - python
  - machinelearning
  - visualization
  
---

## What to Do

Machine learning means training a model on past observations, then using it to predict new ones. We measure a model by testing it on cases where we already know the answer. In this lab we do that twice: first with flower species, then with breast tumors. Each time we train, test, score the accuracy (out of 100%) and look inside the model with a plot. Plan on two sittings.

### Part 1: The Iris Dataset

We use the Iris dataset from scikit-learn \[[^1]\]. Each flower has four measurements (the "features") and a species (the "label" we want to predict).

#### Play "Guess Who"

1. With your partner, look at this table of the data. It is the full set of 150 flowers.

| "sepal.length" | "sepal.width" | "petal.length" | "petal.width" | "variety"    |
|----------------|---------------|----------------|---------------|--------------|
| 5.1            | 3.5           | 1.4            | .2            | "Setosa"     |
| 4.9            | 3             | 1.4            | .2            | "Setosa"     |
| 4.7            | 3.2           | 1.3            | .2            | "Setosa"     |
| 4.6            | 3.1           | 1.5            | .2            | "Setosa"     |
| 5              | 3.6           | 1.4            | .2            | "Setosa"     |
| 5.4            | 3.9           | 1.7            | .4            | "Setosa"     |
| 4.6            | 3.4           | 1.4            | .3            | "Setosa"     |
| 5              | 3.4           | 1.5            | .2            | "Setosa"     |
| 4.4            | 2.9           | 1.4            | .2            | "Setosa"     |
| 4.9            | 3.1           | 1.5            | .1            | "Setosa"     |
| 5.4            | 3.7           | 1.5            | .2            | "Setosa"     |
| 4.8            | 3.4           | 1.6            | .2            | "Setosa"     |
| 4.8            | 3             | 1.4            | .1            | "Setosa"     |
| 4.3            | 3             | 1.1            | .1            | "Setosa"     |
| 5.8            | 4             | 1.2            | .2            | "Setosa"     |
| 5.7            | 4.4           | 1.5            | .4            | "Setosa"     |
| 5.4            | 3.9           | 1.3            | .4            | "Setosa"     |
| 5.1            | 3.5           | 1.4            | .3            | "Setosa"     |
| 5.7            | 3.8           | 1.7            | .3            | "Setosa"     |
| 5.1            | 3.8           | 1.5            | .3            | "Setosa"     |
| 5.4            | 3.4           | 1.7            | .2            | "Setosa"     |
| 5.1            | 3.7           | 1.5            | .4            | "Setosa"     |
| 4.6            | 3.6           | 1              | .2            | "Setosa"     |
| 5.1            | 3.3           | 1.7            | .5            | "Setosa"     |
| 4.8            | 3.4           | 1.9            | .2            | "Setosa"     |
| 5              | 3             | 1.6            | .2            | "Setosa"     |
| 5              | 3.4           | 1.6            | .4            | "Setosa"     |
| 5.2            | 3.5           | 1.5            | .2            | "Setosa"     |
| 5.2            | 3.4           | 1.4            | .2            | "Setosa"     |
| 4.7            | 3.2           | 1.6            | .2            | "Setosa"     |
| 4.8            | 3.1           | 1.6            | .2            | "Setosa"     |
| 5.4            | 3.4           | 1.5            | .4            | "Setosa"     |
| 5.2            | 4.1           | 1.5            | .1            | "Setosa"     |
| 5.5            | 4.2           | 1.4            | .2            | "Setosa"     |
| 4.9            | 3.1           | 1.5            | .2            | "Setosa"     |
| 5              | 3.2           | 1.2            | .2            | "Setosa"     |
| 5.5            | 3.5           | 1.3            | .2            | "Setosa"     |
| 4.9            | 3.6           | 1.4            | .1            | "Setosa"     |
| 4.4            | 3             | 1.3            | .2            | "Setosa"     |
| 5.1            | 3.4           | 1.5            | .2            | "Setosa"     |
| 5              | 3.5           | 1.3            | .3            | "Setosa"     |
| 4.5            | 2.3           | 1.3            | .3            | "Setosa"     |
| 4.4            | 3.2           | 1.3            | .2            | "Setosa"     |
| 5              | 3.5           | 1.6            | .6            | "Setosa"     |
| 5.1            | 3.8           | 1.9            | .4            | "Setosa"     |
| 4.8            | 3             | 1.4            | .3            | "Setosa"     |
| 5.1            | 3.8           | 1.6            | .2            | "Setosa"     |
| 4.6            | 3.2           | 1.4            | .2            | "Setosa"     |
| 5.3            | 3.7           | 1.5            | .2            | "Setosa"     |
| 5              | 3.3           | 1.4            | .2            | "Setosa"     |
| 7              | 3.2           | 4.7            | 1.4           | "Versicolor" |
| 6.4            | 3.2           | 4.5            | 1.5           | "Versicolor" |
| 6.9            | 3.1           | 4.9            | 1.5           | "Versicolor" |
| 5.5            | 2.3           | 4              | 1.3           | "Versicolor" |
| 6.5            | 2.8           | 4.6            | 1.5           | "Versicolor" |
| 5.7            | 2.8           | 4.5            | 1.3           | "Versicolor" |
| 6.3            | 3.3           | 4.7            | 1.6           | "Versicolor" |
| 4.9            | 2.4           | 3.3            | 1             | "Versicolor" |
| 6.6            | 2.9           | 4.6            | 1.3           | "Versicolor" |
| 5.2            | 2.7           | 3.9            | 1.4           | "Versicolor" |
| 5              | 2             | 3.5            | 1             | "Versicolor" |
| 5.9            | 3             | 4.2            | 1.5           | "Versicolor" |
| 6              | 2.2           | 4              | 1             | "Versicolor" |
| 6.1            | 2.9           | 4.7            | 1.4           | "Versicolor" |
| 5.6            | 2.9           | 3.6            | 1.3           | "Versicolor" |
| 6.7            | 3.1           | 4.4            | 1.4           | "Versicolor" |
| 5.6            | 3             | 4.5            | 1.5           | "Versicolor" |
| 5.8            | 2.7           | 4.1            | 1             | "Versicolor" |
| 6.2            | 2.2           | 4.5            | 1.5           | "Versicolor" |
| 5.6            | 2.5           | 3.9            | 1.1           | "Versicolor" |
| 5.9            | 3.2           | 4.8            | 1.8           | "Versicolor" |
| 6.1            | 2.8           | 4              | 1.3           | "Versicolor" |
| 6.3            | 2.5           | 4.9            | 1.5           | "Versicolor" |
| 6.1            | 2.8           | 4.7            | 1.2           | "Versicolor" |
| 6.4            | 2.9           | 4.3            | 1.3           | "Versicolor" |
| 6.6            | 3             | 4.4            | 1.4           | "Versicolor" |
| 6.8            | 2.8           | 4.8            | 1.4           | "Versicolor" |
| 6.7            | 3             | 5              | 1.7           | "Versicolor" |
| 6              | 2.9           | 4.5            | 1.5           | "Versicolor" |
| 5.7            | 2.6           | 3.5            | 1             | "Versicolor" |
| 5.5            | 2.4           | 3.8            | 1.1           | "Versicolor" |
| 5.5            | 2.4           | 3.7            | 1             | "Versicolor" |
| 5.8            | 2.7           | 3.9            | 1.2           | "Versicolor" |
| 6              | 2.7           | 5.1            | 1.6           | "Versicolor" |
| 5.4            | 3             | 4.5            | 1.5           | "Versicolor" |
| 6              | 3.4           | 4.5            | 1.6           | "Versicolor" |
| 6.7            | 3.1           | 4.7            | 1.5           | "Versicolor" |
| 6.3            | 2.3           | 4.4            | 1.3           | "Versicolor" |
| 5.6            | 3             | 4.1            | 1.3           | "Versicolor" |
| 5.5            | 2.5           | 4              | 1.3           | "Versicolor" |
| 5.5            | 2.6           | 4.4            | 1.2           | "Versicolor" |
| 6.1            | 3             | 4.6            | 1.4           | "Versicolor" |
| 5.8            | 2.6           | 4              | 1.2           | "Versicolor" |
| 5              | 2.3           | 3.3            | 1             | "Versicolor" |
| 5.6            | 2.7           | 4.2            | 1.3           | "Versicolor" |
| 5.7            | 3             | 4.2            | 1.2           | "Versicolor" |
| 5.7            | 2.9           | 4.2            | 1.3           | "Versicolor" |
| 6.2            | 2.9           | 4.3            | 1.3           | "Versicolor" |
| 5.1            | 2.5           | 3              | 1.1           | "Versicolor" |
| 5.7            | 2.8           | 4.1            | 1.3           | "Versicolor" |
| 6.3            | 3.3           | 6              | 2.5           | "Virginica"  |
| 5.8            | 2.7           | 5.1            | 1.9           | "Virginica"  |
| 7.1            | 3             | 5.9            | 2.1           | "Virginica"  |
| 6.3            | 2.9           | 5.6            | 1.8           | "Virginica"  |
| 6.5            | 3             | 5.8            | 2.2           | "Virginica"  |
| 7.6            | 3             | 6.6            | 2.1           | "Virginica"  |
| 4.9            | 2.5           | 4.5            | 1.7           | "Virginica"  |
| 7.3            | 2.9           | 6.3            | 1.8           | "Virginica"  |
| 6.7            | 2.5           | 5.8            | 1.8           | "Virginica"  |
| 7.2            | 3.6           | 6.1            | 2.5           | "Virginica"  |
| 6.5            | 3.2           | 5.1            | 2             | "Virginica"  |
| 6.4            | 2.7           | 5.3            | 1.9           | "Virginica"  |
| 6.8            | 3             | 5.5            | 2.1           | "Virginica"  |
| 5.7            | 2.5           | 5              | 2             | "Virginica"  |
| 5.8            | 2.8           | 5.1            | 2.4           | "Virginica"  |
| 6.4            | 3.2           | 5.3            | 2.3           | "Virginica"  |
| 6.5            | 3             | 5.5            | 1.8           | "Virginica"  |
| 7.7            | 3.8           | 6.7            | 2.2           | "Virginica"  |
| 7.7            | 2.6           | 6.9            | 2.3           | "Virginica"  |
| 6              | 2.2           | 5              | 1.5           | "Virginica"  |
| 6.9            | 3.2           | 5.7            | 2.3           | "Virginica"  |
| 5.6            | 2.8           | 4.9            | 2             | "Virginica"  |
| 7.7            | 2.8           | 6.7            | 2             | "Virginica"  |
| 6.3            | 2.7           | 4.9            | 1.8           | "Virginica"  |
| 6.7            | 3.3           | 5.7            | 2.1           | "Virginica"  |
| 7.2            | 3.2           | 6              | 1.8           | "Virginica"  |
| 6.2            | 2.8           | 4.8            | 1.8           | "Virginica"  |
| 6.1            | 3             | 4.9            | 1.8           | "Virginica"  |
| 6.4            | 2.8           | 5.6            | 2.1           | "Virginica"  |
| 7.2            | 3             | 5.8            | 1.6           | "Virginica"  |
| 7.4            | 2.8           | 6.1            | 1.9           | "Virginica"  |
| 7.9            | 3.8           | 6.4            | 2             | "Virginica"  |
| 6.4            | 2.8           | 5.6            | 2.2           | "Virginica"  |
| 6.3            | 2.8           | 5.1            | 1.5           | "Virginica"  |
| 6.1            | 2.6           | 5.6            | 1.4           | "Virginica"  |
| 7.7            | 3             | 6.1            | 2.3           | "Virginica"  |
| 6.3            | 3.4           | 5.6            | 2.4           | "Virginica"  |
| 6.4            | 3.1           | 5.5            | 1.8           | "Virginica"  |
| 6              | 3             | 4.8            | 1.8           | "Virginica"  |
| 6.9            | 3.1           | 5.4            | 2.1           | "Virginica"  |
| 6.7            | 3.1           | 5.6            | 2.4           | "Virginica"  |
| 6.9            | 3.1           | 5.1            | 2.3           | "Virginica"  |
| 5.8            | 2.7           | 5.1            | 1.9           | "Virginica"  |
| 6.8            | 3.2           | 5.9            | 2.3           | "Virginica"  |
| 6.7            | 3.3           | 5.7            | 2.5           | "Virginica"  |
| 6.7            | 3             | 5.2            | 2.3           | "Virginica"  |
| 6.3            | 2.5           | 5              | 1.9           | "Virginica"  |
| 6.5            | 3             | 5.2            | 2             | "Virginica"  |
| 6.2            | 3.4           | 5.4            | 2.3           | "Virginica"  |
| 5.9            | 3             | 5.1            | 1.8           | "Virginica"  |

{:start="2"}
2. One partner secretly picks a row. The other asks up to four yes or no questions about the measurements (for example, "is the sepal length at least 5?"), then guesses the species.
3. **In your README, write the questions that worked best as Python `if` statements.**

Those questions are a **Decision Tree**. Choosing the best questions and cutoff values is hard to do by hand, so the scikit-learn library does it for us. We pass it examples, and it returns a tree we can use to predict.

#### Train the Tree

{:start="4"}
4. Install the libraries if you need them, by typing `pip install scikit-learn matplotlib` in your shell. Then import them:

```python
import matplotlib.pyplot as plt
from sklearn import datasets
from sklearn.tree import DecisionTreeClassifier
from sklearn.inspection import DecisionBoundaryDisplay
import sklearn.metrics
```

{:start="5"}
5. Load the data. scikit-learn downloads it for us:

```python
iris = datasets.load_iris()
```

We will classify on two columns, because we can see two dimensions most easily. We use the sepal length and the petal length (columns 0 and 2), and store the species as the answer key `y`:

```python
X = iris.data[:, [0, 2]] 
```

```python
y = iris.target # the "answer key" we will train on
```

Print some of it to see what it looks like:

```python
print(X)
print(iris.target_names)
print(iris.feature_names[0:3:2])
```

{:start="6"}
6. Create a classifier that may ask 4 questions (`max_depth=4`), and train it with `fit`. It picks its questions from `X` and the species in `y`:

```python
clf1 = DecisionTreeClassifier(max_depth=4)
clf1.fit(X, y)
```

#### Predict and Score

{:start="7"}
7. Predict new flowers by passing sepal length and petal length:

```python
new_flowers = [[5, 1.4], [6, 5]]
predictions = clf1.predict(new_flowers)
print(predictions) # setosa is 0, versicolor is 1, virginica is 2
```

{:start="8"}
8. Predict the flowers you trained on. This is a bit like cheating, since the model saw these answers. Part 2 shows a fairer test.

```python
predictions = clf1.predict(X)
print(predictions)
```

{:start="9"}
9. Score the predictions out of 100% by comparing the correct answers `y` to the predictions:

```python
print(sklearn.metrics.accuracy_score(y, predictions))
```

#### Plot the Boundaries

{:start="10"}
10. Plot where the tree cuts the data into regions, with the flowers on top:

```python
# X[:, 0] means the first column of the X training set, and X[:, 1] means the second column - this ensures we only plot two things, which is convenient for your eyes to see in 2D
fig, ax = plt.subplots()
DecisionBoundaryDisplay.from_estimator(clf1, X, alpha=0.4, ax=ax, response_method="predict")
ax.scatter(X[:, 0], X[:, 1], c=y, s=20, edgecolor="k")
ax.set_title("Decision Boundary (max depth 4)")
plt.xlabel("Sepal Length (cm)")
plt.ylabel("Petal Length (cm)")
plt.savefig("output.png")
plt.show()
plt.clf()
```

Here is the result:

<p align="center">
<img src="../files/lab-machinelearning/flowerboundary.png" alt="The decision tree cutoff boundaries for the sepal length and petal length" style="max-width: 100%">
</p>

{:start="11"}
11. **Looking at the graph, guess which four questions the algorithm is asking. Right or wrong, take your best guess.**

#### Plot the Tree

{:start="12"}
12. Draw the tree itself. `plot_tree` takes the classifier, the feature names and the class names. Print `iris.feature_names` and `iris.target_names` to see what they look like.

```python
# Display the decision tree
fig = plt.figure(figsize=(25,20))
sklearn.tree.plot_tree(clf1, feature_names=iris.feature_names, class_names=iris.target_names, filled=True)
fig.savefig("tree.png")
plt.show()
```

Here is the result:

<p align="center">
<img src="../files/lab-machinelearning/flowertree.png" alt="The decision tree with a max depth of 4" style="max-width: 100%">
</p>

Read the top node. It asks if the sepal width is less than or equal to 2.45. It looked at 150 samples: 50 setosa, 50 versicolor and 50 virginica (see `samples` and `value`). If the answer is yes, the flower is predicted to be a setosa. On the left, all 50 flowers are setosa, so the `gini` value is 0% (no chance of a wrong prediction). On the right, 100 samples remain, a mix of versicolor and virginica, so the tree keeps asking.

{:start="13"}
13. **Write down the questions in the rest of the nodes and the predictions they make. Then play "guess who" again: pick a flower from the list, ask the tree's questions, and see whether you get it right. Write down which flower you chose and whether the tree predicted it correctly.**
14. **Notice how the sample count shrinks at each level. What would happen to it if you added more depth? Would it be better or worse if every leaf had a sample size of 1, and why?**
15. **Look at the bottom of the tree. Can it still mispredict a flower? How could you change the code to avoid that? Try several values of `max_depth`, some large and some small. How do your results change?**

### Part 2: Tumor Classification

Now we repeat the process with the Breast Cancer dataset \[[^2]\] and a different algorithm, Naive Bayes. The code is nearly the same because scikit-learn gives every algorithm a consistent interface, like the steering wheel and pedals of different cars.

#### Load and Split the Data

1. Import the libraries and load the data:

```python
import matplotlib.pyplot as plt

import sklearn 
import sklearn.datasets
import sklearn.model_selection
import sklearn.naive_bayes 
import sklearn.metrics
import sklearn.inspection

data = sklearn.datasets.load_breast_cancer()
```

{:start="2"}
2. Pull the labels and features out of the dictionary and look at them:

```python
# Organize our data
label_names = data['target_names']
labels = data['target']
feature_names = data['feature_names']
features = data['data']

# Look at our data
print(label_names)
print(labels)
print(feature_names)
print(features)
```

{:start="3"}
3. Split the data into a training set and a testing set, and train only on the training rows. In Part 1 the model saw its own answers, which is like cheating. `train_test_split` returns the training features, the testing features, the training labels and the testing labels. It moves 33% of the rows into the testing set at random, and `random_state` seeds the random number generator:

```python
# Split our data
train, test, train_labels, test_labels = sklearn.model_selection.train_test_split(features, labels,test_size=0.33,random_state=42)
```

{:start="4"}
4. **Write your own function that does what `train_test_split` does. It is fine to remove the first 33% of the rows instead of picking at random.**
5. **Why might a random split be better than taking the first or last third of the data?**

#### Train, Predict and Score

{:start="6"}
6. Train the classifier on the training rows:

```python
# Initialize our classifier
gnb = sklearn.naive_bayes.GaussianNB()

# Train our classifier
gnb.fit(train, train_labels)
```

{:start="7"}
7. Predict on the testing set, which the model has never seen. This score is more honest:

```python
# Make predictions
preds = gnb.predict(test)
print(preds)

# Evaluate accuracy
print(sklearn.metrics.accuracy_score(test_labels, preds))
```

#### Plot the Result

{:start="8"}
8. There are 30 features, so we plot two (the radius and texture) to see what is going on:

```python
# Visualize the results
# There are 30 features, but we will visualize in 2 dimensions by choosing the first two ([:, 0] and [:, 1]), which are the radius and texture
malignant = test[test_labels==0] # select those rows from test where the label is 0 for malignant
benign = test[test_labels==1] # and same for benign
fig, ax = plt.subplots()
ax.scatter(malignant[:, 0], malignant[:, 1], color='r', label="Malignant Tumors")
ax.scatter(benign[:, 0], benign[:, 1], color='b', label="Benign Tumors")
plt.title("Tumor Classification")
plt.xlabel("Mean Radius")
plt.ylabel("Mean Texture")
plt.savefig("output.png")
plt.show()
```

Here is the result:

<p align="center">
<img src="../files/lab-machinelearning/tumorclassification.png" alt="The breast cancer dataset classification on the radius and texture features" style="max-width: 100%">
</p>

{:start="9"}
9. **Around where is the algorithm cutting off between the malignant and benign classes on the x and y axes?**
10. **Change the program to plot two different features, and label the graph to match.**

## What to Turn In

Submit one ZIP file on Canvas, exactly once. It holds your project folder with:

- your Part 1 program (for example `iris.py`)
- your Part 2 program (for example `tumor.py`)
- any saved plots
- your `README`

Use the file names this page gives. Where it gives none, name files clearly and use one convention throughout, including the folder the ZIP is named after. Leave out `__pycache__` and `.venv` folders, editor or system files (`.DS_Store`, `.vscode`), old ZIPs, duplicate copies, and any passwords or keys. This is an individual lab: you may talk with your buddy, but your submission must be your own.

In your README:

- Answer every bolded question and write the "guess who" questions as `if` statements.
- Describe in a few paragraphs what you did, how you did it and how to use your programs.
- Explain each function you wrote. What would you want to know if another student gave you those functions?

## How It Is Graded

The rubric below lists every item for both parts. Match the Proficient column in every row to earn full credit.

## Self-Check

Before you submit, check that:

- Part 1 prints an accuracy score, shows both plots and uses `max_depth=4`.
- Part 2 trains on the training rows only, and your own split function works.
- Your README answers every bolded question.
- Your ZIP has your programs, plots and README, and opens on another computer.

## References
[^1]: [https://scikit-learn.org/stable/auto_examples/ensemble/plot_voting_decision_regions.html#sphx-glr-auto-examples-ensemble-plot-voting-decision-regions-py](https://scikit-learn.org/stable/auto_examples/ensemble/plot_voting_decision_regions.html#sphx-glr-auto-examples-ensemble-plot-voting-decision-regions-py), BSD License
[^2]: [https://www.digitalocean.com/community/tutorials/how-to-build-a-machine-learning-classifier-in-python-with-scikit-learn](https://www.digitalocean.com/community/tutorials/how-to-build-a-machine-learning-classifier-in-python-with-scikit-learn), [CC Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/)
