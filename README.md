# Steampunk Puppetry

**A steampunk puppet skill for AI agents.** Brass, copper and iron with their scratches, gears that really fit, a gauge, springs, warm bulbs, steam, and strings that hold everything up. A bench of leather, a shelf with books and a macro lens make it look small and real. All in code: no image generator and no footage.

<p align="center"><a href="https://skillshubmcp.com/en/skill/videos/"><img src="https://raw.githubusercontent.com/costacx/claymation/main/media/skillshub-videos-en.jpg" width="800" alt="SkillsHub MCP: Claude skills for making videos. Styles, skills and tools to create, animate and edit"></a></p>

<p align="center"><b>Looking for many more styles?</b> Visit <a href="https://skillshubmcp.com/en/skill/videos/">SkillsHub MCP</a>: visual styles, skills and tools to create, animate and edit videos with Claude, each one with its own page.</p>

<p align="center"><img src="media/demo.webp" width="300" alt="A lost gear rolls to an old brass robot, jumps into its chest and wakes it up. The robot dances, gets too hot, loses its head on a spring and starts a machine with the signature"></p>

<p align="center"><a href="media/demo.mp4">Watch the full video with sound</a></p>

<p align="center"><img src="media/storyboard.jpg" width="800" alt="Ten frames of the example video"></p>

The storyboard reads from left to right, top row first. A small gear rolls along the bench to a robot that sleeps, and jumps into the hole in its chest. The fire lights, the strings pull, and the robot dances with steam at each step. Then the needle goes to the red part, and its head flies up on a spring. In the second row it puts the head back and pulls a red lever. A machine comes out of the bench, with gears and letters of brass. The strings go away. It does not need them any more.

## Install

```bash
npx skills add costacx/steampunk-puppetry
```

Or copy `skills/steampunk-puppetry/` into your agent's skills folder. In the Claude app, zip that folder and upload it as a skill.

## Ask for it

> Use the steampunk-puppetry skill. Vertical 10-second steampunk video: a small brass machine with arms makes one coffee, with too much steam and a proud face. The sign rises on gears. No prices.

> Use the steampunk-puppetry skill. A clockwork bird has lost a spring. A hand of brass gives it back, and the bird sings the hour.

More prompts, and a step-by-step guide, in the [mini manual](skills/steampunk-puppetry/MANUAL.md).

## What it does

- **Old metal:** brass, copper, iron, steel, gold and bronze, with scratches, dirt and the reflections of a workshop.
- **Gears that fit.** Say how many teeth, and a train of gears turns as a real one.
- **Arms and legs with an elbow.** You say where the hand is, and the pieces follow.
- **Gauges, bulbs, springs, pipes, rivets** and hands with three hooks.
- **Strings** that are loose, tight, or go away.
- **Steam** in jets and clouds.
- **A bench, a shelf and a macro lens,** that melts what is far.
- **Solid letters and engraved plates.**
- **MP4 export** in any size, with a kettle, puffs, taps and a street organ.

## Frames

| | | |
|---|---|---|
| ![The gear is home, and the robot dances](media/frame-1.jpg) | ![Too much steam](media/frame-2.jpg) | ![The machine, the letters, and no strings](media/frame-3.jpg) |

## A second example

![Five frames of a brass snail with gears in its shell that runs with a cloud of steam](media/example-2.jpg)

A clockwork snail in a hurry: a pipe that goes round, three gears, a gauge that says SPEED and two bulbs on springs. The scene is in [`examples/snail.js`](skills/steampunk-puppetry/examples/snail.js), and the manual explains it.

## Try it without an agent

You need Python, Chrome and ffmpeg.

```bash
pip install -r skills/steampunk-puppetry/scripts/requirements.txt
python3 skills/steampunk-puppetry/scripts/capture.py skills/steampunk-puppetry/assets sheet   # contact sheet
python3 skills/steampunk-puppetry/scripts/capture.py skills/steampunk-puppetry/assets video   # 1080x1920 MP4
```

To play it live, without sound, run `python3 -m http.server -d skills/steampunk-puppetry/assets` and open `http://localhost:8000`.

## More animation skills

