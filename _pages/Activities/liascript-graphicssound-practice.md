<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-graphicssound-practice.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->

# Graphics and Sound: Practice

This deck goes with the in-class [Graphics and Sound](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-graphicssound.md) slides. Work through it after class. Try each exercise on your own before you open its solution.

The graphics exercises need `ezgraphics` (installed on the install slide in class). The sound exercises need the `sounds.py` file from the class deck.

## Exercise 1 (warm-up): A traffic light

Draw a traffic light: a tall dark-gray rectangle with three circles inside it  - red on top, yellow in the middle, green on the bottom.  Remember: smaller `y` values are *higher* on the screen!

Expected result: a window showing a gray vertical rectangle with red, yellow, and green circles stacked top to bottom inside it, staying open until you close it.

<details><summary>Click to reveal a solution to Exercise 1</summary>

```python
from ezgraphics import GraphicsWindow

win = GraphicsWindow(200, 400)
win.setTitle("Traffic Light")

canvas = win.canvas()

# the housing: draw the background rectangle FIRST so the lights sit on top
canvas.setFill(60, 60, 60)
canvas.drawRectangle(50, 40, 100, 320)

# red light on top (smallest y)
canvas.setFill(255, 0, 0)
canvas.drawOval(70, 60, 60, 60)

# yellow light in the middle
canvas.setFill(255, 255, 0)
canvas.drawOval(70, 170, 60, 60)

# green light on the bottom (largest y)
canvas.setFill(0, 200, 0)
canvas.drawOval(70, 280, 60, 60)

win.wait()
```

The two key ideas: the housing is drawn first so the circles paint on top of it, and the red light gets the *smallest* y coordinate because y grows downward.

</details>

## Exercise 2: A row of shapes with a loop

Use a `for` loop to draw five blue squares in a horizontal row across the middle of a 640x480 window, each 50 pixels wide with a 20-pixel gap between them.  Hint: only the x coordinate changes from square to square  - can you compute it from the loop variable?

Expected result: five evenly spaced blue squares in a row across the middle of the window.

<details><summary>Click to reveal a solution to Exercise 2</summary>

```python
from ezgraphics import GraphicsWindow

win = GraphicsWindow(640, 480)
win.setTitle("Row of Squares")

canvas = win.canvas()
canvas.setFill(0, 0, 255)

for i in range(5):
    # each square starts 70 pixels right of the previous one (50 wide + 20 gap)
    x = 40 + i * 70
    canvas.drawRectangle(x, 215, 50, 50)

win.wait()
```

The formula `x = 40 + i * 70` is the whole trick: as `i` counts 0, 1, 2, 3, 4, the x coordinate steps 40, 110, 180, 250, 320.  Whenever you find yourself copying and pasting a drawing call with one number changed, a loop with a formula can do it for you.

</details>

## Exercise 3: A bouncing ball

Modify the Animation model so that, instead of wandering randomly, a small white square moves steadily to the right by 2 pixels per frame, and when it reaches the right edge it reverses direction and comes back  - bouncing back and forth forever.  Hint: keep the amount to move in a variable (say `speed = 2`), and flip its sign (`speed = -speed`) at the edges.

Expected result: a white square gliding left and right across a black window, bouncing off both side walls.

<details><summary>Click to reveal a solution to Exercise 3</summary>

```python
from ezgraphics import GraphicsWindow

win = GraphicsWindow(640, 480)
win.setTitle("Bouncing Ball")

canvas = win.canvas()

# black background
canvas.setFill(0, 0, 0)
canvas.drawRectangle(0, 0, 640, 480)

i = 0
j = 230
speed = 2

while True:
    # erase the square at its old position by painting background over it
    canvas.setFill(0, 0, 0)
    canvas.drawRectangle(i, j, 10, 10)

    # move, and bounce off the left and right walls by reversing the speed
    i = i + speed
    if i <= 0 or i >= 630:
        speed = -speed

    # draw the square at its new position
    canvas.setFill(255, 255, 255)
    canvas.drawRectangle(i, j, 10, 10)

    win.pause(10)
```

The bounce is just one line: when the square touches a wall, `speed = -speed` turns +2 into -2 (or back), so the same `i = i + speed` line now moves it the other way.  We check `i >= 630` rather than 640 because the square itself is 10 pixels wide.

</details>

## Exercise 4 (challenge): Play "Hot Cross Buns"

Using the `sounds` module from the model, play the melody "Hot Cross Buns": E, D, C, (rest), E, D, C.  Use E = 329.63, D = 293.66, C = 261.63, half a second per note.  For the rest (a moment of silence), you can play a tone at `volume=0`  - or think of another way!  Bonus: store the melody in a *list* of frequencies and play it with a `for` loop.

Expected result: you hear the seven-note tune  - three descending notes, a beat of silence, then the same three notes again.

<details><summary>Click to reveal a solution to Exercise 4</summary>

```python
import sounds

C = 261.63
D = 293.66
E = 329.63
REST = 0     # we'll treat 0 as "silence"

# the melody as a list, so a loop can play it
melody = [E, D, C, REST, E, D, C]

for note in melody:
    if note == REST:
        # a "note" at zero volume is a moment of silence
        sounds.sine_tone(440, 0.5, volume=0)
    else:
        sounds.sine_tone(note, 0.5, volume=0.25)
```

Putting the melody in a list means the playing code never changes when the song does  - to play a different tune, you only edit the data.  That separation of *data* from *instructions* is one of the most powerful ideas in programming.

</details>

## Exercise 5 (challenge): Dial your phone number

Using the `DTMF_TABLE` from the model, write a program that asks the user for a phone number with `input()`, then plays a 2-second dial tone followed by the DTMF tone for each digit (0.25 seconds each).  Hint: a string is a sequence you can loop over with `for digit in number:`  - and each `digit` is exactly the kind of string key the table expects.

Sample run:

```text
Enter a phone number: 6105551234
```

Expected result: after you press enter, you hear a dial tone, then the familiar touch-tone beeps of the number being dialed, one digit at a time.

<details><summary>Click to reveal a solution to Exercise 5</summary>

```python
import sounds

DTMF_TABLE = {
    "1": [1209, 697], "2": [1336, 697], "3": [1477, 697],
    "4": [1209, 770], "5": [1336, 770], "6": [1477, 770],
    "7": [1209, 852], "8": [1336, 852], "9": [1477, 852],
    "*": [1209, 941], "0": [1336, 941], "#": [1477, 941],
    "dial_tone": [350, 440]
}

number = input("Enter a phone number: ")

# pick up the phone: play the dial tone first
sounds.dtmf_tone(*DTMF_TABLE["dial_tone"], 2, volume=0.25)

# dial each digit in turn
for digit in number:
    if digit in DTMF_TABLE:
        sounds.dtmf_tone(*DTMF_TABLE[digit], 0.25, volume=0.25)
```

Looping over the string visits one character at a time, and each character is used as a key to look up its pair of frequencies in the table.  The `if digit in DTMF_TABLE` check politely skips anything that isn't a phone key, like spaces or dashes the user might type.

</details>

## Sample Program: Three Notes With Volume

This short program plays three notes. The `volume` argument keeps the tone quiet enough for a classroom.

```python
import sounds

C = 261.63
D = 293.66
E = 329.63

sounds.sine_tone(C, 0.5, volume=0.25)
sounds.sine_tone(D, 0.5, volume=0.25)
sounds.sine_tone(E, 0.5, volume=0.25)
```

Each call plays one frequency, in hertz, for half a second.
