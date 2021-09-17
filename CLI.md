Palette Cleanser's CLI falls under the `pclean` executable. All subcommands have help menus accessible with the `--help` flag.

# `pclean`

Base command for Palette Cleanser CLI.

**Subcommands**
* [`palette`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#palette)
* [`template`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#template)
* [`theme`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#theme)

## `palette`

Manages palettes

**Subcommands**
* [`create`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#create)
* [`edit`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#edit)
* [`generate`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#generate)
* [`ls`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#ls)
* [`remove`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#remove)
* [`show`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#show)

### `create`

Creates palette from a list of hexcodes

**Arguments**
* space delimited list of "#rrggbb" colors [required]

**Options**
* `--name {palette name}`: saves palette to configuration with name `{palette name}`

### `edit`

Edit palette with `$EDITOR`

**Arguments**
* name of palette [required]

### `generate`

Generates a palette

**Options**
* `--from-image {path}`: generates palette from image at specified path
* `--name {palette name}`: saves palette to configuration with name `{palette name}`
* `--quantize-number {integer}`: number of colors in image to select from
    * see more details at [Palettes](https://github.com/mmuldo/palette-cleanser/wiki/Palettes#--quantize-number-integer) wiki page
    * `--from-image` must be passed
    * default is 64
* `--algorithm {algorithm name}`: image-to-palette algorithm to use
    * see more details at [Palettes](https://github.com/mmuldo/palette-cleanser/wiki/Palettes#--algorithm-algorithm-name) wiki page
    * `--from-image` must be passed
    * default is `from_ordered_colors_match`
* `--algorithm-parameter {key}={value}`: kwargs for image-to-palette algorithm
    * see more details at [Palettes](https://github.com/mmuldo/palette-cleanser/wiki/Palettes#--algorithm-parameter-keyvalue) wiki page
    * `--algorithm` must be passed
    * can be specified multiple times

### `ls`

Lists saved palettes

### `remove`

Removes a saved palette from Palette Cleanser configuration

**Arguments**
* palette name [required]

### `show`

Prints palette with colored output

**Arguments**
* palette name [required]

## `templates`

Manages templates

**Subcommands**
* `create`
* `edit`
* `remove`

### `create`

Creates template based on current configuration

**Arguments**
* path to configuration relative to `$HOME` [required]

### `edit`

Edit template with `$EDITOR`

**Arguments**
* path to configuration relative to `$HOME` [required]

### `remove`

Remove template from Palette Cleanser configuration

**Arguments**
* path to configuration relative to `$HOME` [required]
