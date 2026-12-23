# Little Trek: four new paths (build spec)

This is the build spec for four paths that are now built in `index.html`. It is written so the paths can be built without further questions. Build only what is described here. Where something says "later", do not build it now.

The four new paths:

| Key | Path name | Teaches | Stops |
|---|---|---|---|
| `shape` | Shape Mountain | circle, square, triangle, star; simple AB patterns | Shape sorter, Cookie bakery, Build a house, Shape train |
| `farm` | Friendly Farm | matching, animals, homes, food | Animal homes, Mommy and baby, Feeding time, Shadow peek |
| `size` | Big and Small Meadow | big and small, ordering by size, long and short | Big or small, Hats for friends, Block tower, Snake parade |
| `letter` | Letter Lake | matching letters A, B, C, D, F, S; letter and picture; tracing | Letter fishing, Frog hop, A is for apple, Trace a letter |

Suggested build order (one path per commit or PR, test on iPad after each): Shape Mountain, Friendly Farm, Big and Small Meadow, Letter Lake. The shared changes in section 1 come first, with Shape Mountain.

---

## 0. Rules every stop must follow

These come from Brian and from how the current game already works. Read the current `index.html` first and copy its patterns; do not invent a new architecture.

1. **Playable on silent.** Every spoken prompt that asks the child to do something is also shown in the prompt bar with a picture cue: call `c.say(text, true, cue)` where `cue` is SVG (or `<b>` text such as a letter) showing exactly what to find. A child who cannot hear and cannot read must still know what to do from the cue picture alone. Never rely on a sound (an animal noise, a spoken letter name) as the only clue.
2. **No reading needed.** Words in the UI are for the grown-up. Letters in Letter Lake are the thing being learned, shown as big pictures, not instructions.
3. **Big touch targets.** Anything the child touches is at least about 90 px on an iPad (use `min(..vw, ..vh)` sizes like the existing `.bal`, `.bask`, `.fruit`). Hit tests get a 15% margin like `dragToBasket`'s `hit()`.
4. **Drag where it is natural, tap always works too.** If a stop is "put X on Y", the child drags X to Y, and tapping the right target is accepted as a fallback (same as Fruit baskets). If a stop is "pick one", tap is fine.
5. **Randomize.** Pick round content with `shuffle`, and place the right answer in a different slot each round with `placeAt(right, others, slots[r])` where `slots` is a shuffled list of slot indexes (as in `ducks` and `pickBalloon`). Add small random vertical offsets where it looks natural (`rnd(0,16)vh` like the balloons). The right answer must never be in the same slot two rounds in a row.
6. **Kind feedback.** A wrong choice gets `nudge(el)`, `sfx.boop()` and a short spoken hint that names what they picked and what to find (pattern: "That one is X. Find Y!"). A dragged item that is dropped on the wrong target slides home (reuse the `home()` animation). No score, no fail state, no timer.
7. **Help after two misses.** New shared rule (see 1.3): after two wrong tries in the same round, the right target glows (`.hint` class) until it is chosen.
8. **Rounds and dots.** Each stop has 2 to 4 short rounds. Call `c.dots(rounds.length, r)` at the start of each round. A stop should take a 3 year old about 1 to 2 minutes.
9. **Praise.** After each correct round: `sfx.yay()` and `await c.say(\`... ${pick(PRAISE)}\`)`. The star overlay, path progress, sticker and confetti are already handled by `runStop` and `celebrate`.
10. **Art.** Draw new things as inline SVG sprites in the `S` object, in the same flat, rounded, outlined style as the existing sprites (simple shapes, a dark outline or none, cheeks and simple eyes on animals). Emojis are allowed in the game, but use SVG for anything the child plays with so it looks consistent and can be recolored. Each sprite is a function returning an `<svg viewBox=...>` string, with parameters for color where useful.
11. **Leaving a screen** must stop the game: use the `c` context from `ctx()` for all waits and speech (`c.wait`, `c.say`), exactly like the existing stops.
12. **Reduced motion** is already handled globally in CSS; new animations need no extra work.

---

## 1. Shared changes (do these first)

### 1.1 Saved progress

