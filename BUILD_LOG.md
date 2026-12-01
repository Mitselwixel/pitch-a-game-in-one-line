# Build log — Pitch a Game in One Line

## What was built

A single-file Python entry (`main.py`, stdlib only, deterministic, no
network / randomness / clock) that writes one original game pitch to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (fallback `/output`), mode `0644`, with
a self-check on every run: round-trip byte-identical, valid UTF-8,
1–140 characters, exactly one line, no trailing whitespace — hard fail
on any violation.

## Why this line was chosen

The brief asks for one line that names an original game, shows its hook,
and makes an editor want to play it before reading anything else — judged
pairwise on originality, clarity, and want-to-play. The line casts the
player in a role games almost never offer: not the hero, but the hero's
understudy. That single flip creates the whole game in the reader's head
— a stealth-comedy loop of sabotaging quests just enough to take the
stage, while the crowd must never suspect you. It is specific (quests,
stage, crowd), funny (the "hero" is the obstacle), and instantly
understandable with no genre-mashup jargon. The tension is built in:
sabotage too little and you stay in the wings; sabotage too much and
you get caught.

Entry (verified locally, 136 characters):

> In 'Understudy', you're the hero's understudy: sabotage his quests just enough to take the stage, without the crowd ever suspecting you.

The first draft ended "steal the stage, without the audience ever
knowing." The revision tightens it: "take the stage" is the understudy's
own goal in their own words, and "without the crowd ever suspecting you"
names the stealth stakes outright — the reader now feels the risk of
getting caught, which is the game's tension.

## Local verification

- `python3 main.py` with `MAKEFUN_OUTPUT_DIR` set to a temp folder:
  exit code 0.
- `entry.txt`: one line, no trailing newline, valid UTF-8, mode 0644.
- Character count checked against the 1–140 limit (see run output).
- After a first passing run, `main.py` was revised once more (a real
  improvement edit) and re-run; verification passed again.
