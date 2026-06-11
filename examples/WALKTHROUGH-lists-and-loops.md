# Guided PRIMM-AI+ Walkthrough: Lists and Loops (Gemini CLI)

This is a complete, step-by-step script for two full PRIMM-AI+ cycles —
one on **lists**, one on **loops** — using the Gemini CLI port of the
starter kit. It is written for the **teacher**: it shows exactly what
the student types, what Gemini should do at each stage, the most common
wrong predictions (these are your teaching gold), and how to run it
with a full classroom.

The two exercise files already exist in this folder:

- `examples/lists_demo.py`
- `examples/loops_demo.py`

> **Before students start:** when Gemini asks *"Which chapter are you
> working on?"*, students following a classroom course (not the
> AgentFactory book) should answer with what they know, e.g.:
> *"I'm not following the book — I've covered variables, print,
> strings, + joining, str(), lists, and for loops."* Gemini will use
> that as the concept boundary.

---

## Cycle 1: Lists (`lists_demo.py`)

The program:

```python
fruits = ["apple", "banana", "cherry"]
print(fruits[0])
print(len(fruits))
fruits.append("mango")
print(fruits)
print(fruits[-1])
```

### Stage 1 — Predict (10 min)

**Student types:**

```
/predict examples/lists_demo.py
```

**What Gemini does:** reads the file, refuses to reveal the output, and
asks for (a) an exact prediction — punctuation, spacing, capitalization
included — and (b) a confidence rating 1–5.

**Student writes a prediction**, e.g.:

```
Line 1: apple
Line 2: 3
Line 3: ['apple', 'banana', 'cherry', 'mango']
Line 4: mango
Confidence: 3
```

**The four mispredictions to watch for** (each one exposes a specific
misconception):

| Wrong prediction | Misconception |
|---|---|
| Line 1 prints `banana` | Thinks indexing starts at 1 |
| Line 2 prints `4` | Thinks `len()` sees the append that happens *later* (order of execution) |
| Line 3 prints `apple, banana, cherry, mango` (no brackets/quotes) | Doesn't know printing a whole list shows its literal form |
| Line 4 prints `cherry` | Forgot the list changed — `-1` is the *last* item *after* append |

### Stage 2 — Run (5 min)

Gemini will say: *"Now run it yourself: `python examples/lists_demo.py`"*.

**Student runs it in their own terminal.** Actual output:

```
apple
3
['apple', 'banana', 'cherry', 'mango']
mango
```

Student reports back what matched and what didn't, and compares their
confidence rating to the result. A confident-but-wrong prediction is the
most valuable thing that can happen in this lesson — it's a misconception
made visible.

### Stage 3 — Investigate (15 min)

**Student types:**

```
/investigate examples/lists_demo.py
```

**What Gemini does:** first asks the student to explain the program in
their own words, then offers three investigation menus. Good prompts to
give students if they stall:

1. *Trace:* "What is `fruits` after line 1? After the append? Build a
   two-column trace table: line number → value of `fruits`."
2. *Edge case:* "What would `print(fruits[4])` do after the append?"
   (Answer: `IndexError` — the four items live at indexes 0–3.) Predict
   first, then add the line temporarily and run it. This previews the
   **Data Error** category for `/bug`.
3. *Change one thing:* "What if line 1 were an empty list `[]`? Which
   lines would crash and which would still work?" (`fruits[0]` crashes;
   `len` prints `0`; append works.)

Gemini ends every explanation with *"Run it and check."* — hold it to
that.

### Stage 4 — Modify (15 min)

**Student types:**

```
/modify examples/lists_demo.py
```

Gemini must NOT edit the file — the student edits in their own editor,
predicts the new output, then runs. The difficulty ladder:

- **Easy:** change `"cherry"` to your favorite fruit. Predict which
  output lines change. (Two of them — which two?)
- **Medium:** make line 4 print the *second-to-last* fruit instead of
  the last one. (Hint territory: negative indexes count backward.)
- **Hard:** add a line that prints how many fruits there are *after*
  the append, in the sentence form: `There are 4 fruits` — using only
  `+` joining and `str()`.

For the hard one the expected student attempt is:

```python
print("There are " + str(len(fruits)) + " fruits")
```

A very common error here is `print("There are " + len(fruits) + " fruits")`
→ `TypeError`. Don't fix it for them — have them run `/bug` (see below).

### Stage 5 — Make (20 min)

**Student types:**

```
/make a shopping list program
```

**What Gemini does:** demands a plain-English spec before any code, then
probes it. A good refined spec looks like:

> "Start with a list of 3 grocery items. Print the first item with the
> label 'First to buy:'. Add 2 more items. Print the full list and a
> sentence saying how many items there are. No user input."

Gemini then hands the implementation back to the student, who writes
`shopping.py` themselves, predicts its output, and runs it. Gemini
reviews with hints only.