`st` is saved under localStorage key `adventure-path-v1`. Keep that key so existing progress carries over.

- Change the default to include all six paths: `done:{count:[0,0,0,0],color:[0,0,0,0],shape:[0,0,0,0],farm:[0,0,0,0],size:[0,0,0,0],letter:[0,0,0,0]}`.
- Change `load()` so an old save (only `count` and `color`) is accepted and missing keys are filled with `[0,0,0,0]`. Write it as: after loading, `for (const k of Object.keys(PATHS)) if(!st.done[k]) st.done[k]=[0,0,0,0]`. (`PATHS` is defined later in the file, so do the fill-in inside `boot` after `load`, or move the fill-in to a small `migrate()` called from `boot`.)

### 1.2 Home screen with six paths

The home screen must still fit on one iPad screen with no scrolling, in both orientations.

- `.paths`: use `grid-template-columns:repeat(3,1fr)` in landscape and `repeat(2,1fr)` in portrait (`@media (orientation:portrait)`). Keep `align-content:center`.
- `.card`: tighten so six fit: `padding:12px`, `border-radius:28px`. `.card .art` becomes `width:min(100%,22vh)` in landscape and `min(100%,16vh)` in portrait. Title font `clamp(22px,3vw,34px)`. Stars stay.
- Shelf: six stickers. `.stk` width `clamp(48px,8vh,80px)`.
- Card colors (add classes like the existing `c-count`, `c-color`):
  - `c-shape` `#7e57c2` (purple)
  - `c-farm` `#e07b39` (barn orange)
  - `c-size` `#2a9d8f` (teal)
  - `c-letter` `#1e88e5` (lake blue)
- Order on the home screen: Counting Woods, Rainbow Garden, Shape Mountain, Friendly Farm, Big and Small Meadow, Letter Lake.
- Greeting: change the first-visit line to `"Hi! I'm Pip the bunny. Pick a path!"` (it currently names only two paths).
- Update the `<meta name="claude:search">` description and the README path list to mention all six paths.

### 1.3 Shared helpers

Add these next to `choose` and `dragToBasket`, then use them in the new stops. Refactor `dragToBasket` to call the new `dragTo` so there is one drag implementation, and check Fruit baskets still works exactly as before.

**`dragTo(stage, c, item, targets, isRight, onMiss, opts)`** returns a Promise that resolves with the target the item was dropped on (or tapped).

- `item`: the element the child drags. `targets`: array of drop elements.
- Behaviour is the current `dragToBasket`: pointer capture, `.held` while dragging, `.over` on the target under the finger, drop on the right target animates the item into it (`opts.shrink` default `.35`; pass `1` to keep full size, e.g. a roof landing on a house) and resolves; drop on a wrong target slides home and calls `onMiss(target)`; drop on nothing slides home silently; tapping a target works as a fallback.
- `opts.keep` (default false): if true, after a correct drop the item stays visible at the target position (used for Build a house, Block tower, Shape train) instead of fading out.
- Includes the pointing-hand `hintLoop` from the item toward the middle of the targets row, as now. After two misses it points at the right target instead.
- Counts misses for the help rule below.

**Help after two misses.** Both `choose` and `dragTo` count wrong tries per round. On the second miss, add class `hint` to the right element. CSS:

```css
.hint{animation:glow 1.2s ease-in-out infinite}
@keyframes glow{50%{filter:drop-shadow(0 0 12px #fff) drop-shadow(0 0 22px #ffd23f)}}
```

`choose` needs the right element to do this: find it with `btns.find(isRight)`.

**`dragMany(stage, c, items, target, isRight, onMiss)`**: like `dragTo` but several loose items and one target; resolves when every item where `isRight(item)` is true has been dropped in. Used by Cookie bakery. Wrong items dropped on the target bounce home with `onMiss`.

### 1.4 Path backgrounds

Add a `.scr` background class per path, in the same radial-gradient style as `.woods` and `.garden` (sky at the top, ground hills at the bottom, about 60% horizon):

