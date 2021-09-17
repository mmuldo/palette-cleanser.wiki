Palette Cleanser's CLI falls under the `pclean` executable. All subcommands have help menus accessible with the `--help` flag.

# `pclean`

Base command for Palette Cleanser CLI.

**Subcommands**
* `palette`
* `template`
* `theme`

## `palette`

Manages palettes

**Subcommands**
* `create`
* `edit`
* `generate`
* `ls`
* `remove`
* `show`

### `create`
fioj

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
