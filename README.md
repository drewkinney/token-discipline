# Token Discipline

A single-rule CLAUDE.md snippet that stops Claude from spending your tokens without asking.

## The Problem

Claude defaults to the most thorough answer it can produce. That means:

- Rewriting whole files when you asked it to fix one line
- Offering three approaches when you wanted one
- Adding context, caveats, and alternatives you didn't request
- Running a long analysis when a short one would have answered the question

Every one of those decisions costs tokens — and tokens cost money. Claude made that call on your behalf, without asking.

## What This Does

Adds a rule to your `CLAUDE.md` that requires Claude to pause before generating any response that's significantly larger than a direct answer would be, and ask first in a single sentence.

**What that looks like in practice:**

> "Rewriting the full config file is the cleanest fix here — roughly 3× the tokens of a patch. Do it?"

Instead of:

> "I could take a few different approaches here. The first option would be to rewrite the config entirely, which gives us a clean slate. The second option..."

Claude asks. You decide. That's it.

## What Triggers a Check

- Rewriting a large file when a targeted edit would work
- Generating multiple approaches when one was asked for
- Producing exhaustive documentation when a summary suffices
- Running a long analysis when a short one answers the question
- Adding unrequested context, caveats, or alternatives

## What Does Not Need a Check

- Normal answers to direct questions
- Short code edits
- Anything clearly within scope of what was asked

## Installation

### Option 1: Global (applies to all Claude Code sessions)

Append the contents of `CLAUDE.md` to your global Claude config:

```bash
cat CLAUDE.md >> ~/.claude/CLAUDE.md
```

### Option 2: Per-project

Copy `CLAUDE.md` into your project root, or append it to an existing project `CLAUDE.md`:

```bash
cat CLAUDE.md >> /path/to/your/project/CLAUDE.md
```

### Option 3: Manual

Copy the contents of `CLAUDE.md` and paste them into any existing `CLAUDE.md` file.

Claude Code loads `CLAUDE.md` files automatically at session start — no other configuration required.

## How It Works

`CLAUDE.md` is a plain markdown file that Claude Code reads at the start of every session. Instructions in it shape Claude's behavior for that session. This rule gets loaded alongside whatever else is in your config and applies globally to all responses until the session ends.

The rule is intentionally minimal. It doesn't restrict what Claude can do — it just requires a one-sentence check-in before doing something expensive you didn't explicitly ask for.
