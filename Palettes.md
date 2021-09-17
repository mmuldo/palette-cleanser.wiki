A palette is a data structure comprised of a name and a list of RGB colors. An RGB color is a data structure comprised of a red, green, and blue component. Note that the `__str__` function (toString method) for an RGB color returns its hexcode equivalent ("#RRGGBB"). Thus, when an RGB color variable is included in a template, it will evaluate to its hexcode automatically (see [Templates](https://github.com/mmuldo/palette-cleanser/wiki/Templates) wiki page for more details).

Saved palettes are stored at `$XDG_CONFIG_HOME/palette-cleanser/palettes`, defaulting to `~/.config/palette-cleanser/palettes`. Specifically, a palette with name "X" will be stored at `~/.config/palette-cleanser/palettes/X.yml`.

# Formal Definition of Structure
``` python
@dataclass
class Color:
    red: int
    green: int
    blue: int

@dataclass
class Palette:
    colors: list[Color]
    name: str
```

# Creating a Palette

## From a List of Hexcodes

To create a palette from a list of hexcodes, use the `pclean palette create` command:

``` sh
$ pclean palette create "#000000" "#ffffff" "#cdf23a"
```

To save the palette, pass the `--name` option:

``` sh
$ pclean palette create "#000000" "#ffffff" "#cdf23a" --name "white-black-random"
```

This will dump the palette to a YAML document and save it to `~/.config/palette-cleanser/palettes/white-black-random.yml`. Don't worry if you mess up one of the hexcodes, because you can manually edit the palette later (see the [Editing a Palette](https://github.com/mmuldo/palette-cleanser/wiki/Palettes#editing-a-template) section).

## From an Image

To create a palette from an image, use the `pclean palette generate --from-image` command:

``` sh
$ pclean palette generate --from-image {path to image}
```

To save the palette, pass the `--name` option:

``` sh
$ pclean palette generate --from-image {path to image} --name "palette-from-image"
```

This will dump the palette to a YAML document and save it to `~/.config/palette-cleanser/palettes/palette-from-image.yml`.

### Other Options

#### `--quantize-number {integer}`

**Default:** 64

Each algorithm used by Palette Cleanser to generate a palette from an image works by first quantizing the image and then selecting colors from the result. [Image quantization](https://en.wikipedia.org/wiki/Quantization_(image_processing)) limits the number of colors used to display an image to a discrete value. Thus, this option specifies the number of colors from the image that will be selected from when generating the palette. The higher the quantize number, the more colors to choose from, but also the higher likelihood of selecting a color that is not very representative of the image; the lower the quantize number, the less colors to choose from, and thus the lower the vibrancy of the colors.

#### `--algorithm {algorithm name}`

**Default:** `from_ordered_colors_match`

Specifies to the image-to-palette algorithm that Palette Cleanser will use. These are quite convoluted to explain, so for more details see the `generate_algorithms` dictionary in https://github.com/mmuldo/palette-cleanser/blob/main/palettecleanser/palette.py.

> DISCLAIMER: The main reason I wrote my own algorithms for this task was to challenge myself. If it's too confusing, don't worry about using this option—the defaults should be find. In the future, I'll probably switch to using [pywal](https://github.com/dylanaraps/pywal) as the image-to-palette generation backend

#### `--algorithm-parameter {key}={value}`

Specifies the kwargs to pass to the image-to-palette algorithm, if they are necessary. See https://github.com/mmuldo/palette-cleanser/blob/main/palettecleanser/palette.py for more details. Also see the above disclaimer.

# Editing a Palette

As stated above, saved palettes can be found at `~/.config/palette-cleanser/palettes/{name}.yml` and edited in your favorite text editor. Running
``` sh
$ pclean palette edit my-clean-palette
```
will open `~/.config/palette-cleanser/palettes/my-clean-palette.yml` in whatever program that your `$EDITOR` environment variable is set to.

## Example: [Dracula](https://draculatheme.com/)

``` yaml
!!python/object:palettecleanser.palette.Palette
colors:
- !!python/object:palettecleanser.palette.Color
  blue: 0
  green: 0
  red: 0
- !!python/object:palettecleanser.palette.Color
  blue: 85
  green: 85
  red: 255
- !!python/object:palettecleanser.palette.Color
  blue: 123
  green: 250
  red: 80
- !!python/object:palettecleanser.palette.Color
  blue: 140
  green: 250
  red: 241
- !!python/object:palettecleanser.palette.Color
  blue: 249
  green: 147
  red: 189
- !!python/object:palettecleanser.palette.Color
  blue: 198
  green: 121
  red: 255
- !!python/object:palettecleanser.palette.Color
  blue: 253
  green: 233
  red: 139
- !!python/object:palettecleanser.palette.Color
  blue: 191
  green: 191
  red: 191
name: dracula
```
To edit the colors of this palette, simply change the `red`, `green`, or `blue` properties to a different integer between 0 and 255. Moreover colors can be added/removed to the list. Just be sure to stick to the `!!python/object:palettecleanser.palette.Color` yaml tag, otherwise Palette Cleanser won't know how to load the palette.

# CLI

See [CLI](https://github.com/mmuldo/palette-cleanser/wiki/CLI) wiki page for more details.

## Create a palette from a list of hexcodes and save it
``` sh
$ pclean palette create "{hexcode0}" "{hexcode1}" [etc...] [--name {name of palette}]
```

## Generate a palette from an image and save it
``` sh
$ pclean palette generate --from-image {path to image} [--name {name of palette}]
```

## Edit a saved palette

``` sh
$ pclean palette edit {palette name}
```

## Remove a saved palette from Palette Cleanser configuration

``` sh
$ pclean palette remove {palette name}
```

## List saved palettes

``` sh
$ pclean palette ls
```

## Print a palette (with colored output)

``` sh
$ pclean palette show {palette name}
```