- `.mountain`: lavender sky `#e6dcff` to pale `#f6f0ff`, purple-grey hills `#9b8ac4`, `#b3a5d6`.
- `.farm`: warm sky `#ffe9c7` to `#fff6e0`, green grass `#8cc63f`, `#a4d65e`.
- `.meadow`: light teal sky `#c9f2ec` to `#effcf8`, grass `#7ccf8a`, `#96dca0`.
- `.lake`: sky `#cfeaff` to `#eef8ff`, and the ground is water: blues `#5bb6f0`, `#3d9ee0`.

### 1.5 Path cards and stickers

Each path needs `art` (a 300x160 SVG scene for the home card, like `S.woods`) and `sticker` (a 100x100 round SVG like `S.countSticker`).

- Shape Mountain art: a purple mountain with a snow cap, a red circle sun, a yellow star, a green triangle tree, a blue square house at the foot. Sticker: purple circle with a white mountain and a yellow star.
- Friendly Farm art: red barn with white trim, a fence, a cow head peeking out, a yellow hay bale. Sticker: orange circle with a small barn.
- Big and Small Meadow art: a big tree and a small tree, a big flower and a small flower. Sticker: teal circle with a big dot and a small dot (ladybug pair, big and small).
- Letter Lake art: blue lake with a small boat whose sail shows "A", lily pads, a frog. Sticker: blue circle with a big white "ABC".

---

## 2. Shape Mountain (`shape`)

```js
shape:{name:'Shape Mountain',bg:'mountain',card:'c-shape',art:S.mountain,sticker:S.shapeSticker,
  intro:"Welcome to Shape Mountain! Let's find shapes.",
  stops:[{name:'Shape sorter',icon:..,play:sorter},{name:'Cookie bakery',icon:..,play:cookies},
         {name:'Build a house',icon:..,play:house},{name:'Shape train',icon:..,play:train}]}
```

Shapes: `SHAPES=['circle','square','triangle','star']`. New sprite `S.shape(kind, color)` draws a filled shape with a slightly darker outline, in a 100x100 viewBox, centered and about 80 units across. Also `S.hole(kind)`: the same outline filled `#3b2f5a` (a dark hole) for the sorter. Pip's prompt cue for a shape is `S.shape(kind, '#7e57c2')`.

Important: shape is the thing being learned, so the color must never be the clue. In any round, the right shape and the wrong shapes are drawn in random colors from `COL`, and the target hole or picture is a neutral dark color.

### Stop 1: Shape sorter (drag)

- 3 rounds. Each round the target shape is picked from `shuffle(SHAPES)` (no repeats).
- Layout: top half is a wooden toy box (`S.sortBox`: a brown rounded rectangle) with 3 holes in a row, one of them the target shape, the others two other shapes; holes are in shuffled order with the right one at `slots[r]`. Each hole is a drop target about `min(22vw,22vh)`.
- Bottom: one block (the target shape, random color) bobbing, draggable.
- Prompt: `"Drag the {shape} into the {shape} hole!"`, cue `S.shape(t,...)`.
- Wrong hole: `"That hole is a {other}. Find the {shape} hole!"`
- Right: block drops in (shrink), box shakes a little (`pop`), `"{Shape}! It fits! {praise}"`.

### Stop 2: Cookie bakery (drag several)

- 2 rounds. Target shape picked at random (not the same as last round).
- Layout: a baking tray with 6 cookies scattered at random positions in a grid of 6 cells (shuffle the cells): 2 of the target shape and 2 each of two other shapes. Cookies are tan `#e0b070` with a darker edge and a few sprinkle dots (`S.cookie(kind)`). Pip's plate (`S.plate`) sits to the side.
- Prompt: `"Pip wants {shape} cookies! Drag the {shape} cookies onto the plate."`, cue: two of `S.cookie(t)`.
- Uses `dragMany`. Each right cookie dropped: `sfx.pop()` and says `"Yum! One more!"` after the first. Wrong cookie on the plate: `"That cookie is a {other}. Find the {shape} ones!"` and it slides back.
- Done: Pip (small bunny sprite next to the plate) swaps to happy face, `"Two {shape} cookies! Thank you! {praise}"`.

### Stop 3: Build a house (drag, keep pieces)

