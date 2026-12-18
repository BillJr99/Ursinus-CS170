<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-wwvb.md

import: https://raw.githubusercontent.com/liascript/CodeRunner/master/README.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Data Encodings: Telling Time with WWVB

> Does anybody really know what time it is?
>
> Chicago

A radio station in Colorado broadcasts the current time to clocks and watches across the country, one bit per second. Today we learn how that works, from a flashlight to a Fourier Transform.

**By the end of today you can:**

- Send yes/no answers and numbers with on/off signals
- Explain pulse-width modulation (PWM) and why markers frame a message
- Decode a minute of WWVB bits by hand into a time
- Describe how a program finds the bits in an audio recording

<details><summary>Speaker notes</summary>

We listen to a data broadcast of the current time on the WWVB radio station and learn how radio modulation sends data around the world. We begin with a flashlight, because the ideas are the same at any scale.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Flashlight | Invent a way to send yes/no, a number, and the time |
| Modulation | Meet AM, FM, and PWM |
| WWVB | Read the 60-bit frame and decode a minute by hand |
| The decoder | See how a program finds the bits |

**Do:** Find a partner. One of you sends and one receives, and you swap halfway.
<details><summary>Speaker notes</summary>

Today is mostly about a protocol: an agreement about what each signal means.

</details>

## Warm-Up: Flashlight Messages

