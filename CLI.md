Palette Cleanser's CLI falls under the `pclean` executable:
``` sh
$ pclean {subcommand} {subsubcommand} [{options}] [{arguments}] [etc...]
```

All subcommands have help menus accessible with the `--help` flag.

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
* [`create`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#create-1)
* [`edit`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#edit-1)
* [`remove`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#remove-1)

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

## `theme`

Manages themes

**Subcommands**
* [`create`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#create-2)
* [`deploy`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#deploy)
* [`edit`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#edit-2)
* [`generate`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#generate-1)
* [`ls`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#ls-1)
* [`remove`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#remove-2)
* [`show`](https://github.com/mmuldo/palette-cleanser/wiki/CLI#show-1)

### `create`

Creates theme from a list of palettes, name, image path, and additional settings and saves theme to Palette Cleanser configuration

**Arguments**
* space delimited list of names of existing palettes [required]

**Options**
* `--name {theme name}`: name of theme [required]
* `--image-path {path}`: path to image to associate with theme [required]
* `--setting {key}={value}`: additional variables to make available to templates
    * can be specified more than once

### `deploy`

Evaluates jinja2 in template(s) and saves the result to their corresponding files under `$HOME`

**Arguments**
* name of theme [required]

**Options**
* `--template {path relative to $HOME}`: deploys theme for a single template

### `edit`

Edit palette with `$EDITOR`

**Arguments**
* name of theme [required]

### `generate`

Generates a theme

**Options**
* `--from-image {path}`: generates palette from image at specified path
* `--name {theme name}`: name of theme [required]
* `--setting {key}={value}`: additional variables to make available to templates
    * can be specified more than once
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

Lists saved themes

### `remove`

Removes a saved theme from Palette Cleanser configuration

**Arguments**
* theme name [required]

### `show`

Prints theme with colored output

**Arguments**
* theme name [required]
