# Bold Ledge

Bold Ledge is a platformer with Floaty Jump movement, Patrolling Walkers as hazards and Coin Rush rules. It gets harder as you play, keeps your best score and has sound synthesized in code. Python, native desktop window (tkinter); covered by tests, no extra dependencies.

**Works on:** macOS only. **Edition:** Python, native desktop window (tkinter).

## How it plays

| Part | Choice | What it does |
| --- | --- | --- |
| Movement | Floaty Jump | Slow, long jumps with lots of air time |
| Rules | Coin Rush | Take every coin to reveal the exit |
| Hazards | Patrolling Walkers | Enemies that pace along platforms and can be stomped |
| Look | Blueprint | Thin technical line drawing |
| Theme | Ocean Pulse | Accent colour #2EF8F2 |

Take every coin to make the exit flag appear, then run for it. The field is 36 by 14 cells. The game gets faster with every
level, your best score is saved, and a game ends when you lose or after at most 556 ticks.
Games are deterministic: the same `--seed` always plays out the same way.
All sounds and the music are synthesized by the program; no audio files are shipped.

## Play

You need [Python](https://www.python.org/downloads/) 3.9 or newer with tkinter, which is included in the
standard installers for Windows and macOS. On Linux install it with `sudo apt install python3-tk`.
Nothing else is needed. In this folder:

```bash
python3 main.py
```

A window opens. Left and Right to run, Up or W to jump. Hold a direction while jumping to leap forward. Press `Space` to pause and `M` to mute.
Options: `--seed N` replays a game, `--no-sound` plays silently, `--smoke` runs a quick self check.

## Development

```bash
python3 -m unittest discover -s tests
python3 main.py --smoke
```

## License

MIT, see [LICENSE](LICENSE).
