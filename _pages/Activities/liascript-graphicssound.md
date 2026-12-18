<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-graphicssound.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Graphics and Sound with Python

So far our programs have talked to us in text. Today they get a face and a voice. We draw shapes, move them, and play notes, and we learn how the computer thinks about pictures and sound along the way.

**By the end of today you can:**

- Place a shape on a canvas using `(x, y)` coordinates and RGB colors
- Explain the erase, draw, pause recipe behind an animation
- Describe a sound by its frequency and duration, and play a short tune with the `sounds` module

<details><summary>Speaker notes</summary>

This is a fun day, so let's use it to practice what we already know: variables, loops, and functions. Everything today is a small tool you call with the right numbers. If a picture or a sound looks or sounds wrong, it is almost always one number, so we change one thing at a time.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Pixels | Predict where a shape lands, then draw it |
| Color and order | Add a sun to a sky and see what covers what |
| Animation | Read and comment a moving rectangle |
| Sound | Play notes, then a phone number |
| Wrap-up | Pick one mistake you made and say how you fixed it |

**Do:** Move to your team. Install the `ezgraphics` library (next slide) before anyone starts drawing.

<details><summary>Speaker notes</summary>

Install first, because the install is where most time disappears. If someone is stuck, pair them with a neighbor who is not. The sound half of the lesson needs one more file, which we create later.

</details>

## Install ezgraphics

In your terminal, run:

```text
pip install http://www.ezgraphics.org/uploads/Software/Download/ezgraphics-2.2.tar.gz
```

Then check that it worked: `python -c "import ezgraphics"` should print nothing.

**Discuss:** What does it tell you that an error message mentions `ezgraphics` by name?

**Do:** Install the library and run the check.

<details><summary>Speaker notes</summary>

A library is code someone else wrote so we do not have to. We install it once, and then `import` it in every program. Reading an error message for a file or library name is the first debugging move we have.

</details>

## How the Computer Sees a Picture

Your screen is a grid of tiny colored dots called **pixels**. We find one with a pair `(x, y)`:

- `x` counts pixels to the **right** of the left edge.
- `y` counts pixels **down** from the top edge.

So `(0, 0)` is the **top-left** corner, and **y grows downward**, not upward like a graph in math class. In a `GraphicsWindow(640, 480)`, `(639, 0)` is the top-right corner and `(0, 479)` is the bottom-left.

**Discuss:** In a 400 by 300 window, which corner is `(399, 299)`?

**Do:** Sketch a 400 by 300 rectangle on paper and mark `(0, 0)`, `(399, 0)`, and `(200, 150)`.

<details><summary>Speaker notes</summary>

This is the one thing that surprises everyone, so we say it out loud twice: y goes down. If you have taken a math class, your instinct is the other way around, and your shapes will move the wrong way until you remember.

</details>

## Window, Canvas, and Color

`ezgraphics` gives us two objects:

- The **window** (`win`) is the frame on your screen.
- The **canvas** (`canvas = win.canvas()`) is the surface inside it where we draw, like a painter's canvas in a frame.

Colors are three numbers from 0 to 255: how much **red, green, and blue** light to mix (**RGB**).

| Color | RGB |
|---|---|
| Red | `(255, 0, 0)` |
| Black (no light) | `(0, 0, 0)` |
| White (all the light) | `(255, 255, 255)` |

`canvas.setFill(r, g, b)` colors the inside of shapes. `canvas.setOutline(r, g, b)` colors their border. Both stay in effect for every shape you draw next, until you change them.

**Discuss:** What RGB values would you try for yellow? For gray?

**Do:** Write down your guess for each, then check it in the next slide's program by changing a `setFill` line.

<details><summary>Speaker notes</summary>

Mixing light is different from mixing paint. Light adds up, so all three at full strength is white. Let students guess first, because a wrong guess teaches more than being told.

</details>

## Your First Drawing

<!-- run: id=cs170-activity-graphicssound-4 viz=plain -->
```python
from ezgraphics import GraphicsWindow

win = GraphicsWindow(640, 480)
win.setTitle("My First Drawing")

canvas = win.canvas()

canvas.setFill(255, 0, 0)
canvas.drawRectangle(40, 40, 100, 200)

canvas.setFill(255, 255, 255)
canvas.setOutline(0, 255, 0)
canvas.drawRectangle(200, 200, 150, 50)

win.wait()
```
<a href="https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-graphicssound-4">Visualize this example</a> <!-- code-viz link -->

**Discuss:** Before you run it, what shapes will you see, and where? Which one is drawn on top?

**Do:** Run it. Then draw your own shape: a house or a stick figure. Bonus: make it a function that takes the `x` and `y` midpoint as parameters.

<details><summary>Speaker notes</summary>

