# Configuration

<!--toc:start-->

- [Configuration](#configuration)
  - [📘 Default settings](#📘-default-settings)
  - [✅ Options and Types](#options-and-types)
    - [🎨 Colors](#🎨-colors)
    - [📈 PlotSymbol](#📈-plotsymbol)
    - [🎡 SpinnerSymbol](#🎡-spinnersymbol)

<!--toc:end-->

OctoType accepts a configuration file in the TOML format, located in the default
configuration folder for your system:

| System  | Location                                                                        |
| ------- | ------------------------------------------------------------------------------- |
| Linux   | `$XDG_CONFIG_HOME/octotype/config.toml` or `$HOME/.config/octotype/config.toml` |
| MacOS   | `$HOME/Library/Application Support/com.Mahlquist.OctoType/config.toml`          |
| Windows | `%AppData%\OctoType\config\config.toml`                                         |

The configuration location can also be specified with the `-c <path>` flag

## 📘 Default settings

The default settings looks like so:

```toml
[theme]
spinner_color = "Yellow"
spinner_symbol = "BrailleSix"

[theme.text]
success = "Green"
warning = "Yellow"
error = "Red"
highlight = "Blue"

[theme.plot]
raw_wpm = "Gray"
actual_wpm = "Yellow"
accurracy = "Gray"
errors = "Red"
scatter_symbol = "Dot"
line_symbol = "HalfBlock"
```

## ✅ Options and Types

| Key                         | Type            | Description                                          |
| --------------------------- | --------------- | ---------------------------------------------------- |
| `theme.spinner_color`       | `Color`         | Sets the color of the loading-screen spinner         |
| `theme.spinner_symbol`      | `SpinnerSymbol` | Sets the symbol of the loading-screen spinner        |
| `theme.text.success`        | `Color`         | Sets the color of `success`-type text                |
| `theme.text.warning`        | `Color`         | Sets the color of `warning`-type text                |
| `theme.text.error`          | `Color`         | Sets the color of `error`-type text                  |
| `theme.text.highlight`      | `Color`         | Sets the color of highlighted text                   |
| `theme.plot.raw_wpm`        | `Color`         | Sets the color of the raw_wpm datapoints             |
| `theme.plot.actual_wpm`     | `Color`         | Sets the color of the actual_wpm datapoints          |
| `theme.plot.accurracy`      | `Color`         | Sets the color of the accurracy datapoints           |
| `theme.plot.errors`         | `Color`         | Sets the color of the error datapoints               |
| `theme.plot.scatter_symbol` | `PlotSymbol`    | Sets the symbols of scatter-type plots (errors)      |
| `theme.plot.line_symbol`    | `PlotSymbol`    | Sets the symbols of line-type plots (wpm, accurracy) |

### 🎨 Colors

Two different types of colors can be supplied: ANSI or Custom which sets a
specific color.

| Color          | Type   | Description |
| -------------- | ------ | ----------- |
| `#RRGGBB`      | Custom | Hex color   |
| `<integer>`    | ANSI   | ANSI index  |
| `Black`        | ANSI   |             |
| `Red`          | ANSI   |             |
| `Green`        | ANSI   |             |
| `Yellow`       | ANSI   |             |
| `Blue`         | ANSI   |             |
| `Magenta`      | ANSI   |             |
| `Cyan`         | ANSI   |             |
| `Gray`         | ANSI   |             |
| `DarkGray`     | ANSI   |             |
| `LightRed`     | ANSI   |             |
| `LightGreen`   | ANSI   |             |
| `LightYellow`  | ANSI   |             |
| `LightBlue`    | ANSI   |             |
| `LightMagenta` | ANSI   |             |
| `LightCyan`    | ANSI   |             |
| `White`        | ANSI   |             |

### 📈 PlotSymbol

This type determines what symbols are used to display data within the graphs

| Symbol      |
| ----------- |
| `Dot`       |
| `Block`     |
| `HalfBlock` |
| `Braille`   |
| `Bar`       |

### 🎡 SpinnerSymbol

This type determines the symbol used for the "spinner" on the loading screen

| Symbol               |
| -------------------- |
| `Ascii`              |
| `Arrow`              |
| `BlackCircle`        |
| `BoxDrawing`         |
| `BrailleOne`         |
| `BrailleDouble`      |
| `BrailleSix`         |
| `BrailleSixDouble`   |
| `BrailleEight`       |
| `BrailleEightDouble` |
| `Canadian`           |
| `Clock`              |
| `DoubleArrow`        |
| `HorizontalBlock`    |
| `OghamA`             |
| `OghamB`             |
| `OghamC`             |
| `Paranthesis`        |
| `QuadrantBlock`      |
| `QuadrantBlockCrack` |
| `VerticalBlock`      |
| `WhiteCircle`        |
| `WhiteSquare`        |
