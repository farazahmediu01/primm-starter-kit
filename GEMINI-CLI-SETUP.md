# Using the PRIMM-AI+ Starter Kit with Gemini CLI

This repo now contains a full Gemini CLI port of the PRIMM-AI+ kit,
alongside the original Claude Code version. Both use the same pedagogy;
only the configuration files differ.

| Layer | Claude Code | Gemini CLI |
|---|---|---|
| House rules | `CLAUDE.md` | `GEMINI.md` |
| Stage commands | `.claude/commands/*.md` | `.gemini/commands/*.toml` |
| Read-only stages | Plan Mode (Shift+Tab) | Enforced by rules in `GEMINI.md` + default approval mode |

## Student setup (one time)

### 1. Install Node.js 20+ then Gemini CLI

```bash
npm install -g @google/gemini-cli
```

### 2. Get the kit

Clone or copy this folder. The files Gemini CLI needs are `GEMINI.md`
and the `.gemini/` folder — they must sit in the folder where students
will work.

### 3. Start Gemini CLI in the project folder

```bash
cd primm-ai-starter-kit
gemini
```

On first run, sign in with a personal Google account for the free tier.

### 4. Verify the setup

Inside Gemini CLI, ask:

```
What rules are you following for this session?
```

It should describe PRIMM-AI+ and the three rules (from `GEMINI.md`).
Then type `/` and confirm these seven commands appear:

`/predict` `/investigate` `/modify` `/make` `/primm` `/bug` `/parsons`

### 5. Answer the chapter question

Gemini will ask which chapter you're on. If you're following a
classroom course instead of the AgentFactory book, answer with the
concepts you've covered, e.g.:

```
Not the book — I've covered variables, print, strings, str(), lists, and for loops.
```

## Important: stay in default approval mode

Gemini CLI has no Plan Mode. The Predict and Investigate stages are
kept read-only by the rules in `GEMINI.md`. Students should **not**
enable auto-accept (Shift+Tab) or YOLO mode — the default
ask-before-every-edit mode means no file changes happen without the
student's explicit approval, which is exactly the discipline PRIMM
wants.

## There is still no `/run` command

Running code is the student's job: `python file.py` in their own
terminal. Comparing their written prediction to the real output is
where the learning happens — never delegate it.

## Start here

Work through `examples/WALKTHROUGH-lists-and-loops.md` — a complete
guided two-cycle lesson (lists, then loops) with the exercise files
`examples/lists_demo.py` and `examples/loops_demo.py`.