Look at the second rectangle. It has a white fill and a green outline, and we set those two colors right before we drew it. That is the "sticky" part: a color stays until we change it. For the bonus, think about which numbers in your drawing would become the parameters.

</details>

## Order Matters: Sky and Sun

<!-- run: id=cs170-activity-graphicssound-1 viz=plain -->
```python
from ezgraphics import GraphicsWindow

win = GraphicsWindow(400, 300)
win.setTitle("Sunny Day")

canvas = win.canvas()

# sky: a light blue rectangle covering the whole canvas
canvas.setFill(135, 206, 235)
canvas.drawRectangle(0, 0, 400, 300)

# sun: a yellow oval near the top-right corner
canvas.setFill(255, 255, 0)
canvas.drawOval(300, 30, 60, 60)

win.wait()
```
[Visualize this example](https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-graphicssound-1) <!-- code-viz link -->

The window stays open until you close it, because `win.wait()` pauses the program for you. The sky is drawn **first**, because anything drawn later paints over anything drawn earlier, like layers of paint.

**Discuss:** What will happen if we draw the sun before the sky?

**Do:** Swap the two drawing steps and run it. Then move the sun to the bottom-left corner.

<details><summary>Speaker notes</summary>

The sun is an oval 60 pixels across whose top-left corner sits at `(300, 30)`. That is why it hangs near the right edge. When students put the sky last, the sun vanishes behind it, and that is exactly the lesson.

</details>

## How Animation Works

Movies and games show many still pictures called **frames**, and our eyes blend them into motion. Each trip through the `while True:` loop in the next slide draws one frame. Every frame follows the same three steps:

1. **Erase** the old picture, by painting over it with the background color.
2. **Draw** the shape at its new position.
3. **Pause** briefly with `win.pause(1)` so the frame stays on screen long enough to see.

**Discuss:** What would you see if we skipped step 1? What if we skipped step 3?

**Do:** Keep these three steps in mind as you read the program on the next slide.

<details><summary>Speaker notes</summary>

A flip book is the same idea. Without erasing, every frame stacks on the last and you get a smear. Without the pause, the loop is so fast that the picture is a blur, and the window may even freeze.

</details>

## Read the Animation

<!-- run: id=cs170-activity-graphicssound-2 viz=plain -->
```python
from ezgraphics import GraphicsWindow
import random

win = GraphicsWindow(640, 480)
win.setTitle("My First Drawing")

i = 0
j = 0
lasti = -1
lastj = -1

canvas = win.canvas()

canvas.setFill(0,0,0)
canvas.drawRectangle(0, 0, 640, 480)

while True:
  if i > 0 and j > 0:
    canvas.setFill(0,0,0)
    canvas.drawRectangle(i-1, j-1, 10, 20)

  canvas.setFill(255, 255, 255)
  canvas.drawRectangle(i, j, 10, 20)

  lasti = i
  lastj = j

  i = i + random.randint(-1, 1)
  j = j + random.randint(-1, 1)

  if i > 640:
    i = 639
  if j > 480:
    j = 479

  if i < 0:
    i = 1
  if j < 0:
    j = 1

  win.pause(1)

win.wait()
```
<a href="https://billjr99.github.io/Ursinus-CS170/viz/#cs170-activity-graphicssound-2">Visualize this example</a> <!-- code-viz link -->

The `if i > 640` and `if i < 0` checks at the bottom are guard rails. They keep the rectangle on the canvas. Nothing stops you from drawing at `x = 900`; you just cannot see it.

**Discuss:** Find the erase, draw, and pause steps in this code. What does `random.randint(-1, 1)` do to `i` and `j` each frame?

**Do:** Run it, then add a comment to every line explaining what it does. A breakpoint and the debugger will help.

<details><summary>Speaker notes</summary>

Trace the first frame with them: nothing to erase yet, so the `if i > 0 and j > 0` test is false and we skip the erase. After that the rectangle wanders by up to one pixel each way per frame. Remember that a bigger `j` means lower on the screen.

</details>

## How the Computer Sees Sound

Sound is air vibrating. The **frequency** is how many wiggles happen per second, in **hertz (Hz)**. More wiggles per second is a higher note. Middle C is about 261.63 Hz, and 440 Hz is the A an orchestra tunes to.

A computer plays sound the way it shows animation: with many tiny snapshots. Each snapshot of the wave's height is a **sample**, and the **sample rate** is how many samples play per second. Our `sounds.py` uses 22050 per second.

**Discuss:** If a note is twice the frequency of another, do you expect it higher or lower?

**Do:** Next, save the helper file on the next slide as `sounds.py`.

<details><summary>Speaker notes</summary>

We do not need to follow every line inside `sounds.py`. What matters is what its functions let us say: play this frequency, for this long, at this volume. A sine tone is a smooth whistle. A square tone sounds buzzier, like an old video game.

