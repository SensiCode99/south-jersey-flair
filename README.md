![South Jersey Flair](assets/banner.svg)

**▶ [Play free](https://games.sensicode99.com/south-jersey-flair/)** · 📱 Mobile ready · [All SensiCode99 games](https://games.sensicode99.com)

# 🍾 South Jersey Flair

A memory flair-bartending game from the Jersey Shore. The bartender performs
a flair routine — bottle flips, tin tosses, high pours — one move at a time.
Watch it, memorize it, then **repeat it back in the exact same order**.
Every round the routine gets one move longer.

**Play it here: [games.sensicode99.com/south-jersey-flair](https://games.sensicode99.com/south-jersey-flair/)**

## How to play

- **Watch** the routine: each move flashes big on stage *and* lights up its
  button below, so you can follow along anywhere.
- **Your turn:** repeat the moves in order.
  - **Desktop:** click the move buttons, or press keys **1–6**.
  - **Mobile / touch:** tap the big move buttons — they're sized for thumbs.
- **The six moves:** 🍾 Bottle Flip (1) · 🥫 Tin Toss (2) · 🍸 Pour High (3) ·
  🍒 Garnish Flick (4) · 🥃 Glass Catch (5) · 🌀 Napkin Twirl (6).
- **Scoring:** +10 per correct move, plus a round bonus of 25 × the round
  number when you nail the whole routine.
- **Crowd hype:** correct moves fill the hype meter. Fill it all the way for
  a **+50 CROWD GOES WILD** bonus.
- **Strikes:** a wrong move drops a bottle 💥. You get to watch the routine
  again and retry — but **three drops ends the show**.
- **Pause:** **P** or the Pause button.
- Round 1 is 3 moves; every round adds one more, and the routine is shown a
  little faster as you climb.
- Your **best show** (round reached + score) is saved in the browser
  (`localStorage`, shared SENSICODE99 stats key).

## Controls summary

| Action | Desktop | Mobile |
| --- | --- | --- |
| Enter a move | Click a move button, or keys **1–6** | Tap a move button |
| Start / encore | Click the button, **Enter** or **Space** | Tap the button |
| Pause / resume | **P** | Pause button |

## Tech note

One self-contained `index.html`: vanilla JavaScript and a `<canvas>` stage
(boardwalk string lights, back-bar shelves, a bobbing crowd), DOM move
buttons and overlays. Zero external assets, no build step, no dependencies —
works fully offline, just open the file in a browser. The start and game-over
panels are compact and scrollable on small screens, so the start button is
never buried. Silent by design.

## License

MIT. Copyright (c) 2026 SensiCode99.

An original game — the Hospitality Series' memory-game entry, built from
real flair-bartending moves.
