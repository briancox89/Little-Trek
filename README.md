# Little Trek

A learning game for young kids, starting at age 3. Twelve paths, each with four activities:

- **Counting Woods**: count things from 1 to 5.
- **Rainbow Garden**: find red, blue, yellow and green.
- **Shape Mountain**: circle, square, triangle, star and simple patterns.
- **Friendly Farm**: animal homes, babies, food and shadows.
- **Big and Small Meadow**: big and small, ordering by size, long and short.
- **Letter Lake**: the letters A, B, C, D, F and S, and tracing.
- **Bedtime Trail**: brush teeth, take a bath, put on pajamas, tuck Pip in.
- **Feelings Forest**: happy, sad, sleepy and silly faces, and cheering up a friend.
- **Head to Toe Hill**: ears, nose, tummy, hands and toes, and getting dressed.
- **Vehicle Road**: drive a bus, load a truck, stop and go, where vehicles go.
- **Weather Hill**: puddles, a snowman, dressing for the weather, watering flowers.
- **Helper House**: put toys away, match socks, set the table, wash dishes.

The home screen shows six paths at a time. The round arrow, or a swipe, turns the page.

Children pick the friend who walks the path with them (bunny, kitty, puppy or froggy) and can play any stop in any order.

## Design rules

- Made for iPad and tablets in the browser. Big tap targets, no reading needed.
- Feels like an app: no pinch or double-tap zoom, no page scrolling or text selection. Add it to the Home Screen from Safari's Share menu to play full screen.
- Drag to play: the child drags Pip along the path to the next stop (a pulsing stop, a dotted trail and a pointing hand show the way). Tapping Pip, the next stop or Go still works.
- In Fruit baskets the child drags each fruit into the matching basket. The wrong basket sends it gently back.
- Rub to clean: in the brushing, washing and watering activities the tool jumps to the child's finger, so there is nothing to aim for.
- Gentle start: the first round of a choosing activity has one fewer choice, and the right answer glows after a wrong try.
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
