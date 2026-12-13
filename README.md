# Visual Diff Gate — Lite

A free skill from the Hangry Software Skill Library.

**Hangry Software Skill Library — independent skills for use with Meta Muse. Not affiliated with, sponsored, or endorsed by Meta.**

This skill is for **Meta Muse** (the personal agent), not Anthropic Claude.

## What it does

Visual Diff Gate Lite makes your agent verify any claim about how something
looks — a screen, a page, a render, a chart, an edited image — by comparing
it against a real capture of the thing itself, side by side, under matched
conditions, before the claim is reported as matching, correct, fixed, or
done.

The rule it enforces is one sentence: **no reference, no verdict.** A visual
claim checked against a redrawn stand-in, a stale capture, or no capture at
all comes back UNVERIFIED, in those words.

## The checklist it enforces

Every visual claim is walked against eight defect classes, in order:
missing element · extra element · geometry · color and value · text and
labels · alignment and spacing · state · artifacts. The verdict per claim is
MATCH, DEFECT (class and location named), or UNVERIFIED.

## The measurement it ships with

Run the gate on your next three visual claims. It is working if all three
carry a verdict backed by a matched reference pair, and zero pass on
description alone.

## Files included

- `visual-diff-gate-lite/SKILL.md` — the skill itself (open Agent Skills
  format: frontmatter plus instructions).
- `visual-diff-gate-lite/skill.yaml` — Muse-harness metadata, including the
  measurement above in machine-readable form.
- `LICENSE` — MIT License.
- `README.md` — this file.

## How to use it

The Muse app has no official flow for installing third-party skills today.
The routes that exist:

1. **Paste** the contents of `SKILL.md` into a Muse chat and ask Muse to
   follow it. Works today, for that conversation.
2. **Ask your Muse to save it** as a custom skill for reuse. This is a
   community-documented route, not a Meta-documented one.
3. **Folder install** in an agent harness that reads the standard
   `SKILL.md` format: place the `visual-diff-gate-lite` folder where your
   harness loads skills from.

## The library

More skills, and the founding shelf now in preparation:
**https://hangrysoftware.com/skill-library**

## License

MIT License. Copyright (c) 2026 Hangry Software LLC. See `LICENSE`.
