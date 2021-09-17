Templates are the meat and potatoes of Palette Cleanser. They are stored at `$XDG_CONFIG_HOME/palette-cleanser/templates`, defaulting to `~/.config/palette-cleanser/templates`. Think of this directory as a mirror of your `$HOME` directory. In other words, template `~/.config/palette-cleanser/templates/X/Y/Z.j2` corresponds to the file `~/X/Y/Z`.

As a result of this relationship between templates and their corresponding home files, templates are referred to by their path relative to `$HOME`. For example, the "name" of a template at `~/.config/palette-cleanser/templates/A/B/C.j2` is `A/B/C`. Thus, when placing a template in your `managed_files` (see [Configuration](https://github.com/mmuldo/palette-cleanser/wiki/Configuration)) or calling a `pclean` command on a template, refer to the template by this relative path, not by its fill path with the `.j2` extension.

# Creating a Template

## Generate from Current Configuration

To automatically create a template based on one of your current configuration files, use the `pclean template create` command:
``` sh
$ pclean template create {path relative to $HOME}
```
This will copy Palette Cleanser's default settings for the file (if they exist), then your current configuration file (if it exists), and finally Palette Cleanser's overwrite settings for the file (if they exist) to `~/.config/palette-cleanser/templates/{path relative to $HOME}.j2`. The purpose of the default settings is to ensure the configuration is valid (mostly for cases where you don't already have a current configuration file for the template you are trying to generate). If you do have a current configuration file, the settings in that file will overwrite the default settings. The overwrite settings, as their name suggests, will overwrite your current configuration settings, since their primary purpose is to provide the template functionality Palette Cleanser can use to set the color scheme of the application that the configuration is for.

### Supported Files
* `.config/alacritty/alacritty.j2`
* more coming soon!

## Manual Creation

While the above method of creation is good for quickly getting started with Palette Cleanser, you'll inevitably want to create and edit templates with your own hands. Palette Cleanser uses [Jinja2](https://jinja2docs.readthedocs.io/en/stable/) as its template framework, so it's best to familiarize yourself with Jinja2 syntax before proceeding.

Start by copying your current configuration to the `templates` directory:
``` sh
$ mkdir -p ~/.config/palette-cleanser/templates/X/Y/
$ cp ~/X/Y/Z ~/.config/palette-cleanser/templates/X/Y/Z.j2
```
Continue below for details on editing templates.

# Editing a Template

As stated above, templates can be found at `~/.config/palette-cleanser/templates/` with a `.j2` extension appended and edited in your favorite text editor. Running
``` sh
$ pclean template edit X/Y/Z
```
will open `~/.config/palette-cleanser/templates/X/Y/Z.j2` in whatever program that your `$EDITOR` environment variable is set to.

## Available Variables

The most common Jinja2 template expression is the template variable:
```
some_config: value1
{{ x }}
some_other_config: value2
```
In the above example, when the template is evaluated, `{{ x }}` will be replaced by whatever value the `x` variable is set to.

The variables you have available in Palette Cleanser templates depend on the theme you are deploying with. You can find more details at the [Themes](https://github.com/mmuldo/palette-cleanser/wiki/Themes) wiki page, but you'll always be able to use the following variables:

### `name`

**Type:** string

The name of the theme.

### `palettes`

**Type:** list of palettes

You can find more details at the [Palettes](https://github.com/mmuldo/palette-cleanser/wiki/Palettes) wiki page, but a palette is basically a list of RGB colors, where an RGB color has a red, green, and blue property. For example, if the palette at index 0 has a color at index 4 with RGB (204, 214, 216), then
```
{{ palettes[0].colors[4] }}
```
will evaluate to
```
#ccd6d8
```

### `image_path`

**Type:** string

The full path to the image associated with the theme (typically the background image you want to use as your desktop wallpaper).

### `settings`

**Type:** dictionary

Additional variables accessible to the template. For example, if you want something like
```
{{ settings.foreground }}
```
you can set the `foreground` key in the `settings` dictionary of the theme you are using.

## Jinja2 Magic

On the first pass of making your `.config/alacritty/alacritty.yml` template, you might write configuration that contains something like this:
``` yaml
colors:
  normal:
    black:   "{{ palettes[0].colors[0] }}"
    red:     "{{ palettes[0].colors[1] }}"
    green:   "{{ palettes[0].colors[2] }}"
    yellow:  "{{ palettes[0].colors[3] }}"
    blue:    "{{ palettes[0].colors[4] }}"
    magenta: "{{ palettes[0].colors[5] }}"
    cyan:    "{{ palettes[0].colors[6] }}"
    white:   "{{ palettes[0].colors[7] }}"
  bright:
    black:   "{{ palettes[2].colors[0] }}"
    red:     "{{ palettes[2].colors[1] }}"
    green:   "{{ palettes[2].colors[2] }}"
    yellow:  "{{ palettes[2].colors[3] }}"
    blue:    "{{ palettes[2].colors[4] }}"
    magenta: "{{ palettes[2].colors[5] }}"
    cyan:    "{{ palettes[2].colors[6] }}"
    white:   "{{ palettes[2].colors[7] }}"
  dim:
    black:   "{{ palettes[1].colors[0] }}"
    red:     "{{ palettes[1].colors[1] }}"
    green:   "{{ palettes[1].colors[2] }}"
    yellow:  "{{ palettes[1].colors[3] }}"
    blue:    "{{ palettes[1].colors[4] }}"
    magenta: "{{ palettes[1].colors[5] }}"
    cyan:    "{{ palettes[1].colors[6] }}"
    white:   "{{ palettes[1].colors[7] }}"
```
However, with some crazy Jinja2 sorcery, you can consolidate the configuration to this:
``` yaml
colors:
{% for brightness, palette_index in {'normal': 0, 'bright': 2, 'dim': 1}.items() %}
  {{ brightness}}:
{%     for color in ['black', 'red', 'green', 'yellow', 'blue', 'magenta', 'cyan', 'white'] %}
    {{ color }}: "{{ palettes[palette_index].colors[loop.index0] }}"
{%     endfor %}
{% endfor %}
```
And that's only scratching the surface of what Jinja2 can provide you! Palette Cleanser is not only meant to ease the process of switching between color schemes in your dotfiles—it's meant to ease your dotfile writing and management in general.

# CLI

See [Templates](https://github.com/mmuldo/palette-cleanser/wiki/Templates) wiki page for more details.

## Create a Template Based on Current Configuration

``` sh
$ pclean template create {path to file relative to $HOME}
```

## Edit a Template or Create a Template from Scratch

``` sh
$ pclean template edit {path to file relative to $HOME}
```

## Remove a Template from your Palette Cleanser Configuration

``` sh
$ pclean template remove {path to file relative to $HOME}
```
> NOTE: This will only delete the template at `~/.config/palette-cleanser/templates/{path to file relative to $HOME}.j2` and will NOT touch the file at `~/{path to file relative to $HOME}`