- 1 round, 4 pieces: square (walls, red), triangle (roof, blue), circle (window, yellow), star (on top of the roof as a decoration, gold). Colors are fixed here because it is a picture, but the slots are dashed grey outlines of the shapes, so shape is still the clue.
- Layout: left or top, a house outline made of 4 dashed slots positioned to form a house: square slot as the body, triangle slot on top, circle slot inside the square as a window, star slot at the roof peak. Right or bottom: the 4 pieces in shuffled order, with small random offsets.
- Any piece can be picked up in any order. Each piece's right target is its own slot; dropping on another slot is a miss: `"That spot needs a {slotShape}."`. Use `dragTo` with `keep:true, shrink:1` so the piece snaps into place at full size.
- Prompt: `"Let's build a house! Drag each shape to its spot."`, cue: small house picture. After each piece: `"{Shape}!"`.
- After all 4: house gets a door drawn in, smoke puffs from the roof (CSS animation), `"You built a house! {praise}"`.

### Stop 4: Shape train (pattern, drag)

- 3 rounds, all AB patterns (two shapes alternating). Round 1 and 2: shown `A B A B A ?`. Round 3: `A B A B ?`. Shapes picked randomly per round; each shape in the pattern keeps one color within the round so the pattern is visible.
- Layout: an engine and a row of 5 or 6 train cars across the screen (`S.trainCar`), each carrying a shape; the last car is empty with a dashed outline. Below: 3 choice shapes (the right next shape A, the other pattern shape B, and one shape not in the pattern) in shuffled slots.
- Prompt: `"What comes next on the train? Drag the shape onto the empty car."`, cue: the last two filled shapes then a `?` in `<b>`.
- Wrong: `"Look: {A}, {B}, {A}, {B}... what comes next?"` and Pip's hint loop points at the empty car.
- Right: shape snaps on (`keep:true`), the train chugs off to the right (CSS translate over 1.5s), `"{A}! Choo choo! {praise}"`.
- Later (do not build now): ABC and AAB patterns for older kids.

---

## 3. Friendly Farm (`farm`)

```js
farm:{name:'Friendly Farm',bg:'farm',card:'c-farm',art:S.farmScene,sticker:S.farmSticker,
  intro:"Welcome to Friendly Farm! Let's help the animals.",
  stops:[{name:'Animal homes',..,play:homes},{name:'Mommy and baby',..,play:babies},
         {name:'Feeding time',..,play:feeding},{name:'Shadow peek',..,play:shadows}]}
```

New sprites (all face the viewer or face right, simple and friendly): `cow, pig, sheep, hen, horse, dog, cat, duck` (reuse `S.duck`), `bee`, `fish`, `bird`. Each animal sprite takes `(opts)` with `opts.baby` (draw smaller head-to-body proportions, rounder, no horns) and `opts.shadow` (draw every part filled `#2b2b3a` with no details, for Shadow peek). Building the shadow from the same sprite is important so the silhouettes match exactly.

Speech can include animal sounds as a fun extra ("The cow says moo!"), but never as the clue.

### Stop 1: Animal homes (drag)

- Data: `HOMES=[['cow','barn'],['bird','nest'],['fish','pond'],['dog','doghouse'],['bee','hive'],['pig','mud']]`. New sprites: `barn, nest, pond, doghouse, hive, mud` (mud is a brown puddle).
- 3 rounds, animals picked with `shuffle(HOMES).slice(0,3)`.
- Layout: animal at the top, bobbing, draggable. Row of 3 homes (the right one at `slots[r]`, two other homes).
- Prompt: `"Where does the {animal} live? Drag the {animal} home!"`, cue: animal + `<b>?</b>`.
- Wrong: `"That is a {home}. The {animal} lives somewhere else!"`
- Right: animal goes in (shrink), home does `pop`. `"The {animal} lives in the {home}! {praise}"` (use "in the pond", "in the nest", "in the mud" naturally; write a small phrase table).

### Stop 2: Mommy and baby (drag)

- Pairs: cow and calf, sheep and lamb, hen and chick, pig and piglet, horse and foal, duck and duckling. 3 rounds.
- Layout: the baby at the top (baby sprite), and 3 grown-ups in a row (right one at `slots[r]`).
- Prompt: `"This baby {baby} lost its mommy! Drag it to its mommy."`, cue: baby sprite + `<b>?</b>`.
- Wrong: `"That is a {animal}. Find the baby's mommy!"`
- Right: baby slides next to the parent and stays (`keep:true, shrink:.6`), both do `pop`, a small heart floats up. `"A baby {baby} and its mommy! {praise}"`.