| Skill | Look |
|---|---|
| [claymation](https://github.com/costacx/claymation) | plasticine sculpted by hand, fingerprints included |
| [cubism](https://github.com/costacx/cubism) | front and profile at once, in bold colour planes |
| [linocut](https://github.com/costacx/linocut) | white cuts carved into black ink |
| [pixel-art](https://github.com/costacx/pixel-art) | a true 180x320 grid, dithering and sprites |
| [needle-felting](https://github.com/costacx/needle-felting) | soft wool, fuzzy edges and felt leaves |
| [cardboard](https://github.com/costacx/cardboard) | boxes, tape and corrugated edges in 3D |
| [wooden-puppets](https://github.com/costacx/wooden-puppets) | carved blocks, chipped paint and twisted cord |
| [embroidery](https://github.com/costacx/embroidery) | satin stitch, frayed patches and a needle that sews |
| [cutout](https://github.com/costacx/cutout) | magazine cuttings, halftone dots and ransom-note letters |
| [origami](https://github.com/costacx/origami) | sheets that really fold, cranes and pleated forests |
| [surrealism](https://github.com/costacx/surrealism) | melting shapes, impossible objects and old varnish |
| [post-impressionism](https://github.com/costacx/post-impressionism) | thick strokes that follow a current, painted live |
| [pop-art](https://github.com/costacx/pop-art) | thick ink, dot screens and a big "POW!" |
| [bauhaus](https://github.com/costacx/bauhaus) | circles, squares and triangles that build a poster |
| [ukiyo-e](https://github.com/costacx/ukiyo-e) | a Japanese print, made colour by colour, that comes alive |
| [rubber-hose](https://github.com/costacx/rubber-hose) | a 1930s cartoon, with its worn film and its own band |
| [watercolor](https://github.com/costacx/watercolor) | a storybook page that takes colour where drops fall |
| [charcoal](https://github.com/costacx/charcoal) | a raw drawing that remembers every former pose |
| [shadow-puppetry](https://github.com/costacx/shadow-puppetry) | leather lace, a trembling flame and soft shadows |
| [german-expressionism](https://github.com/costacx/german-expressionism) | crooked painted streets and a shadow with its own will |
| [sand-animation](https://github.com/costacx/sand-animation) | sand on a lit glass, drawn and swept by a hand |
| [miniature-diorama](https://github.com/costacx/miniature-diorama) | a tiny painted town on a table, under a macro lens |
| [stained-glass](https://github.com/costacx/stained-glass) | coloured glass, lead and a sun that rises behind |
| [mosaic](https://github.com/costacx/mosaic) | small stones that fly in and make a picture |
| [chalkboard](https://github.com/costacx/chalkboard) | chalk, dust and a duster that never cleans well |
| [flipbook](https://github.com/costacx/flipbook) | pencil drawings on paper that a thumb makes run |
| [low-poly](https://github.com/costacx/low-poly) | a faceted world of flat triangles and clean light |
| [kinetic-typography](https://github.com/costacx/kinetic-typography) | words that act what they say |
| [oil-painting](https://github.com/costacx/oil-painting) | thick paint, canvas and a visible brush |
| [ink-wash](https://github.com/costacx/ink-wash) | black ink that spreads on wet rice paper |
| [psychedelic](https://github.com/costacx/psychedelic) | melting posters, liquid letters and colours that vibrate |
| [blacklight](https://github.com/costacx/blacklight) | fluorescent paint that only glows in the dark |
| [pointillism](https://github.com/costacx/pointillism) | thousands of dots that mix in your eye |
| [art-nouveau](https://github.com/costacx/art-nouveau) | whiplash lines, flowers and golden halos |
| [paper-quilling](https://github.com/costacx/paper-quilling) | rolled strips of paper standing on their edge |
| [voxel-art](https://github.com/costacx/voxel-art) | a world of little cubes, built block by block |

They install the same way: `npx skills add costacx/<name>`.

## Credits

Made by Ricardo Xalma, [CostaCX](https://costacx.com).

MIT licensed. See [NOTICE](NOTICE.md) for three.js, the font and the CostaCX brand.

## ¿Hablas español?

<p align="center"><a href="https://skillshubmcp.com/skill/videos/"><img src="https://raw.githubusercontent.com/costacx/claymation/main/media/skillshub-videos-es.jpg" width="800" alt="SkillsHub MCP: skills de Claude para hacer vídeos. Estilos, skills y herramientas para crear, animar y editar"></a></p>

<p align="center"><b>¿Buscas muchos más estilos?</b> Entra en <a href="https://skillshubmcp.com/skill/videos/">SkillsHub MCP</a>: estilos visuales, skills y herramientas para crear, animar y editar vídeos con Claude, cada uno con su ficha.</p>
