# SAMURAI IN ASCII

*An ASCII animation by [@dwcminh.ascii](https://instagram.com/dwcminh.ascii) (2026)*

![SAMURAI IN ASCII](preview.gif)

## The idea

A ronin in a straw hat stands under a maple in the dark, all in silver but for his crimson cloak,
the crimson leaves and the crimson grass. The wind comes from the right: his cloak streams and
ripples, the tassels at his belt swing, the maple stirs as each gust goes through it, and loose
leaves fall and tumble away to the left. Gusts run through the grass and the blades sway in front
of his feet. Twice in each loop a squall sweeps the field and turns the grass from red to green and
back. Now and then a star falls behind him, and light runs down his sword. The end is the
beginning, so it loops for ever.

## How it's made

- **Read from a picture:** him and the maple come from a picture kept at the end of `samurai.py`: how bright each part is, where the outlines run, what is crimson and what is silver.
- **Letters that follow the shapes:** along an edge each cell takes a stroke that runs the way the edge does (`/ | \ - _`), inside a letter as dense as the light there, and each letter is shaded inside to follow the folds of his coat and the bark of the trunk.
- **One wind:** the cloak, the tassels, the crown of the maple, the falling leaves and the grass all move with the same gusts, which come round in step with the loop.
- **The grass:** every blade is a short curve from its root to its tip, leaning over more at the tip as the wind passes.
- **Rendering:** a fine character grid, one letter per cell, with a soft glow and short trails behind the falling leaves.

Built with Python, NumPy and pygame-ce.

## Run it

```
pip install -r requirements.txt
python samurai.py
```

Keys: `Space` pause · `R` restart · `S` save a screenshot · `Esc` exit

## Using this code

The source is free for personal use. If you post something you made with it, a mention of
@dwcminh.ascii would be appreciated. The full terms are in LICENSE.txt.

---

Made by [@dwcminh.ascii](https://instagram.com/dwcminh.ascii) on Instagram.
The images and video in this folder belong to @dwcminh.ascii. Please ask before reusing them.