---

## Cycle 2: Loops (`loops_demo.py`)

The program:

```python
total = 0
for number in range(1, 5):
    total = total + number
    print("Added " + str(number) + ", total is " + str(total))
print("Final: " + str(total))
```

### Stage 1 — Predict (10 min)

**Student types:**

```
/predict examples/loops_demo.py
```

Student writes the exact expected output plus confidence. **The three
classic mispredictions:**

| Wrong prediction | Misconception |
|---|---|
| Five "Added..." lines ending at `Added 5, total is 15` | `range(1, 5)` is exclusive of 5 — it yields 1, 2, 3, 4 |
| Only one "Added..." line | Doesn't realize the indented body repeats every iteration |
| `Final:` printed four times | Doesn't see that the unindented line is *outside* the loop |

This single program teaches the three load-bearing loop concepts:
range bounds, body repetition, and indentation as structure.

### Stage 2 — Run (5 min)

Student runs `python examples/loops_demo.py`. Actual output:

```
Added 1, total is 1
Added 2, total is 3
Added 3, total is 6
Added 4, total is 10
Final: 10
```

Compare to prediction; compare confidence to outcome.

### Stage 3 — Investigate (15 min)

**Student types:**

```
/investigate examples/loops_demo.py
```

The trace table is the star here. Have students build it on paper before
checking with Gemini:

| Iteration | `number` | `total` (after the add) |
|---|---|---|
| 1 | 1 | 1 |
| 2 | 2 | 3 |
| 3 | 3 | 6 |
| 4 | 4 | 10 |

Edge cases worth probing (predict-then-verify each):

- `range(1, 1)` — the body never runs; only `Final: 0` prints.
- `range(5)` — starts at 0, so an extra `Added 0, total is 0` line appears.
- Unindent the `print("Added ...")` line — it runs once, after the loop,
  showing only the last values. Indentation IS the program structure.

### Stage 4 — Modify (15 min)

**Student types:**

```
/modify examples/loops_demo.py
```

The difficulty ladder:

- **Easy:** make it sum 1 through 10 instead of 1 through 4. (Predict
  the final total *before* running: 55.)
- **Medium:** make it multiply instead of add. The trap: `total` must
  start at `1`, not `0` — if they forget, every product is 0. This is a
  **Logic Error** (runs fine, wrong answer) and a perfect taxonomy moment.
- **Hard:** loop over the `fruits` list from Cycle 1 instead of a range,
  printing `1. apple`, `2. banana`, ... — they'll need a counter variable
  they increment inside the loop. This bridges lists and loops.

### Stage 5 — Make (20 min)

**Student types:**

```
/make a times-table printer
```

A good refined spec:

> "Pick a number, e.g. 7. Print its times table from 1 to 10, one line
> per row, formatted like `7 x 3 = 21`. No user input."

Student implements `times_table.py`, predicts, runs. Gemini reviews with
hints. Strong students: extend the spec to print tables for every number
in a list — which combines both cycles.

---

## Two quick extras

### `/parsons` as a warm-up or exit ticket (5 min)

```
/parsons examples/loops_demo.py
```

Gemini scrambles the lines and asks for the correct ordering with a
data-dependency hint. This tests *why* the order matters (`total` must
exist before the loop adds to it; `Final` must come after the loop) —
great as a projected whole-class warm-up the next day.

### `/bug` when something breaks

When a student hits the `TypeError` from the hard Modify exercise, they
type:

```
/bug TypeError: can only concatenate str (not "int") to str
```

Gemini shows the five-category Error Taxonomy (Type, Logic,
Specification, Data, Orchestration), asks them to classify it first
(answer: **Type Error** — joining text with a number without `str()`),
then describes the fix *without patching the file*. The student applies
it, predicts, and reruns.

---

## Suggested 3-hour lesson plan (100 students, 2 sessions)

| Time | Activity |
|---|---|
| 0:00–0:15 | Teach the concept on the board (lists *or* loops), no live solutions — just the syntax and one example |
| 0:15–0:25 | **Whole-class paper Predict** on the projected demo program; everyone writes prediction + confidence on paper or a shared form |
| 0:25–0:30 | Everyone runs it; show of hands on who matched; discuss the top misprediction |
| 0:30–1:10 | Individual/pair Investigate + Modify with Gemini CLI; you and TAs circulate, looking at trace tables |
| 1:10–1:25 | Break / catch-up |
| 1:25–2:10 | Make stage: spec first (collected!), then implementation |
| 2:10–2:30 | `/parsons` exit ticket + collect prediction sheets as the accountability artifact |

**What you collect for assessment:** prediction + confidence + actual
output + one line "what surprised me", and the written Make spec. Both
are fast to skim, impossible to produce without doing the work, and the
confidence-vs-correctness gap tells you exactly what to reteach.
