# Mini manual

## 1. Make your first machine

Copy the `assets` folder, and replace `scene.js` with this. It is also in `examples/snail.js`:

```js
// snail.js: second example. A clockwork snail that is in a hurry. Copy it over assets/scene.js to see it.
import { run, ease, ramp, mix } from './stage.js';
import { group, lathe, pipe, ball, ring, tube, gear, train, gauge, bulb, spring, steam, workshop, clutter, box } from './brass.js';
const { sin, cos, PI, min, abs, floor } = Math; workshop(); clutter(4);
const snail = group(), body = group(0, 0, 0, snail); pipe([[-2.1, 0.12, 0], [-1.2, 0.3, 0], [0.2, 0.36, 0], [1.2, 0.5, 0], [1.75, 1.2, 0], [1.9, 1.75, 0]], 0.3, 'copper', body); for (let i = 0; i < 6; i++) ring(0.32, 0.045, 'gold', -1.1 + i * 0.42, 0.32 + i * 0.02, 0, body).rotation.y = PI / 2; const face = group(1.95, 1.85, 0.1, body); ball(0.42, 'brass', 0, 0, 0, face); ring(0.4, 0.05, 'copper', 0, 0, 0, face);
// the shell: a pipe that goes round and round, and the clockwork in front of it
const shell = group(-0.45, 1.75, 0, snail), coil = Array.from({ length: 60 }, (_, i) => { const a = i / 59 * PI * 5, r = 1.32 - 1.05 * i / 59; return [r * cos(a - 1.2), r * sin(a - 1.2), 0.012 * i]; }); pipe(coil, 0.2, 'brass', shell); const back = tube(1.3, 1.3, 0.3, 'iron', 0, 0, -0.1, shell); back.rotation.x = PI / 2;
const works = train([[14, 205, 'gold'], [9, 100, 'steel'], [11, 0, 'copper']], 0.35, 0.3, 0.85, shell), speed = gauge(0.42, 1.0, -0.75, 0.75, shell, 'SPEED'), exhaust = tube(0.2, 0.13, 0.7, 'copper', -1.55, 0.9, 0, shell); exhaust.rotation.z = 0.7;
const eyes = [-1, 1].map((s) => { const q = group(0.08 + s * 0.17, 0.32, 0.12 + s * 0.1, face); q.rotation.z = -s * 0.22; const c = spring(0.09, 7, 0.022, 'steel', 0, 0, 0, q), b = bulb(0.24, 0, 1, 0, q); b.light(0.6); ball(0.08, 'iron', 0.08, 0, 0.2, b); return { c, b }; }), wheels = [-1.2, -0.3, 0.6].map((x) => gear(8, 'steel', x, 0.36, 0.5, snail)), cloud = steam(80);
const act = (t, studio) => { const go = ease(ramp(t, 1.2, 0.5)) * (1 - ease(ramp(t, 4.6, 0.4))), far = t < 1.2 ? 0 : (t - 1.2) * 5, x = -0.1 + 0.35 * sin(t * 2) * go; snail.position.set(x, 0.04 * abs(sin(t * 17)) * go, 0); snail.rotation.z = 0.05 * go + 0.03 * sin(t * 15) * go; works.turn(t * (0.6 + go * 3)); wheels.forEach((w) => { w.rotation.z = -far * go; }); speed.set(0.06 + 0.86 * go + 0.03 * sin(t * 40) * go); eyes.forEach((e, i) => { const l = 0.75 + 0.22 * sin(t * 6 + i * 2) * go; e.c.set(l); e.b.position.set(-0.25 * go, l + 0.2, 0); }); const jets = []; for (let k = 0; k < 16; k++) jets.push([1.2 + k * 0.22, 0.05, [x - 2.3, 3.0, 0], [-0.7, 1.3, 0], 1.5]); cloud.blow(t, jets); studio.shot = { at: [1.2 * sin(t * 0.5), 3.4, 20], to: [0, 2.3, 0], lens: 32, focus: [0, 1.6, 0.8], blur: 46 }; studio.shake = go * 0.4; };
run({ act, dur: 6, sounds: [...Array.from({ length: 16 }, (_, i) => [1.2 + i * 0.22, 'puff', 0.5]), ...Array.from({ length: 24 }, (_, i) => [i * 0.24, 'tick', 0.4])] });
```

Look at it: `python3 scripts/capture.py FOLDER sheet 0.6 2.6 4 6.9 12.5`. Render it: `python3 scripts/capture.py FOLDER video`.

**y goes up, x to the right and z comes to the camera.** The bench is at y = 0, and a puppet is about 4.5 units tall. Angles are in radians, as in three.js.

## 2. The tools

