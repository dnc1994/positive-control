# Positive Control

A browser game that walks one US nuclear launch order down the whole chain of command, through all three legs of the triad.

You play five stations in turn:

1. **President** — join the conference, open the satchel, choose, authenticate, give the order.
2. **Pentagon** — format the emergency action message, verify it, transmit.
3. **Land** — a Minuteman launch control center: authenticate, enable, key turn, second vote.
4. **Sea** — an Ohio-class submarine: unlock the firing keys, hover at launch depth, fire.
5. **Air** — a B-52H alert crew: scramble, take off, copy the order, unlock.

A debrief compares your times with public estimates and lists the sources.

## Accuracy

The procedure follows public sources (Congressional Research Service, US Air Force, National Park Service, Los Alamos, PBS NewsHour and others, linked in the game's debrief). Every code, message layout and crew call-out is invented; the real ones are classified.

## Run it

The game is a single self-contained file. Open `index.html` in a browser. It needs no build step and no server. Fonts load from Google Fonts and fall back to system fonts offline. Progress is saved automatically in `localStorage`, and synthesized audio can be toggled from the top bar.

## Controls

Mouse or touch throughout. Keyboard shortcuts: digits, arrow keys and `Enter` for the enable code; `F` + `J` for the key turn; `Space` for the submarine safe dial; arrow keys or `W`/`S` for depth; letters, digits and `Backspace` to copy the radio message.