### Stop 3: Feeding time (drag)

- Pairs: rabbit and carrot (reuse `S.bunny` and `S.carrot`), dog and bone, cow and grass, horse and apple (reuse `S.apple`), hen and corn, bee and flower. 3 rounds.
- Layout: 3 animals in a row (shuffled, right one at `slots[r]`), one food item at the bottom, draggable.
- Prompt: `"Who eats the {food}? Drag it to the hungry animal!"`, cue: food sprite + `<b>?</b>`.
- Wrong: `"The {animal} doesn't want {food}. Who does?"`
- Right: food goes into the animal's mouth (shrink), animal does `pop` and a "munch" `sfx.pop` twice. `"Yum! The {animal} eats {food}! {praise}"`.

### Stop 4: Shadow peek (tap)

- 3 rounds. Each round, one animal hides behind a bush and only its shadow shows, large, in the middle (`S.<animal>({shadow:true})`).
- Below: 3 animal buttons in full color (right one at `slots[r]`), chosen so the shapes are clearly different (avoid pairing cow with horse, or duck with hen, in the same round).
- Prompt: `"Who is hiding? Tap the animal that matches the shadow!"`, cue: the shadow itself.
- Use `choose`. Wrong: `"That is a {animal}. Look at the shadow again!"`
- Right: the shadow fades and the colored animal pops up in its place, `"Peekaboo! It's the {animal}! {praise}"`.

---

## 4. Big and Small Meadow (`size`)

```js
size:{name:'Big and Small Meadow',bg:'meadow',card:'c-size',art:S.meadow,sticker:S.sizeSticker,
  intro:"Welcome to Big and Small Meadow! Let's find big and small.",
  stops:[{name:'Big or small',..,play:bigSmall},{name:'Hats for friends',..,play:hats},
         {name:'Block tower',..,play:tower},{name:'Snake parade',..,play:snakes}]}
```

Size must be very clear: "big" is at least 2x the size of "small" in every stop. Use the same sprite scaled with CSS width, never two different drawings. All drop targets and tap targets, including small items, are still at least about 90 px; make the big item bigger rather than the small item tiny.

Prompt cue for size: a pair of the same ball sprite, big and small, with the requested one highlighted (white glow ring) and the other faded to 40% opacity. Write a helper `sizeCue(sprite, which)` for this.

### Stop 1: Big or small (tap)

- 4 rounds. Each round picks a thing from `[apple, balloon, duck, carrot, star]` (reuse sprites) and asks for big or small; across the 4 rounds ask big twice and small twice in shuffled order.
- Layout: the same sprite twice, big (about `min(34vw,40vh)`) and small (about `min(15vw,18vh)`), side by side; which side the big one is on is random each round.
- Prompt: `"Tap the {big|small} {thing}!"`, cue `sizeCue`.
- Use `choose`. Wrong: `"That one is {big|small}. Find the {other} one!"`
- Right: `"That's the {big|small} {thing}! {praise}"`.

### Stop 2: Hats for friends (drag, 2 items per round)

- 2 rounds. Friends: round 1 an elephant and a mouse; round 2 a bear and a bird (new sprites; mouse and bird small, elephant and bear big). The big friend and the small friend stand side by side, random order.
- Two hats (`S.hat(color)`, same drawing at two sizes) at the bottom in random order.
- Prompt: `"The friends need hats! Drag the big hat to the big friend, and the small hat to the small friend."`, cue: big hat on big head and small hat on small head, as a tiny picture.
- Each hat can be dragged; its right target is the friend of the same size. Use `dragTo` per hat with `keep:true, shrink:1` and position the hat on the friend's head. Wrong: `"Oops, that hat is too {big|small}!"` (if a big hat goes on a small friend, show it sliding down over the eyes for half a second before it slides home; this is the fun part).
- When both hats are on: both friends bounce, `"Now everyone has a hat! {praise}"`.

