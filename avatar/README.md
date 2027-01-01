# The avatar

The avatar of the r-jupyter organisation: the eye of a peacock feather, with
three hexagonal moons on an orbit around it.

- **The peacock** is Hera's bird, and Juno's, Jupiter's wife. In the myth,
  Hera put the hundred eyes of Argus on its tail. [hera](https://github.com/r-jupyter/hera)
  is the package the rest of r-jupyter builds on.
- **The moons** are Jupiter's, which gave Jupyter its name. They are
  hexagons, as the stickers of R packages are. The eye's band, gold above and
  orange below, splits in two arcs, as orbits.

It is a drawing of its own, not Jupyter's logo, nor R's.

## Files

- `avatar.svg`: the source, a square of 512 units.
- `avatar-rounded.svg`: the same, clipped to a rounded square, with
  transparent corners.
- `avatar.png` and `avatar-rounded.png`: both at 1024 × 1024 pixels.
  The organisation's avatar is `avatar-rounded.png`.

To render the PNGs again from the SVGs, with [pixi](https://pixi.sh):

```bash
pixi exec -s cairosvg -s python -- python -c "
import cairosvg
for name in ['avatar', 'avatar-rounded']:
    cairosvg.svg2png(url=name + '.svg', write_to=name + '.png',
                     output_width=1024, output_height=1024)
"
```

GitHub has no API for an organisation's avatar: an owner uploads it in the
organisation's settings, under Profile.
