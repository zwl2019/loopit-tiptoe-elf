# TIPTOE ELF

**Topic tag:** 圣诞节

**Recommendation:** Hold to tiptoe, release to freeze. Place every gift under the tree without waking the dog.

## About

A quiet Christmas Eve stealth game. You are the elf on gift duty: carry twelve
presents, four per room, across the Living Room, the Hallway and the Kids'
Room, and tuck each one under the tree. The house dog is asleep on the rug —
but its ears twitch before it listens, and the old floorboards creak. Time
your tiptoes, pick your lane, and freeze at exactly the right moment. Get
caught three times and the dog wakes the whole house; place the last gift and
the family wakes to a Christmas surprise.

One full run takes about 2–3 minutes. Difficulty rises each room: the dog
sleeps for shorter stretches, listens for longer, and creaky floorboards
multiply (3 → 5 → 7). Each room also has its own twist: a cat naps on the
Hallway stairs and its occasional meow distracts the dog, giving you a free
window to move; the Kids' Room floorboards are wider and squeak louder.
Clear a room without a strike for a CLEAN ROOM bonus that forgives one
earlier strike, and every strike tells you exactly what gave you away.

## How to play

- **Hold** anywhere (touch or mouse) to tiptoe toward the glowing target —
  the gift sack when your hands are empty, the tree when you are carrying.
- **Slide up / down** while holding to change lane and dodge the pale,
  cracked creaky floorboards. Stepping on one makes noise and fills the
  dog's ALERT meter.
- **Release** to freeze. When the dog's ears twitch it is about to listen;
  moving while it listens fills the ALERT meter fast. A frozen elf is
  invisible — even standing on a creaky board.
- Place **4 gifts per room** across **3 rooms** (12 total). Being caught sends
  you back to the start of the current trip; **3 strikes** ends the run.
- Buttons: pause and sound (top right), plus Play Again / Menu on the
  settlement screens. Keyboard also works: hold **Space** to tiptoe,
  **↑ / ↓** to steer, **P** to pause, **M** to mute.

## Tech notes

- Single self-contained `index.html`: inline CSS/JS, Canvas 2D, zero external
  requests or assets, no SharedArrayBuffer. Just open it in a browser.
- Portrait-first layout (390×844 design space, letterboxed to fit, e.g.
  360×800 without cropping), DPR capped at 2.
- 60 fps friendly: room backdrops are pre-rendered once per room, particles
  are capped and halved automatically on low-end hardware or if the frame
  rate sags, and there are no heavy shadow/blur effects.
- All sound is procedural WebAudio synthesis — wood creaks, the dog's
  breathing, ear-twitch rustles, tiptoe steps, gift bells and barks.
- All in-game text is in English.