### Stop 3: Block tower (drag, ordering)

- 2 rounds: 3 blocks in round 1, 4 blocks in round 2. Blocks are rounded squares in different colors and sizes; width steps of at least 25% between sizes. Blocks lie at the bottom in shuffled order.
- One drop target: the top of the tower (the ground spot first). The right block is always the biggest one not yet placed.
- Prompt (first block): `"Let's build a tower! Start with the biggest block."`, then `"Now the next biggest!"`. Cue: a small picture of a finished tower (big at the bottom, small on top).
- Wrong (a smaller block too early): the block wobbles on top and slides off: `"Oops, it wobbles! Find a bigger block."`
- Right: block stacks (`keep:true, shrink:1`), the drop target moves to the new top.
- Done: a little star lands on top of the tower, `"What a tall tower! {praise}"`.

### Stop 4: Snake parade (tap, long and short)

- 3 rounds, alternating "longest" and "shortest" (start with "longest"; random after that is fine).
- Three friendly snakes (`S.snake(color, length)`, a wavy body with a round smiling head; length as number of body segments, e.g. 3, 5, 8) in a column, random order, each a full-width button.
- Prompt: `"Tap the longest snake!"` or `"Tap the shortest snake!"`, cue: two small snake pictures, one long and one short, with the requested one highlighted (same style as `sizeCue`).
- Use `choose`. Wrong: `"That snake is not the {longest|shortest}. Look again!"`
- Right: the snake wiggles (CSS animation) and slithers off. `"That's the {longest|shortest} snake! {praise}"`.

---

## 5. Letter Lake (`letter`)

```js
letter:{name:'Letter Lake',bg:'lake',card:'c-letter',art:S.lake,sticker:S.letterSticker,
  intro:"Welcome to Letter Lake! Let's find letters.",
  stops:[{name:'Letter fishing',..,play:fishing},{name:'Frog hop',..,play:frogHop},
         {name:'A is for apple',..,play:letterPics},{name:'Trace a letter',..,play:trace}]}
```

Letter set for age 3: `LETTERS=[['A','apple'],['B','ball'],['C','cat'],['D','dog'],['F','fish'],['S','sun']]`. Uppercase only. Letters are drawn as text in the Fredoka font, weight 700, very large (at least 64 px), dark ink `#25323b` on white or on a light shape. Use `<b>` with the letter inside cue chips, like the counting cues.

Because this path is about matching shapes of letters, the matching tasks are fully visual (match a letter to the same letter), so they work on silent. Speech adds the letter name and sound: say `"A, like apple!"` after a correct answer. Never speak the letter as the only clue.

When choosing wrong options, avoid look-alike pairs in the same round at this age: do not put B with D, C with S, or E with F together.

### Stop 1: Letter fishing (drag)

- 3 rounds. Each round a target letter from `shuffle(LETTERS)`.
- Layout: a boat at the top with a flag showing the target letter large. Three fish swim gently left and right in the water (CSS sway), each with a letter on its side: the target and two others, right one at `slots[r]`.
- Prompt: `"Catch the fish with the letter {L}! Drag it into the boat."`, cue `<b>{L}</b>` plus a small fish.
- Here several items are draggable and there is one target, so use `dragMany` with all three fish as items and the boat as the target; `isRight` checks the fish's letter, and the round ends when the one right fish is in. A wrong fish dropped in the boat jumps back into the water with a splash (`nudge`) and `"That fish has the letter {X}. Find {L}!"`. Tapping the right fish also works.
- Right: fish lands in the boat, `"{L}! {L}, like {word}! {praise}"`.

### Stop 2: Frog hop (drag)

- 3 rounds. Each round a target letter.
- Layout: Frog (`S.frog`) on the near bank at the bottom; three lily pads across the water, each with a letter, right one at `slots[r]`, random vertical offsets.
- Prompt: `"Help the frog hop to the {L} lily pad! Drag the frog."`, cue `<b>{L}</b>` on a small lily pad.
- Use `dragTo` with the frog as the item and pads as targets (`keep:true, shrink:1`; on a right drop the frog does a hop animation onto the pad). Wrong: the frog slides back to the bank, `"That lily pad says {X}. Find {L}!"`.
- Right: `"Ribbit! {L}, like {word}! {praise}"`.

