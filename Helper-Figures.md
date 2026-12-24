# Make Your Own Helper: Sprites and Animation

Audra's helper walks about the window, hops between headings, naps, points at tips and talks. It's a cat unless you pick another figure, and **you can draw your own**: a robot, a pet, a ghost, a frog in headphones. Audra moves it about exactly as it moves the cat. No programming, and no Babyface needed: the simulated unit works too.

*Figures arrive in Audra 0.1.6.*

![Bolt, the example figure, in each pose: sitting, walking right and left, petted, pointing, talking and dozing](images/figure-poses.png)

## Try one first (a minute)

1. Open **Audra settings** (F2) → **App** → **Learning as you go**.
2. Press **Try Bolt the robot** or **Try Biscuit the puppy**. Your pick walks out in place of the cat.
3. **Which helper** switches between the cat and your figures at any time.

![Audra settings, App page: Which helper, the cat or Bolt, with Add a figure, Open folder and How to make one](images/figure-settings.png)

## What you'll make

A figure is a **folder** with:
- a few **PNG pictures**, one per frame of animation (the sprites), and
- a small text file, **figure.json**, that says which picture is which.

Press **Open folder** to see Bolt's folder and copy it as your starting point. The full reference for figure.json is in the repository: [docs/figures/README.md](https://github.com/Vyeche/Audra/blob/main/docs/figures/README.md).

## Sprites and frames, in plain words

A **sprite** is a small picture of a character on a see-through background. An **animation** is a few sprites shown one after another, each one a **frame**. Audra plays the frames for you; you only draw them.

You don't need many. Bolt has 12 pictures in all:

| Pose | When it shows | Frames to draw | Tip |
|---|---|---|---|
| `sit` | most of the time | 1 or 2 | a second frame with eyes shut makes a blink every few seconds |
| `walk` | walking along a floor | 2 to 4 | 4 is smooth: foot forward, feet together, other foot forward, together |
| `jump` | in the air | 1 | arms up, legs tucked |
| `pet` | just clicked | 1 | a big happy face |
| `point` | showing you a tip | 1 | point the way it faces |
| `talk` | saying something | 2 | mouth open, mouth shut |
| `sleep` | napping | 1 | eyes shut, maybe a "z" |

Only `sit` is required. Start with one sitting picture, see it in Audra, then add poses one at a time.

## Drawing them

**Any program that saves PNG with transparency works.** Some free ones:
- **Krita**: painting and frame-by-frame animation (its Animation workspace and timeline, then *File → Render Animation* as an image sequence).
- **LibreSprite**, **Pixelorama** or **Piskel** (in the browser): made for pixel-art sprites, with onion skin and PNG export of each frame.
- **Inkscape**: clean vector shapes, export each frame as PNG.
- **GIMP**: one layer per frame, then export each layer.

**Five habits that make a figure look right:**
1. **One canvas size for every frame** (Bolt's are 160 × 200 pixels). Then nothing jumps between poses.
2. **Feet in the same spot in every frame.** That spot goes in figure.json as `feet`, so Audra stands the figure on the floor.
3. **A see-through background.** Anything not transparent shows as a box.
4. **A dark outline.** It keeps the figure clear on Audra's dark and light themes.
5. **Simple shapes, drawn a bit big.** On screen the figure is about 72 pixels tall at 100% zoom; details smaller than a few pixels disappear. Drawing 2 to 3 times that size is plenty.

**Onion skin** (showing the previous frame faintly under the one you're drawing) is the animator's best friend for walk cycles. Krita, LibreSprite, Pixelorama and Piskel all have it.

## figure.json

Next to your pictures, figure.json names them. Copy Bolt's and change it:

```json
{
  "name": "Robo",
  "author": "your name",
  "license": "CC-BY-4.0",
  "height": 120,
  "feet": [80, 194],
  "faces": "right",
  "poses": {
    "sit":  ["sit-1.png", "sit-2.png"],
    "walk": ["walk-1.png", "walk-2.png", "walk-3.png", "walk-4.png"],
    "talk": ["talk-1.png", "talk-2.png"]
  }
}
```

- **name:** shown in the picker and the helper's menu ("Hide Robo"), up to 24 letters.
- **height:** 120 is the cat's size (80 to 160).
- **feet:** where its feet touch the floor, in pixels from the top left of your pictures.
- **faces:** which way your pictures look. Audra mirrors them to walk the other way, so draw one direction only.

## See it in Audra

- Working on Bolt's folder (or your own in the same place): close Audra settings and open the **App** page again. Audra looks in the folder every time.
- Drew it somewhere else: **Add a figure…** and pick its folder. Audra checks it and copies in just figure.json and the pictures it names.
- Something wrong? The figure isn't offered, and the App page says what to fix under the picker (a missing file, feet outside the picture, a picture too big). The cat stays until it's fixed.

Limits, so Audra stays quick: PNG only, each picture at most 512 × 512, at most 64 pictures.

## Share it, or suggest an improvement

- **Show it off:** post a screenshot in [Discussions → Show and tell](https://github.com/Vyeche/Audra/discussions/categories/show-and-tell).
- **Add it to Audra's collection:** open a pull request adding your figure's folder to `docs/figures/<its-name>/`, with a licence such as CC-BY-4.0 or CC0-1.0. New to pull requests? Open an issue with the **A helper figure** form and attach a zip; we'll add it and credit you.
- **Ideas for figures** (a new pose, sounds, a figure that reacts to the music): the **A helper figure** issue form, or [Discussions → Ideas](https://github.com/Vyeche/Audra/discussions/categories/ideas).
