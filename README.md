# Little Trek

A learning game for young kids, starting at age 3. Pip the bunny guides them down two paths:

- **Counting Woods**: count things from 1 to 5.
- **Rainbow Garden**: find red, blue, yellow and green.

## Design rules

- Made for iPad and tablets in the browser. Big tap targets, no reading needed.
- Playable on silent. Every spoken cue is also shown as a picture (the color or number to find), so the game works with the sound off.
- The voice uses the browser's built-in speech, so there are no audio files.
- Progress is saved in the browser (localStorage).

## Run it

It is a single file with no build step. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000 on the tablet (same network) or computer.

## Play it on GitHub Pages (optional)

In the repo settings, turn on Pages from the `main` branch, root folder. The game will be at `https://briancox89.github.io/Little-Trek/`.
