# Dodge — a notebook game

A tiny arcade game that looks like it was doodled in a school exercise book: ruled
paper, wobbly biro lines, red-ink hazards. One HTML file, no dependencies, no build step.

**Play:** https://ohiabir-cell.github.io/neon-dodge/

## Controls

- **Touch / mouse** — drag anywhere on the page. The pod eases toward your finger; it does
  not teleport, so small drags give fine control and big drags give fast movement.
- **Keyboard** — `←` `→` or `A` `D` to steer, `Space` / `Enter` to start or retry,
  `P` / `Esc` to pause, `M` to mute.
- **Pause** — the `pause` button in the bottom-left corner, `P`, or just switching away
  from the tab. The clock stops while paused, so you don't lose a run to a phone call.

## Rules

- Stay off the **red shards**. They fall faster as your level creeps up, and they now
  **bounce off each other**, so the field gets crowded and unpredictable.
- Catch **green shields** (a sketched shield with a plus). Each one draws a ring around the
  pod and eats one hit for you. Up to three at a time.
- Score is survival time × 10. Best score is stored in your browser.

## Sound

All audio is synthesised with the Web Audio API — no audio files at all.

- **Music** — a slow pentatonic line over a soft low drone, ~77 BPM, quietly under
  everything. It fades in when you press play, stops on pause, and fades out on game over.
- **Effects** — pencil tap on start, two plucks for a shield, a paper-crumple when a shield
  breaks, a little chime on each level, and a descending three-note phrase plus a low thud
  when you die.

The browser only allows audio after a tap, so it begins when you press **play**. Toggle it
with the `sound: on/off` button in the corner (or `M`).

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## License

MIT
