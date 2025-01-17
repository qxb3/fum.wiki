## Overview

Fum's configuration is located in `$HOME/.config/fum.json.` This file defines the layout and behavior of widgets in your Fum application. The configuration is structured in JSON format and supports various customizable properties.

## Widget Properties

### Width & Height

`width` and `height` are often optional properties. When not defined, the widget will automatically fill the remaining available space.

### Direction

This property specifies the layout direction of the component.

- Values:
  * `horizontal`
  * `vertical`
- Default: `horizontal`

### LabelAlignment

Specifies the alignment of text within a label.

- Values:
  * `left`
  * `center`
  * `right`
- Default: `left`

### ContainerFlex

Defines how space is distributed among items in a container.

- Values:
  * `start`
  * `center`
  * `end`
  * `space-around`
  * `space-between`
- Default: `start`

## Widgets

### Container

A container widget that organizes child widgets in a specific direction and layout.

- Fields:
  * `width`: `u16` (Optional). Specifies the width of the container. See [#Width & Height](#width--height).
  * `height`: `u16` (Optional). Specifies the height of the container. See [#Width & Height](#width--height).
  * `direction`: `Direction` (Optional). Specifies the layout direction of child widgets. See [#Direction](#direction).
  * `flex`: `ContainerFlex` (Optional). Specifies how space is distributed among child widgets. See [#ContainerFlex](#containerflex).
  * `children`: `Widgets[]` (Required). The childrens of the container.

### CoverArt

Displays music cover art.

- Fields:
  * `width`: `u16` (Optional). Specifies the width of the cover art. See [#Width & Height](#width--height).
  * `height`: `u16` (Optional). Specifies the height of the cover art. See [#Width & Height](#width--height).

### Label

Displays a text label.

- Fields:
  * `text`: `Text` (Required). The text to display in the label. See [#Text](#text).
  * `align`: `LabelAlignment` (Optional). Specifies the alignment of the text. See [#LabelAlignment](#labelalignment).
  * `truncate`: `boolean` (Optional). Specifies whether to truncate the text if it exceeds the available space.
    * Default: `true`

### Button

- Fields:
  * `text`: `Text` (Required). The text to display in the button. See [#Text](#text).
  * `id`: `String` (Optional). A unique identifier for the button, This is used for identifying where the button is in the terminal and if its been clicked. (Automatically generated if not provided.)
  * `action`: `String` (Optional). Specifies an action to perform when the button is clicked. See [#Functions](#functions).
  * `exec`: `String` (Optional). Spawns a shell command to execute when the button is clicked.

### Progress

Displays a progress bar.

- Fields:
  * `progress`: `String` (Required). The character used to represent the filled portion of the progress bar.
  * `empty`: `String` (Required). The character used to represent the empty portion of the progress bar.
  * `size`: `u16` (Optional). specifies the size of the progress bar. See [#Width & Height](#width--height).

### Empty

Represents an empty space.

- Fields:
  * `size`: `u16` (Required). Specifies the size of the empty space.