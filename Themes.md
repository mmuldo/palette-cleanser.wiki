A theme is a datastructure comprised of a 
* name 
* list of names of existing palettes (see [Palettes](https://github.com/mmuldo/palette-cleanser/wiki/Palettes) wiki page for more details)
* image path
    * this image typically serves as the background wallpaper for the desktop
* settings dictionary
    * additional settings available in template expressions (see [Templates](https://github.com/mmuldo/palette-cleanser/wiki/Templates) wiki page for more details)

They are stored at `$XDG_CONFIG_HOME/palette-cleanser/themes`, defaulting to `~/.config/palette-cleanser/themes`. Specifically, a theme with name "X" will be stored at `~/.config/palette-cleanser/themes/X.yml`.

# Formal Structural Definition

``` python
@dataclass
class Theme:
    name: str
    palettes: list[str]
    image_path: str
    settings: dict[str, any]
```

# Creating a Theme

## From a List of Palettes

To create a theme from a list of pre-existing palettes, use the `pclean theme create` command:
``` sh
$ pclean theme create {palette name 0} {palette name 1} [etc...] --name some-theme --image-path {path to image}
```
This will dump the theme to a YAML document and save it to `~/.config/palette-cleanser/themes/some-theme.yml`.

You can optionally specify settings for the theme with
``` sh
$ pclean theme create {palette name 0} {palette name 1} [etc...] --name some-theme --image-path {path to image} --setting {key0}={value0} --setting {key1}={value1}
```
but note that these can be specified later by manually editing your theme (see the [Editing a Theme](https://github.com/mmuldo/palette-cleanser/wiki/Themes#editing-a-theme) section).

## From an Image

To create a theme with a normal, dark, and light palette (each with 8 colors) from an image, use the `pclean theme generate --from-image` command:
``` sh
$ pclean theme generate --from-image {path to image} --name theme-from-image [--setting {key0}={value0} --setting {key1}={value1}]
```
This will dump the theme to a YAML document and save it to `~/.config/palette-cleanser/themes/theme-from-image.yml`.

### Other Options

#### `--backend {pywal backend}`

**Default:** wal

Palette Cleanser uses [pywal](https://github.com/dylanaraps/pywal) to generate palettes from images. Run
``` sh
$ wal --backend
```
to list available backends.
> NOTE: Besides "wal," you will need to install a backend before you can use it.

#### `--light`

Generate a light color palette.

#### `--saturate-percent`

**Default:** None

Percentage saturation to apply to the colors (e.g. `5` means 5%).

# Editing a Theme

As stated above, themes can be found at `~/.config/palette-cleanser/themes/{name}.yml` and edited in your favorite text editor. Running
``` sh
$ pclean theme edit my-clean-theme
```
will open `~/.config/palette-cleanser/themes/my-clean-theme.yml` in whatever program that your `$EDITOR` environment variable is set to.

## Example: [Dracula](https://draculatheme.com/)

``` yaml
!!python/object:palettecleanser.theme.Theme
image_path: /home/user/carti-wlr.jpg
name: dracula
palettes:
- dracula
- dracula-dark
- dracula-light
settings:
  font: Iosevka Nerd Font
```

Any of these property values can be edited. Moreover, settings can be added/removed from the `settings` dictionary.

# Variables Available to Templates

Themes expose the following variables, which are available to use in template expressions (see [Templates](https://github.com/mmuldo/palette-cleanser/wiki/Templates) wiki page for more details on template expressions):

## `name`

**Type:** string

The name of the theme.

### Examples

```
This uses the {{ name }} theme
```

## `palettes`

**Type:** list of palettes

List of actual palette objects (see [Palettes](https://github.com/mmuldo/palette-cleanser/wiki/Palettes) wiki page for more details).

### Examples

```
bright red: {{ palettes[2].colors[1] }}
```

```
Here is a list of the colors in this theme:
{% for palette in palettes %}
* {{ palette.name }}
{%     for color in palette.colors %}
  - {{ color }}
{%     endfor %}
{% endfor %}
```

> NOTE: in the above examples, the template expressions with an RGB color variable will automatically evaluate to the hexcode equivalent

## `image_path`

**Type:** string

The full path to the image associated with the theme (typically the background image you want to use as your desktop wallpaper).

### Examples

```
exec_always --no-startup-id "feh --no-fehbg --bg-fill {{ image_path }}"
```

## `settings`

**Type:** dictionary

Additional variables accessible to templates.

### Examples

```
colors:
    background: {{ settings.background }}
```

```
font: {{ settings.font }}
```

# Deploying a Theme

When you have your template(s) in order and a theme created, you are ready to deploy one of your themes to your desktop configuration. Deploying a theme will evaluate the expressions in the specified template(s) and save the result to the corresponding filepaths under `$HOME`. Palette Cleanser tags these evaluated templates with the `@palette-cleanser` signature in a comment at the top of the file so that it can identify which of your files under `$HOME` "belong" to Palette Cleanser. When deploying a theme, Palette Cleanser will only overwrite a file under `$HOME` if it contains this signature. If a file does not contain this signature, it will be backed up to `~/{path to file}.backup` before the deployment proceeds. This provides a safe way to deploy themes without having to worry about Palette Cleanser cluttering your configuration with evaluated templates.

To deploy a theme to all of your `managed_files` (see [Configuration](https://github.com/mmuldo/palette-cleanser/wiki/Configuration) wiki page for more details), run the `pclean theme deploy` command:
``` sh
$ pclean theme deploy {theme name}
```
To deploy a theme to a single file, pass the `--template` option:
``` sh
$ pclean theme deploy {theme name} --template {path to file under $HOME}
```

## Examples

``` sh
$ ls ~/X/Y
Z
$ cat ~/X/Y/Z
some file
$ ls ~/.config/palette-cleanser/templates/X/Y
Z.j2
$ cat ~/.config/palette-cleanser/templates/X/Y/Z.j2
some template that used {{ name }}
$ pclean theme deploy my-fresh-theme --template X/Y/Z
$ ls ~/X/Y
Z  Z.backup
$ cat ~/X/Y/Z
# @palette-cleanser
some template that used my-fresh-theme
$ cat ~/X/Y/Z.backup
some file
$ pclean theme deploy my-other-fresh-theme --template X/Y/Z
$ ls ~/X/Y
Z  Z.backup
$ cat ~/X/Y/Z
# @palette-cleanser
some template that used my-other-fresh-theme
$ cat ~/X/Y/Z.backup
some file
```

# CLI

See [CLI](https://github.com/mmuldo/palette-cleanser/wiki/CLI) wiki page for more details.

## Create a theme from a list of palette names
``` sh
$ pclean theme create "{palette name 0}" "{palette name 1}" [etc...] --name {name of theme} --image-path {fullpath to image} [--setting {key0}={value0} [etc...]]
```

## Generate a theme from an image
``` sh
$ pclean theme generate --from-image {path to image} --name {theme name}
```

## Deploy a theme to all of your `managed_files`
``` sh
$ pclean theme deploy {theme name}
```

## Deploy a theme to a single template
``` sh
$ pclean theme deploy {theme name} --template {path to file under $HOME}
```

## Edit a theme
``` sh
$ pclean theme edit {theme name}
```

## Remove a theme from Palette Cleanser configuration
``` sh
$ pclean theme remove {theme name}
```

## List existing themes
``` sh
$ pclean themes ls
```

## Print a theme (with colored output)
``` sh
$ pclean theme show {theme name}
```