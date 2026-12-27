---
name: steampunk-puppetry
description: >-
  Builds steampunk puppet animations and videos in code with three.js: brass and copper robots or animals on strings,
  gears that mesh, gauges, bulbs, springs, pipes, steam, solid metal letters and a leather workbench under a macro lens,
  exported as MP4 (vertical 9:16 or any size). Use when something should look steampunk, clockwork, Victorian machine,
  brass puppet or scrap metal robot, or when the user asks for marioneta de latón or engranajes. Not for wooden puppets,
  modern robots, or real mechanical design.
license: MIT
metadata:
  author: Ricardo Xalma (CostaCX)
  version: "1.0.0"
---

# Steampunk Puppetry

A brass puppet is funny because **it is a machine that has a character**. `assets/brass.js` has the metal, the gears and the instruments, `assets/stage.js` the lens and the light, and `assets/scene.js` a finished example.

Answer, and write the lettering, in the user's language.

## The seven rules

1. **Everything has a job.** A pipe goes from one place to another, and a gear touches another gear.
2. **Three metals, not one.** Brass for the big parts, copper for the warm ones, iron or steel where it bends.
3. **Metal needs something to reflect.** Keep the window and the warm lamps of the workshop.
4. **Small.** Bolts, a shelf out of focus and a close camera say that the puppet is the size of a hand.
5. **Steam is punctuation.** One puff at each step, and one big cloud for the big joke.
6. **The needle tells the story.** When the gauge goes up, everybody knows what comes next.
7. **A face with few parts:** two bulbs with lids, and something that moves under them.

## Steps

1. **Choose the character and what it is made of.** Think of taps, lamps, kettles, clocks and trumpets.
2. **Copy** `assets/` to a working folder. Rewrite `scene.js` for the user's subject: it is a CostaCX example, so change the character, the words and the signature.
3. **Build the trunk** in one group, and make the arms and legs with `limb`.
4. **Write `act(t, studio)`:** first the trunk, then the hands and feet, then the strings, the steam and the camera.
5. **Let the parts react:** eyes, hat and needle move a little when the body moves a lot.
6. **Contact sheet:** `python3 scripts/capture.py FOLDER sheet 1 3 5`. Look at one frame at full size too: `sheet 3 --size 1080x1920 --stills`.
7. **Video:** `python3 scripts/capture.py FOLDER video` writes `video.mp4` with sound. Watch it before delivering it.

`MANUAL.md` has every tool, a worked example and ready-made prompts. `examples/snail.js` is that example, ready to copy over `assets/scene.js`.

## How it moves

- **Heavy and quick.** Metal starts late and stops at once, with a click.
- **The hip goes up and down,** and the feet stay on the bench. `limb` does the knees.
- **Gears never slide.** Use `train`, or turn each one by the teeth of its neighbour.
- **A string is tight when it pulls,** and it hangs when the puppet rests.
- **Too much pressure has three steps:** the needle, the shaking and the bang.

## Before rendering

- [ ] No gear crosses its neighbour, and they turn in opposite directions.
- [ ] Feet touch the bench. Look at the shadow.
- [ ] You can read the letters: the light side of the metal looks to the camera.
- [ ] The strings do not cross the face.
- [ ] For vertical social video: the words are in the upper third, and nothing important touches the edges.

## Do not

- Glue gears where they do nothing.
- Make all of it the same gold.
- Cover the character with steam for more than half a second.
- Leave "COSTACX", its robot or its website in someone else's video.

## Requirements

`pip install -r scripts/requirements.txt`, Chrome or Chromium, and ffmpeg. The font is included, so it works offline. It has the letters of the western European languages.
