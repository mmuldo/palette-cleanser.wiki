Palette Cleanser looks for your configuration in the following order of
directories:

* `$XDG_CONFIG_HOME/palette-cleanser/`
* `~/.config/palette-cleanser/`

For simplicity, the remainder of these docs will assume your Palette Cleanser configuration is
stored at `~/.config/palette-cleanser/`.

There are four components to the configuration: the `config.yml` file, `templates` directory, `palettes` directory, and `themes` directory.

# `config.yml`

This file contains settings for Palette Cleanser.

## Available Settings

### `managed_files`

List of filepaths that Palette Cleanser will manage (e.g. the templates that should be evaluated and copied to `$HOME` when running `pclean theme deploy THEME`).

Each filepath should be the relative path to the file under `$HOME` and can either be a
* string
* dictionary where the key is the filepath (only if the filepath is a directory)
    * The value of this dictionary is itself a dictionary. The following are available keys:
        * `ignored_files`: list of filepaths relative to the current directory that should not be managed
    * This is for cases where a whole directory of files should be managed, with a few special cases. If this is confusing, don't worry! You can just specify paths to files within the directory you would like to manage as their own string filepaths.

#### Example

``` yaml
managed_files:
    - .config/alacritty/alacritty.yml
    - .config/polybar:  # this is a directory
        ignored_files:
            - launch.sh
    - .config/rofi  # this is also a directory
    - .xmonad/xmonad.hs
    - .zshrc
```

# `templates`

Each template is stored at `~/.config/palette-cleanser/templates/{path to file relative to $HOME}.j2`. For example, if my XMonad configuration is located at `~/.xmonad/xmonad.hs` then the template for this file should reside at `~/.config/palette-cleanser/templates/.xmonad/xmonad.hs.j2`. For more details about how templates are managed by Palette Cleanser, see the [Templates](https://github.com/mmuldo/palette-cleanser/wiki/Templates) wiki page.

# `palettes`

Palettes are stored at `~/.config/palette-cleanser/palettes/{palette name}.yml`. The palettes are comprised of a list of rgb colors and some other settings. See the [Palettes](https://github.com/mmuldo/palette-cleanser/wiki/Palettes) wiki page for more details on palettes.


# `themes`

Themes are stored at `~/.config/palette-cleanser/palettes/{theme name}.yml`. The themes are comprised of a list of palettes and some other settings. See the [Themes](https://github.com/mmuldo/palette-cleanser/wiki/Themes) wiki page for more details on themes.