Radio waves are a [form of light at frequencies that we can't see](https://www.vice.com/en/article/9an9m7/heres-what-wi-fi-would-look-like-if-we-could-see-it). So let's use a flashlight, and turn it on and off to send information to your partner.

**Discuss:** Start with a yes/no question (do you have lunch during 4th period? is there a test today?). What do yes and no mean? Then ask a question with a number as the answer, such as how many people are in class today. How did your patterns for yes and no differ from your patterns for numbers?

**Do:** Send your partner a yes/no answer, then a number, with the flashlight.
<details><summary>Speaker notes</summary>

We can send any amount of data over radio, so we start with the simplest question. Counting one flash per number works for small numbers and gets long fast.

</details>

## The Time of Day

**Discuss:** Now send the time, hours and minutes, as one question. How will your partner know you switched from hours to minutes? If it is 11:59, that is a lot of flashes if you count each one. Is there a better way? How would you show AM versus PM?

**Do:** Design a signal for 11:59 PM and test it.
<details><summary>Speaker notes</summary>

Two problems show up: separating the fields, and keeping long numbers short. WWVB answers both.

</details>

## Joining Late

**Discuss:** Switch to another group while they are communicating. Can you work out their answer? If you join late, you do not know where to start counting. How could they show when each part of the message starts and stops?

**Do:** Add a start signal to your protocol and try again.
<details><summary>Speaker notes</summary>

You probably could not decode their message. This is called framing, and we will see it again in a few minutes.

</details>

## Modulation

Blinking the light puts a signal onto a wave of light. Blinking in a pattern is **modulation**. This is how radio works.

- **Amplitude modulation (AM)** makes the signal louder or softer.
- **Frequency modulation (FM)** changes the frequency. A station at 102.9 MHz actually broadcasts between about 102.8 and 103.1 MHz, moving higher and lower as the signal changes.

In the graph, the top signal is FM, the middle is the message, and the bottom is the original radio frequency. When the message goes low, the frequency dips below the original, and when it goes up, the frequency rises.

<a title="L31n42, CC0, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:Frequency_modulation_(FM).svg"><img style="max-width:100%;" alt="Frequency modulation (FM)" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Frequency_modulation_%28FM%29.svg"></a>

**Discuss:** What did your flashlight change: the amplitude, the frequency, or the time it stayed on?

**Do:** Write one sentence saying what modulation is.
<details><summary>Speaker notes</summary>

A flashlight on and off is closest to amplitude, and how long it stays on is our next idea.

</details>

## Pulse-Width Modulation

With [Pulse-Width Modulation (PWM)](https://en.wikipedia.org/wiki/Pulse-width_modulation), the flashlight stays on for a length of time that stands for a digit or bit. For example, a quick flash is a 0 and a long flash is a 1.

To send 9:58, send three signals: a 9, a 5, and an 8. Keep the light on for 1 second per digit value: 9 seconds, off, 5 seconds, off, 8 seconds, off.

**Discuss:** What breaks? Think about 10:58, AM versus PM, a signal that is only one-tenth of a second per value, and telling a 1 from a 9 or a 7 from an 8.

**Do:** Try to send 10:58 with only a few kinds of signal, so there is less to tell apart.

<details><summary>Speaker notes</summary>

We want fewer kinds of values so they are easy to tell apart. Three is a good number: a 0, a 1, and a marker. That is exactly what WWVB uses.

</details>

## The WWVB Station

WWVB is run by the National Institute of Standards and Technology (NIST) in Fort Collins, Colorado. It broadcasts the current time and date on a **60 kHz** channel that reaches most of the continental United States, so clocks and watches set themselves. Read more in the [WWVB article](https://en.wikipedia.org/wiki/WWVB) and see its [time code image](https://en.wikipedia.org/wiki/WWVB#/media/File:WWVB_time_code_format.svg).

The low frequency travels along the ground. Reception is best overnight, but it works well on the east coast most days. A quarter-wavelength antenna at this frequency would be about three quarters of a mile long. Because WWVB uses a slow, simple modulation, a tiny inefficient antenna in a wristwatch can still hear it.

**Discuss:** Why would a slow, simple signal be easier for a tiny antenna to catch?

**Do:** Mark Fort Collins on a sketch map of the United States.
<details><summary>Speaker notes</summary>

Simple signals survive noise and weak reception. We see this trade everywhere: slower and simpler for reach.

</details>

## Three Symbols in One Second

WWVB uses PWM with three symbols: a **0**, a **1**, and a **marker**. Each takes one second: weak, then strong. The width of the weak part tells us the symbol.

| **Bit** | **Weak Signal Width** | **Strong Signal Width** |
|:---:|:---:|---|
| **0** | 200 ms | 800 ms |
| **1** | 500 ms | 500 ms |
| **Marker** | 800 ms | 200 ms |

This picture is a marker followed by two zeros: weak for 0.8 s then strong for 0.2 s, then weak for 0.2 s then strong for 0.8 s, twice.

<img style="max-width:100%;" alt="A marker followed by two zero bits from WWVB using PWM" src="https://www.billmongan.com/Ursinus-CS170/images/activity-wwvb/marker-zero-zero.png">

**Discuss:** Which three symbols does this next picture send?

<img style="max-width:100%;" alt="A zero followed by two one bits from WWVB using PWM" src="https://www.billmongan.com/Ursinus-CS170/images/activity-wwvb/zero-one-one.png">

**Do:** Draw the signal for a 1, then a marker, then a 0.
<details><summary>Speaker notes</summary>

The second picture is a zero, a one, and a one. Notice the weak part gets longer from 0 to 1 to marker.

</details>

## The 60-Bit Frame

Over one minute, WWVB sends 60 bits. Each position has a job, and a bit **adds its amount only if it is a 1**.

| **Bits** | **Meaning** |
|---|---|
| 0, 9, 19, 29, 39, 49, 59 | Marker |
| 1-3, 5-8 | Minutes: add 40, 20, 10, then 8, 4, 2, 1 |
| 12, 13, 15-18 | Hours: add 20, 10, then 8, 4, 2, 1 (0 is midnight, 13 is 1 PM, 23 is 11 PM) |
| 22, 23, 25-28, 30-33 | Day of the year: add 200, 100, then 80, 40, 20, 10, then 8, 4, 2, 1 (1 is January 1) |
| 36, 37, 38 | DUT1 time correction sign: +, -, + |
| 40-43 | DUT1 time correction of 0.8, 0.4, 0.2, 0.1 seconds (add or subtract from the current minute) |
| 45-48, 50-53 | 2-digit year: add 80, 40, 20, 10, then 8, 4, 2, 1 (you need to know the current century) |
| 55 | Leap year? |
| 56 | Leap second? |
| 57, 58 | Daylight Saving Time? (00 = standard time, 01 = DST ending, 02 = DST beginning, 03 = DST) |
| 4, 10, 11, 14, 20, 21, 24, 34, 35, 44, 54 | Unused |

**Discuss:** Which positions are markers? What do you notice about where they fall?

**Do:** Find the bits that hold the minutes and write down each one's weight.
<details><summary>Speaker notes</summary>

Bits 1 to 8 are minutes, like the digits of a number where each place needs only a 0 or a 1. The markers are at 0, 9, 19, 29, 39, 49, and 59.

</details>

## Listen to It

!?[WWVB audio sample](https://www.youtube.com/watch?v=0m5AT67Apvs)

Video embed: <https://www.youtube.com/embed/0m5AT67Apvs>

(Warning: beeping sounds!) The tone is modulated onto the 60 kHz signal at 1000 Hz, and you can hear it get weaker and stronger each second. In theory, a careful listener could work out the time, or at least the time exactly one minute ago. I believe this sample was broadcast at 2:47 AM Universal Coordinated Time (UTC) on February 1, 2009.

**Discuss:** What changes from one second to the next?

**Do:** Listen for a long weak second near the start. That is a marker.
<details><summary>Speaker notes</summary>

Do not try to decode it in your head. Just listen for the pattern.

</details>

## Decode by Hand

Bits 1 to 8 are the minutes, worth 40, 20, 10, (unused), 8, 4, 2, 1. Suppose we receive `0, 1, 0, 0, 1, 0, 0, 1`. Only the 1 bits add: 20 + 8 + 1 = **29 minutes past the hour**. Hours, day of year, and year decode the same way with different weights.

**Discuss:** Why is a marker never added to the total?

**Do:** Decode this minute field: `1, 0, 1, 0, 0, 1, 0, 1`.
<details><summary>Speaker notes</summary>

Bit 0 is a marker, so the minutes start at bit 1. The answer to the exercise is in the practice deck.

</details>

## Running the Programs

The code is at [github.com/BillJr99/WWVB](https://www.github.com/BillJr99/WWVB/).

- `python wwvb-youtube-decoder.py` downloads the audio above and prints its time: 2:47 AM UTC on February 1, 2009.
- `python wwvb-wav-decoder.py <input.wav>` decodes your own recording.
- `python wwvb-generator.py` makes a one-minute `output.wav` for the current time.
- `python wavplot.py <input.wav>` draws the waveforms.

A [sample output.wav](https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/files/activity-wwvb/output.wav) was generated on July 12, 2022 at 9:13 AM, and the finished decoder shows that date and time. [Try the finished project online](https://www.billmongan.com/Ursinus-CS170-Fall2024/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS170%2Fgh-pages%2Ffiles%2Freplit%2FWWVB-Decoder.zip&title=WWVB%20Decoder), or read the gists for [wwvbhelper.py](https://gist.github.com/BillJr99/c77f6575040d49c85c9f89781cf27058), [wwvb-generator.py](https://gist.github.com/BillJr99/0d210c2fe94d7bb1bede53ff6c6f9e6b), and [wwvb-wav-decoder.py](https://gist.github.com/BillJr99/c321edfca090198eacf0e188c7984043).

Times are in UTC, so yours may differ by a few hours. Eastern Standard Time is 5 hours behind UTC, or 4 during Daylight Saving Time. That is normal.

**Discuss:** Why would a time broadcast use UTC?

**Do:** Run the generator, then the WAV decoder on `output.wav`. Does it print the time you made?
<details><summary>Speaker notes</summary>

If you cannot record the signal, the generator makes one. A time that looks off by hours is not a bug.

</details>

## How the Decoder Listens

The program does not "listen" like a person, but it does something similar. We know WWVB puts a 1000 Hz tone on the signal, and that the tone's amplitude changes over time. The **Fourier Transform** tells us how much of a frequency is in a signal.

So we cut the one-minute file into pieces 0.05 seconds apart and ask for the amplitude of the 1000 Hz tone in each (`get_amplitudes` in `wwvbhelper.py`). WWVB changes at 0.2, 0.5, and 0.8 seconds. 0.05 seconds is smaller than all of those, and still big enough for a good Fourier Transform. There is no one right answer.

One second gives 20 amplitudes (1 / 0.05 = 20 windows). The first few are low and the rest are high. How many are low tells us the symbol.

**Discuss:** Weather, environment, and distance change how strong the signal looks. Why can't we look for a specific number?

**Do:** In one second, 8 of 20 windows are low. How long was the weak part?
<details><summary>Speaker notes</summary>

We cannot rely on exact strength, so we look at the shape: weak first, strong later. That leads to normalizing.

</details>

## Normalizing

Amplitudes might run from -8 dB to -2 dB, or from 1 dB to 5 dB. We want one scale, 0 to 1, like turning every test score into a score out of 100. Replace each value with itself minus the smallest, divided by the range:

$x_i = \frac{x_i - min(x)}{max(x) - min(x)}$

With **numpy** (`np`) we scale a whole array in one line:

```python
wnd = (wnd - np.min(wnd)) / (np.max(wnd) - np.min(wnd))
```

| **Signal Number** | **1** | **2** | **3** | **4** | **5** |
|---|---|---|---|---|---|
| **Original Value** | -18 | -16 | -17 | -18 | -17 |
| **Normalized Value** | 0 | 0.117647 | 0.058824 | 0 | 0.058824 |

Here are all 20 values before and after. They look different, but the shape is exactly the same. Only the scale changed.

<img style="max-width:100%;" alt="Amplitude values before normalizing" src="https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/files/activity-wwvb/denormalized.png">

<img style="max-width:100%;" alt="Amplitude values after normalizing" src="https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/files/activity-wwvb/normalized.png">

**Discuss:** Why does keeping the shape matter more than keeping the raw numbers?

**Do:** Find where the values jump from small to large in the second graph.
<details><summary>Speaker notes</summary>

Now we do not worry about the raw numbers, only about where the signal switches from weak to strong.

</details>

## From Amplitudes to Bits

`identify_bit` in `wwvbhelper.py` finds where the 20 normalized values first go over 0.5. (I skip the first hit in case of noise, though it probably works without that.) Each value is 0.05 seconds, so position times 0.05 is the time in seconds.

A transition at 0.2 s is a 0, at 0.5 s is a 1, and at 0.8 s is a marker. Real signals are noisy, so I split the difference: **below 0.35 s is a 0, below 0.65 s is a 1, and above that is a marker.** I do this 60 times for an array of bits (0, 1, and 2 for a marker). `decode` turns the 60 bits into the time.

| Second | Weak width | Symbol |
|---|---|---|
| 1 | 0.21 s | `0` |
| 2 | 0.49 s | `1` |
| 3 | 0.52 s | `1` |
| 4 | 0.79 s | marker |

**Discuss:** Why are the widths not exactly 0.2, 0.5, and 0.8?

**Do:** Classify 0.18 s, 0.55 s, and 0.82 s with these thresholds.
<details><summary>Speaker notes</summary>

Thresholds halfway between the ideal widths put each measurement with the closest ideal. That tolerance is how a watch decodes a station 2000 miles away.

</details>

## Joining Late, Again

The message takes one minute and starts at the top of each minute. If you join late, you could wait for the next one, but you do not know what time it is, or you would not need the signal. That is the job of the **marker** bits. The first bit is a marker, but so are others.

<img style="max-width:100%;" alt="WWVB time code format" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/WWVB_time_code_format.svg">

Image: [WWVB time code format](https://commons.wikimedia.org/wiki/File:WWVB_time_code_format.svg) by Denelson83, CC BY-SA 3.0, via Wikimedia Commons.

**Discuss:** How can you tell the marker that starts a message from the others? As a hint, look at what plays right before the starting marker, at the end of the previous message.

**Do:** Find the two markers next to each other in the frame table.
<details><summary>Speaker notes</summary>

Framing is the answer to our flashlight problem. Markers are punctuation and carry no numbers.

</details>

## Follow-Up Questions

- What would happen if lightning struck, or other noise entered the signal? What if we lost reception for a few seconds? What could and should we do?
- Could you send a text message? What would you change in the protocol? What would your symbol rate be, and how long would each symbol take? What is the drawback of more symbols?
- WWVB modulates at 1000 Hz. Could other frequencies carry more symbols than 0, 1, and marker? How might that make decoding harder?

**Discuss:** Pick one and talk it through with your team.

**Do:** Write a paragraph on your choice.
<details><summary>Speaker notes</summary>

There is no one answer. Look for the trade-off: more symbols is more data per second and more chances to confuse two symbols.

</details>

## Common Mistakes

- **Counting a marker as a number.** Markers are punctuation. Adding their weight scrambles the time.
- **Off by one on bit positions.** The first second is bit 0, so "add 40 to the minutes" is bit 1.
- **Expecting exact widths.** Classify with thresholds, not `width == 0.5`.
- **Forgetting the time zone.** WWVB sends UTC.

**Discuss:** Which of these would you most likely make? Why?

**Do:** Check your by-hand decode from earlier against this list.

<details><summary>Speaker notes</summary>

Every mistake here shifts the answer in a pattern. Learn to recognize each pattern.

</details>

## Wrap-Up

- **Modulation** shapes a signal onto a carrier. WWVB uses PWM: the width of the weak part gives 0, 1, or a marker.
- An **encoding** gives each position in the message a meaning. A bit adds its amount only if it is a 1.
- **Framing**: markers separate fields, and two in a row mark a new minute.

**Discuss:** Where else do you see a protocol with start and stop signals?

**Do:** Work the exercises in the [practice deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-wwvb-practice.md).

<details><summary>Speaker notes</summary>

That was a big journey, from flashlights to Fourier Transforms. These three ideas are the ones to keep.

</details>

## After Class

- [Practice deck](https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS170/gh-pages/_pages/Activities/liascript-wwvb-practice.md): four exercises with solutions

## Script Gists

The three programs from class are also on GitHub as gists (script embed addresses): [wwvbhelper.py](https://gist.github.com/BillJr99/c77f6575040d49c85c9f89781cf27058.js), [wwvb-generator.py](https://gist.github.com/BillJr99/0d210c2fe94d7bb1bede53ff6c6f9e6b.js) and [wwvb-wav-decoder.py](https://gist.github.com/BillJr99/c321edfca090198eacf0e188c7984043.js).