| Tool | What it does |
|---|---|
| `metal(name, rough)` | `'brass'` `'copper'` `'iron'` `'steel'` `'gold'` `'bronze'`, or a colour. In the other tools the name is enough |
| `enamel(color, rough)` `glow(color, k)` | painted parts, and light |
| `box` `tube` `ball` `ring` `lathe([[radius, height], …])` `pipe([[x, y, z], …], r)` | shapes, already in their place |
| `rivets(n, r, size, …)` `bolt(r, …)` | the small things that make it real |
| `gear(teeth, metal, x, y, z, parent, {spokes, thick, axle})` | a gear that looks to the camera |
| `train([[teeth, degrees, metal], …], x, y, z, parent)` | gears that touch. `.turn(a)` moves all of them |
| `gauge(r, x, y, z, parent, name)` `bulb(r, …)` | `.set(k)` moves the needle, `.light(k)` lights the wire |
| `spring(r, turns, wire, metal, …)` | `.set(length)` |
| `limb(a, b, {r, bend, m})` `claw(size, parent)` | an arm or a leg: `.reach(shoulder, hand)`. A hand: `.grip(k)` |
| `string(r, color)` | `.hang(from, to, slack)`: 0 is tight |
| `steam(n)` | `.blow(t, [[second, seconds, [x, y, z], [dx, dy, dz], size], …])` |
| `letters(text, h, metal, {deep, gap})` `plate(text, w, h)` | solid letters, and an engraved plate |
| `workshop({books, bulbs})` `clutter(n)` | the bench, the shelf, and loose pieces |

**Camera and light:** `studio.shot = { at, to, lens: 32, focus: [0, 3, 0], blur: 46 }` · `studio.light` from 0 to 1 · `studio.shake`

**Time:** `sway(t, seconds, late)` swings from -1 to 1 · `ramp(t, start, dur)` and `ease(x)` go from 0 to 1 · `pop(t, start, dur)` goes a little too far · `mix(a, b, k)` goes from one value to another

## 3. An arm that waves

```js
const arm = limb(0.8, 0.8, { bend: 1, m: ['brass', 'copper'] }), hand = claw(0.3, arm.end), line = string();
const act = (t) => {
  const at = [2 + 0.3 * Math.sin(t * 8), 4.5, 0.3];
  arm.reach([0.9, 3.3, 0], at);
  line.hang([2, 9, 0], [at[0], at[1] + 0.1, at[2]]);
};
```

## 4. A row of gears

`train([[22, 28, 'brass'], [11, -20, 'copper'], [27, 0, 'gold']], -1.3, 2.5, 0.9)`: a gear of 22 teeth, then one of 11 at 28 degrees from it, then one of 27 at -20 degrees. The sizes come from the teeth, so they always fit.

## Prompts to copy

**A coffee shop**
> Use the steampunk-puppetry skill. Vertical 10-second steampunk video: a small brass machine with arms makes one coffee, with too much steam and a proud face. The sign rises on gears. No prices.

**A watchmaker**
> Use the steampunk-puppetry skill. A clockwork bird has lost a spring. A hand of brass gives it back, and the bird sings the hour.

**A bicycle workshop**
> Use the steampunk-puppetry skill. An old iron bicycle wakes up at night, tightens its own chain and rides round the bench.

**An escape room**
> Use the steampunk-puppetry skill. Seven gears look for their place in a door. The last one is very small, and it is the one that opens it.

**A still**
> Use the steampunk-puppetry skill. One vertical steampunk picture: a brass whale that hangs from strings over a leather bench, with bulbs out of focus behind. No words.

To correct a result, name the piece and the change: "It looks like plastic":: Use `metal`, not `enamel`, and keep `workshop()` and its lamps. Try `metal('brass', 0.3)`.
"Too dirty":: A smaller `rough`, and `'gold'` in place of `'brass'`.
"Make it older":: More `'iron'` and `'bronze'`, `studio.light = 0.6` and more bolts.
"More steam":: More jets, or a bigger size. Not both at the same time.
"The puppet looks too big":: Bring the camera nearer and put `blur` at 60.
"The dance is stiff":: Move the trunk more, and let the head be a little late..

## If it does not look right

| You see | Do this |
|---|---|
| Black page| Open it from a server, not as a file. The capture script does this. |
| The metal is black| `surroundings` runs inside `run`. Do not remove it from `stage.js`. |
| An arm does not get to its place| It is too far. Make the pieces longer, or bring the hand nearer. |
| A knee bends to the wrong side| Change `bend` from 1 to -1. |
| The steam cuts itself| There are more puffs than sprites. Use `steam(200)`. |
| It is slow| The lens is the slow part. Use the small size while you work. |
