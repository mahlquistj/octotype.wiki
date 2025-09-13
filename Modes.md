# 🎭 Modes

<!--toc:start-->

- [🎭 Modes](#🎭-modes)
  - [Creating a mode](#creating-a-mode)
  - [Options](#options)
    - [`meta`](#meta)
    - [`parameters`](#parameters)
    - [`conditions`](#conditions)
    - [`overrides`](#overrides)

<!--toc:end-->

A "Mode" in Octotype is what describes certain conditions to be met before a
session can end, and also some rules about what are allowed during a session.

Currently, this includes how many words have been typed, and how much time has
elapsed.

Modes are loaded from `<OCTOTYPE_CONFIG_DIR>/modes/<mode>.toml`.

## Creating a mode

The general structure of a mode looks like so:

```toml
[meta]
name = "My Mode"
description = "My custom mode!"

[parameters]
# .. Here we describe what parameters the user can customize for this mode

[conditions]
# .. Here we describe the conditons/rules of the session
```

## Options

### `meta`

| option          | type       | description                                        |
| --------------- | ---------- | -------------------------------------------------- |
| name            | `String`   | The name of the mode example                       |
| description     | `String`   | A description of the mode                          |
| allowed_sources | `[String]` | Names of allowed sources to be used with this mode |

### `parameters`

Any key is accepted here - See the [Parameters]() section for more info.

Keys defined here, can be used as [Replacements]() for values within
[`conditions`](#conditions) and [`overrides`](#overrides)

### `conditions`

| option      | type                   | description                          |
| ----------- | ---------------------- | ------------------------------------ |
| time        | `int` or `Replacement` | The max time allowed (in seconds)    |
| words_typed | `int` or `Replacement` | The amount of completed words needed |

### `overrides`

Overrides take any key of a `String` (Must be a valid source name) and a value
of `String` or `Replacement` that is used to override any parameters of the
specified source.
