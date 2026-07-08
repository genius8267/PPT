# deck — theme-agnostic presentation slide generator (Claude Code skill)

Generates premium presentation slides as **gpt-image renders** driven from Claude Code,
for any brand and any language (KO / EN / mixed). Slides are rendered one at a time from a
per-slide prompt template, gated by language-aware spelling/number checks, then finished
with deterministic Pillow post-processing (verbatim text patching, screenshot preservation,
resize to 1920x1080).

## Repository layout

```
deck/
├── SKILL.md                                # skill definition & pipeline instructions
└── templates/
    ├── theme-contract-template.yaml        # minimal load-bearing theme spec (with neutral fallbacks)
    └── slide-prompt-template.md            # per-slide image-generation prompt skeleton
```

## Requirements

1. **Claude Code** (CLI or desktop) — this is a skill, invoked as `/deck` or by asking for
   "slides / deck / presentation images".
2. **codex CLI** on PATH, authenticated to an account with **gpt-image** access — every
   slide is one image-generation call that saves a PNG and prints its absolute path.
3. **Python 3 + Pillow** (`pip install pillow`) — post-processing: typesetting verbatim
   strings (names, dates, quotes), patching killer words, compositing real screenshots,
   final resize.
4. **Fonts** for the patch step (defaults are macOS paths; override in the theme contract):
   - KO: `/System/Library/Fonts/AppleSDGothicNeo.ttc`
   - EN: `/System/Library/Fonts/Helvetica.ttc`
5. **Optional brand assets** — a reference slide PNG (style anchor), a wordmark with alpha
   channel, real product screenshots. With none of these, the neutral zero-config theme
   (`neutral-v1`) is used.

## Install

```bash
mkdir -p ~/.claude/skills
cp -R deck ~/.claude/skills/deck
```

Then in Claude Code: `/deck make me a 10-slide pitch deck for <topic>`.

## How it works

1. **Theme intake** — fill `theme-contract-template.yaml` from the user's reference
   slide / brand assets (or neutral defaults) and show it for approval before rendering.
2. **Per-slide render** — instantiate `slide-prompt-template.md` with the contract fields,
   the slide's verbatim body content, per-language CRITICAL SPELLING callouts, and an
   exhaustive numbers whitelist; render via codex → gpt-image.
3. **Gate & patch** — reject renders containing killer-word misspellings or off-whitelist
   numbers; Pillow-typeset verbatim strings and composite unmodified screenshots.
4. **Merge** — resize/assemble finals at 1920x1080.

For the IntuneLabs IR house style specifically, use the separate `/ppt` skill instead.
