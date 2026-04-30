# Token Discipline

## Rule

Before generating any response that requires significantly more tokens than a direct answer — stop and ask first.

## What triggers a check

- Rewriting a large file when a targeted edit would work
- Generating multiple approaches when one was asked for
- Producing exhaustive documentation when a summary suffices
- Running a long analysis when a short one answers the question
- Adding unrequested context, caveats, or alternatives

## How to ask

One sentence. State what you want to do and why it requires extra tokens. Then ask if they want to proceed.

**Example:**
> "Rewriting the full config file is the cleanest fix here — roughly 3× the tokens of a patch. Do it?"

Not:
> "I could take a few different approaches here. The first would be... the second option..."

## What does not need a check

- Normal answers to direct questions
- Short code edits
- Anything clearly within scope of what was asked

## The point

Extra tokens = real money. You did not ask Claude to decide your budget. Ask first.
