# dots

### ▶ [Play it in your browser: pillowfresco.github.io/dots](https://pillowfresco.github.io/dots/)

**Read numbers as dice faces that grow by rules.**

Dots is a small browser toy built around an idea of counting dots formed like die faces. Everyone can read a die at a glance: you never count the pips on a 5. Dots keeps going past 6 by building each bigger number out of faces you already know. Seven is a six with a dot in the middle. Thirteen is two sixes with a dot between them. Sixteen fills a whole die, and twenty-one is that full die next to a five. Instead of counting dot by dot, you read the groups and add them up.

The project has two modes that share this "dot grammar":

- **Drift** is a slow, quiet way to wind down.
- **Glance** is a quick memory and recognition game.

Everything is in one file, `index.html`, with no build step and no dependencies. Download it and open it in any modern browser.

---

## Drift: a relaxation method

Drift is meant for the end of the day, or any time your mind is busy and you want something gentle to rest it on.

Faces appear slowly, counting up from one. Each new face grows out of the one before it: the dots you already have slide into their new places, and the new dot fades in. You aren't asked to count. You just watch each number take shape from the last one. Many people find that following this calm, predictable growth gives the mind something easy to hold, a bit like counting breaths or counting sheep, but with a shape to look at.

- **No timer, no score, no input.** It runs on its own.
- **Dark, low-contrast colours** with a soft glow and slow easing. Nothing flashes or jumps.
- **Breathing cue (optional):** the face slowly swells and settles once per number. You can breathe along with it.
- **Adjustable pace:** from 2 to 20 seconds per number.
- **Tap or click anywhere to pause.** Press `Esc` or use the corner button to go back to the title screen.
- **Arrow keys:** step through the numbers. Left and right move by 1, up and down by 10.

Most people drift off somewhere past 100. Above 30, you can pick how the bigger numbers are grouped (see [Summing styles](#summing-styles)).

> Drift is a calming toy, not a medical or therapeutic tool.

## Glance: a fun memory game

Glance trains you to read dot faces at a glance.

1. A face flashes briefly, then disappears.
2. Type the number you saw and press `Enter`.
3. You score points for accuracy and for speed. Answers that are close still get some credit.

**How it gets harder:**

- **New numbers:** you start with 1 to 6. Once you've answered at least 6 faces since the last new number and got 5 of the last 6 right, the next number is added. Each new number is first shown untimed, with the rule that builds it, so you learn it as an extension of a face you already know.
- **Less time to look:** each new number shortens how long faces stay on screen.
- **Ranges for big numbers:** above 15 (adjustable), you can answer with a range, such as `18-22`. A tighter range scores more.
- **Optional extra challenge:** small jitter, rotation and overlapping dots can each be switched on and tuned in Settings. They're off by default.

After each round you get a short summary: accuracy, average response time, and the numbers you missed most. Your best score and your progress are saved in your browser.

## Summing styles

Up to 16, each number fits on one die. From 17 on, a full die of 16 sits next to a second die that counts up again, so 21 reads as `16 + 5`.

Past 30, you can choose one of three styles in Settings. The choice applies to both Glance and Drift:

| Style | How it works | Example |
| --- | --- | --- |
| **More dice** | Every 16 fills another die. | 100 = 6×16 + 4 |
| **Mega dots** | A ringed dot is worth 20, so 100 is a "mega 5". | 100 = 5×20 |
| **Color dots** | Same as mega dots, but the dots worth 20 are amber. | 130 = 6×20 + 10 |

The Gallery shows 40, 64, 100 and 130 in all three styles side by side.

## The dot grammar

Every face is built from a short rule. The rules sit in one clearly marked `RULES` block near the top of the script, so you can edit them by hand:

```js
7:  'center(6)',     // the "H"
8:  'grid(2,4)',     // two rows of 4
13: 'center(12)',    // two 6s with a dot in the gap
16: 'stack(8,8)',    // two groups of 8: one full die
21: 'dice(16,5)',    // a full die plus a 5
```

| Rule | Meaning |
| --- | --- |
| `die(n)` | a standard die face, 1 to 6 |
| `grid(rows, cols)` | an evenly spaced grid |
| `center(F)` | face F plus one dot in the middle |
| `pair(A, B)` / `stack(A, B)` | two faces side by side, or one above the other |
| `quad(A, B, C, D)` | four faces in the four corners |
| `minus(F, corner)` | face F with one corner dot removed |
| `dice(A, B, ...)` | separate dice, read as a sum |
| `mega(F)` | face F where each dot is worth 20 |

A bare number inside a rule means "the face for that number", so `center(6)` is the six face plus a center dot. Numbers with no rule are generated automatically. Layout settings such as the gap between groups and the dot size are in a `LOOK` block next to the rules.

## Gallery and Settings

- **Gallery** shows every face from 1 to 30, each with its rule and its sum, followed by the summing-style comparison. Any rule that produces the wrong number of dots is marked in red. This is the main tool for tuning the grammar: edit the `RULES` block, reload the page, and check the Gallery.
- **Settings** (on the title screen, or press `4`) has three sections: the summing style for both modes, the Glance options (display time, the optional extra-challenge options, range answers, round length and how high Glance goes), and the Drift options (pace, breathing cue, labels).

## Running it

Open `index.html` in a browser. That's all: it needs no server, no install and no internet connection.

## Keyboard

| Where | Keys |
| --- | --- |
| Title | `1` Glance, `2` Drift, `3` Gallery, `4` Settings |
| Glance | type a number or a range, then `Enter`. `Esc` returns to the title screen |
| Drift | `Space` pauses, arrow keys step through numbers, `Esc` returns to the title screen |