### Stop 3: A is for apple (drag)

- 3 rounds. Each round picks one pair from `LETTERS`.
- Layout: a picture card at the top (the word's sprite: reuse `S.apple`, a new `S.ball`, `S.cat` from Friendly Farm, `S.dog`, `S.fish`, a new `S.sun`), draggable. Below: 3 letter tiles, right one at `slots[r]`.
- Silent support: the prompt cue shows the picture and its letter together (`S.apple() + <b>A</b>`), so a child without sound can still match it. This stop is about learning that the picture goes with the letter, so showing the answer in the cue is fine.
- Prompt: `"{Word} starts with {L}! Drag the {word} to the letter {L}."`
- Wrong: `"That is the letter {X}. {Word} starts with {L}!"`
- Right: picture shrinks into the tile, tile does `pop`, `"{L} is for {word}! {praise}"`.

### Stop 4: Trace a letter (drag along a path)

- 2 rounds, letters from an easy-to-trace set: `TRACE=['L','T','O','C','I']` (random 2, no repeats).
- Each letter is defined as strokes, each stroke a list of points in a 100x100 box, for example: `L: [[[30,15],[30,85]],[[30,85],[72,85]]]`, `T: [[[20,18],[80,18]],[[50,18],[50,88]]]`, `I: [[[50,15],[50,85]]]`, `O` and `C` as arcs sampled every 10 degrees (C opens to the right, starts at the top right).
- Layout: a big square drawing area (`min(70vw,62vh)`), an SVG with the letter drawn as a thick light grey road (stroke width about 14 units, round caps), the current stroke shown with white dots along it, a green pulsing start dot and a small arrow showing direction.
- Interaction: the child drags a finger (or the frog sprite as a "pen"; finger only is fine) from the start dot along the stroke. Resample each stroke into points about 2 units apart. While the finger is within a tolerance (about 12 units, scaled to screen) of the next points, advance and draw the done part in a bright color (`COL.blue` for round 1, `COL.red` for round 2). Lifting the finger keeps progress; putting it down again near the furthest point continues. Going off the path just stops advancing; no buzz, no reset.
- Each stroke done: `sfx.ding`, and the next stroke's start dot appears. Use `hintLoop` to show the hand tracing the current stroke after 2 seconds idle.
- Prompt: `"Trace the letter {L}! Start at the green dot."`, cue `<b>{L}</b>`.
- Letter done: the letter fills with color and sparkles, `"You wrote {L}! {praise}"`.
- Tap fallback: none needed, but if the child has not made progress for 20 seconds, Pip's hand hint plays again and the tolerance doubles.

---

## 6. Later, for older kids (do not build now)

Each path can grow from age 3 toward 8 with a "Level 2" that unlocks after the path's sticker is earned. Ideas only, to keep the structure in mind:

- Shape Mountain: more shapes (oval, rectangle, heart, diamond), ABC and AAB patterns, build pictures from 6 to 8 pieces.
- Friendly Farm: farm vs wild vs ocean animals sorting, simple animal facts.
- Big and Small Meadow: order 5 things, compare heights and weights on a seesaw, half and whole.
- Letter Lake: all 26 letters, lowercase matching, first-sound picture choice without the letter shown, spelling 3-letter words with letter tiles.

---

## 7. Done checklist for each path

- [ ] The path card shows on home with its art, name and 4 star slots; six cards fit with no scroll on iPad landscape and portrait.
- [ ] Old saves still load and keep their Counting Woods and Rainbow Garden stars.
- [ ] Pip can be dragged along the trail to each stop (existing trail code, no changes needed beyond the new PATHS entry).
- [ ] Every stop plays start to finish by drag and by tap fallback.
- [ ] With the iPad muted, every round can be solved from the prompt bar picture alone.
- [ ] Wrong answers never block progress; the hint glow appears after 2 misses.
- [ ] The right answer moves between rounds.
- [ ] Finishing all 4 stops gives the path's sticker and confetti, and the sticker shows on the home shelf.
- [ ] Back and Home buttons stop speech and the game immediately.
- [ ] README lists all six paths.