</details>

## The sounds Module

Save this as `sounds.py`. It needs the `scipy` and `pyaudio` libraries; the comment at the top of the file shows how to install `pyaudio` on Linux.

```python
# https://stackoverflow.com/questions/974071/python-library-for-playing-fixed-frequency-sound

"""Play a fixed frequency sound."""
from __future__ import division
import math
from scipy import signal
from pyaudio import PyAudio # sudo apt-get install python{,3}-pyaudio

try:
    from itertools import izip
except ImportError: # Python 3
    izip = zip
    xrange = range

def sine_tone(frequency, duration, volume=1, sample_rate=22050):
    n_samples = int(sample_rate * duration)
    restframes = n_samples % sample_rate

    p = PyAudio()
    stream = p.open(format=p.get_format_from_width(1), # 8bit
                    channels=1, # mono
                    rate=sample_rate,
                    output=True)

    s = lambda t: volume * math.sin(2 * math.pi * frequency * t / sample_rate)
    samples = (int(s(t) * 0x7f + 0x80) for t in xrange(n_samples))

    if duration >= 1:
        sample_size = sample_rate
    else:
        sample_size = int(sample_rate * duration)

    for buf in izip(*[samples]*sample_size): # write several samples at a time
        stream.write(bytes(bytearray(buf)))

    # fill remainder of frameset with silence
    stream.write(b'\x80' * restframes)

    stream.stop_stream()
    stream.close()
    p.terminate()

def square_tone(frequency, duration, volume=1, sample_rate=22050):
    n_samples = int(sample_rate * duration)
    restframes = n_samples % sample_rate

    p = PyAudio()
    stream = p.open(format=p.get_format_from_width(1), # 8bit
                    channels=1, # mono
                    rate=sample_rate,
                    output=True)

    s = lambda t: volume * signal.square(2 * math.pi * frequency * t / sample_rate)
    samples = (int(s(t) * 0x7f + 0x80) for t in xrange(n_samples))

    if duration >= 1:
        sample_size = sample_rate
    else:
        sample_size = int(sample_rate * duration)

    for buf in izip(*[samples]*sample_size): # write several samples at a time
        stream.write(bytes(bytearray(buf)))

    # fill remainder of frameset with silence
    stream.write(b'\x80' * restframes)

    stream.stop_stream()
    stream.close()
    p.terminate()    

def dtmf_tone(frequency1, frequency2, duration, volume=1, sample_rate=22050):
    n_samples = int(sample_rate * duration)
    restframes = n_samples % sample_rate 

    p = PyAudio()
    stream = p.open(format=p.get_format_from_width(1), # 8bit
                    channels=1, # mono
                    rate=sample_rate,
                    output=True)

    s1 = lambda t: volume * math.sin(2 * math.pi * frequency1 * t / sample_rate)
    s2 = lambda t: volume * math.sin(2 * math.pi * frequency2 * t / sample_rate)
    samples = (int(s1(t) * 0x3f + 0x40) + int(s2(t) * 0x3f + 0x40) for t in xrange(n_samples)) # scale to 0-255

    if duration >= 1:
        sample_size = sample_rate
    else:
        sample_size = int(sample_rate * duration)

    for buf in izip(*[samples]*sample_size): # write several samples at a time
        stream.write(bytes(bytearray(buf)))

    # fill remainder of frameset with silence
    stream.write(b'\x80' * restframes)

    stream.stop_stream()
    stream.close()
    p.terminate()

def sine_chord(frequencies, duration, volume=1, sample_rate=22050):
    if len(frequencies) >= 6:
        frequencies = frequencies[:6]

    n_samples = int(sample_rate * duration)
    restframes = n_samples % sample_rate 

    p = PyAudio()
    stream = p.open(format=p.get_format_from_width(1), # 8bit
                    channels=1, # mono
                    rate=sample_rate,
                    output=True)

    s = []
    k = len(frequencies)
    for i in range(k):                
        f = frequencies[i]
        sf = lambda t: volume * math.sin((2 * math.pi * f * t / sample_rate))
        s.append(sf)

    z = lambda t: sum([int(x(t) * (2**(8-k)-1) + 2**(8-k)) for x in s])
    samples = (z(t) for t in xrange(n_samples)) # scale to 0-255

    if duration >= 1:
        sample_size = sample_rate
    else:
        sample_size = int(sample_rate * duration)

    for buf in izip(*[samples]*sample_size): # write several samples at a time
        stream.write(bytes(bytearray(buf)))

    # fill remainder of frameset with silence
    stream.write(b'\x80' * restframes)

    stream.stop_stream()
    stream.close()
    p.terminate()    
```

