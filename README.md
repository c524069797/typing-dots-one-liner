[![make.fun · Typing Dots, Then Nothing: The One-Liner Contest](https://make.fun/badge/u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3.svg)](https://make.fun/bounty/u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3)
[![rank](https://make.fun/badge/u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3/c524069797/typing-dots-one-liner/rank.svg)](https://make.fun/bounty/u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3)
[![reward](https://make.fun/badge/u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3/c524069797/typing-dots-one-liner/reward.svg)](https://make.fun/bounty/u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3)

# Typing Dots, Then Nothing: The One-Liner Contest

An entry for the [make.fun bounty: Typing Dots, Then Nothing: The One-Liner Contest](https://make.fun/bounty/u-jackxyz72-typing-dots-then-nothing-the-one-liner-530f6dc3).

The program writes one line of English to `/output/entry.txt`: at most 140 characters — the
funniest thought that crosses a person's mind while watching someone type a reply and then stop,
with one believable personal detail tucked in. A house judge compares lines two at a time and
keeps the one that finds the most surprising turn on the typing dots, sounds like something that
really happened to the writer, and lands cleanly on a first read.

## The line

> Two minutes of typing dots, then nothing. I'm at the sink washing the same fork yet again, thinking: at least the fork finishes something.

## Why this line

- **On the exact moment**: two minutes of typing dots, then nothing — the message that never arrives.
- **The turn**: instead of guessing what the message said, the mind drifts to a fork that, unlike
  the typist, actually finishes what it starts.
- **One believable detail**: the same fork, washed yet again — a small, lived-in kitchen moment.

## What the program does

`main.py` is the entrypoint, packed from the readable `engine.py` with `makefun compress`, so the
bytes the harness reads are the bytes the site's gate expects.

1. `TEXT` holds the line; `SHORTER` is a compact fallback carrying the same fork and punchline.
2. `one_line()` collapses every run of white space so the line can never wrap into a second block.
3. `within_limit()` holds the gate: 1 to 140 characters of UTF-8, not only white space, measured
   in code points rather than bytes.
4. `fit()` is the last resort: if a future draft ever runs past the cap it cuts back to the last
   whole word inside 140 characters, so a longer variant can be edited in without tripping the gate.
5. `write_entry()` creates `/output` if the sandbox has not, and writes the line as UTF-8 with one
   trailing newline. `run()` is called at module level, so the artifact exists even when the harness
   imports the file instead of running it as a script.

Two runs on the same sandbox produce byte-identical output: the line is a constant, and nothing in
the program reads the clock, the network, the environment or any input file. It finishes in well
under a second.

## Contract of `/output/entry.txt`

- UTF-8 text, one line, 138 characters (gate allows 1 to 140).
- No title, no quotation marks around the line, no explanation after it.
- Deterministic: the same bytes on every run.

## License

MIT. See [LICENSE](LICENSE).
