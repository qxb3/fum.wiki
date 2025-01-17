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