**Discuss:** Which function would you call for one note? Which would you call for several notes at the same time?

**Do:** Save the file with exactly this name, in the same folder as your next program.

<details><summary>Speaker notes</summary>

The next program says `import sounds`, so the file name has to match exactly. A name mismatch is the most common problem today. A chord is notes played together, and `sine_chord` does that for a list of frequencies.

</details>

## Play a Phone Number

```python
import sounds

# https://github.com/cleversonahum/dtmf-generator/blob/main/dtmf-generator.py
DTMF_TABLE = {
    "1": [1209, 697],
    "2": [1336, 697],
    "3": [1477, 697],
    "A": [1633, 697],
    "4": [1209, 770],
    "5": [1336, 770],
    "6": [1477, 770],
    "B": [1633, 770],
    "7": [1209, 852],
    "8": [1336, 852],
    "9": [1477, 852],
    "C": [1633, 852],
    "*": [1209, 941],
    "0": [1336, 941],
    "#": [1477, 941],
    "D": [1633, 941],
    "dial_tone": [350, 440]
}

#sounds.sine_tone(2000, 0.5, volume=0.25)
#sounds.square_tone(2000, 0.25, volume=0.25)

sounds.dtmf_tone(*DTMF_TABLE['dial_tone'], 2, volume=0.25) # dial tone: 350, 400
sounds.dtmf_tone(*DTMF_TABLE['6'], 0.25, volume=0.25)
sounds.dtmf_tone(*DTMF_TABLE['1'], 0.25, volume=0.25)
sounds.dtmf_tone(*DTMF_TABLE['0'], 0.25, volume=0.25)
sounds.dtmf_tone(*DTMF_TABLE['4'], 0.25, volume=0.25)
sounds.dtmf_tone(*DTMF_TABLE['0'], 0.25, volume=0.25)
sounds.dtmf_tone(*DTMF_TABLE['9'], 0.25, volume=0.25)
sounds.dtmf_tone(*DTMF_TABLE['3'], 0.25, volume=0.25)
sounds.dtmf_tone(*DTMF_TABLE['2'], 0.25, volume=0.25)
sounds.dtmf_tone(*DTMF_TABLE['6'], 0.25, volume=0.25)
sounds.dtmf_tone(*DTMF_TABLE['8'], 0.25, volume=0.25)

C = 261.63
E = 329.63
G = 392
sounds.sine_chord([C, E, G], 1, volume=0.25)
```

This program plays touch-tone phone sounds. **DTMF** stands for Dual-Tone Multi-Frequency. Every key plays two frequencies at once, one for its row and one for its column, so the phone company's equipment knows which key you pressed. That is why `DTMF_TABLE` maps each key to a pair of numbers.

**Discuss:** Look up DTMF tones. What is this program doing, and what does the last line play?

**Do:** Run it. Then make a short song from tones. Try copying the frequencies from a micro:bit melody.

<details><summary>Speaker notes</summary>

Notice that notes play one after another, not at once, because each call finishes before the next one starts. The dial tone is two frequencies at once, just like the keys. If students are curious about the melody, the last three numbers are a chord.

</details>

## Common Mistakes

Which of these have you hit today?

- Moving a shape the "wrong" way: **y grows downward**.
- Hiding a shape behind a later one: **draw the background first**.
- A wrong color: **`setFill` is sticky**, so set it again before each shape.
- A smear across the screen: **erase between frames**.
- A blur or frozen window: **add `win.pause(...)`** in the loop.
- A window that vanishes at once: **end drawings with `win.wait()`**.
- A shape you cannot see: **coordinates off the canvas are not errors**, just invisible.
- `No module named 'sounds'`: **the helper file must be named exactly `sounds.py`**.

**Discuss:** Which mistake would be hardest to spot by reading the code? Why?

**Do:** Write one sentence about a mistake you made today and how you fixed it.

<details><summary>Speaker notes</summary>

Every one of these has a specific symptom. When something looks wrong, we match the symptom to a mistake before we change any code. That habit saves more time than anything else we learn today.

</details>

## Wrap-Up

- Pixels use `(x, y)`, with `(0, 0)` at the top-left and y growing downward.
- Later drawings cover earlier ones, and fill colors stay until you change them.
- Animation is erase, draw, pause, repeated.
- Sound is frequency plus duration.

**Discuss:** Where else do you see frames, pixels, or samples in everyday life?

**Do:** Finish the exercises in the [practice deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-graphicssound-practice.md) on your own time.

<details><summary>Speaker notes</summary>

The practice deck has a traffic light, a row of squares with a loop, a bouncing ball, Hot Cross Buns, and dialing your own phone number. Try each one before you open its solution.

</details>

## After Class

- [Practice deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-graphicssound-practice.md): five exercises with solutions
