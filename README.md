# fable

[![Package Version](https://img.shields.io/hexpm/v/lustre_fable)](https://hex.pm/packages/lustre_fable)
[![Hex Docs](https://img.shields.io/badge/hex-docs-ffaff3)](https://hexdocs.pm/lustre_fable/)

A Storybook-like component showcase library for [Lustre](https://hexdocs.pm/lustre/). Organize your UI components into chapters and stories, with interactive controls to test different states.

## Installation

```sh
gleam add lustre_fable
```

## Quick start

Create a storybook by defining a book with chapters containing stories:

```gleam
import lustre/dev/fable

pub fn main() {
  let storybook =
    fable.book("My Components", [
      fable.chapter("Buttons", [
        primary_button_story(),
        secondary_button_story(),
      ]),
      fable.chapter("Forms", [
        text_input_story(),
      ]),
    ])

  let assert Ok(_) = fable.start(storybook)
}
```

## Writing stories

A story showcases a single component or component variation. Use `fable.story` to create one, then `fable.scene` to render the view:

```gleam
import lustre/attribute
import lustre/dev/fable
import lustre/element/html

pub fn primary_button_story() {
  use <- fable.story("Primary button")

  let view = fn(_controls) {
    html.button(
      [attribute.class("btn btn-primary")],
      [html.text("Click me")],
    )
  }

  fable.scene(view)
}
```

## Interactive controls

Add controls to let users interact with your components. Controls appear in a panel and their values can be read in the view:

```gleam
import lustre/attribute
import lustre/dev/fable
import lustre/element/html
import lustre/event

pub fn input_story() {
  use <- fable.story("Text input")

  // Define controls - each creates an interactive input in the control panel
  use value <- fable.input("Value", "default text")
  use disabled <- fable.checkbox("Disabled")

  let view = fn(controls) {
    html.input([
      attribute.value(fable.get(controls, value)),
      attribute.disabled(fable.get(controls, disabled)),
      event.on_input(fable.set(value, _)),
    ])
  }

  fable.scene(view)
}
```

Available controls:
- `fable.input(label, default)` - Text input
- `fable.checkbox(label)` - Boolean toggle
- `fable.select(label, options)` - Dropdown select

## External stylesheets

Load CSS frameworks or custom stylesheets:

```gleam
pub fn main() {
  let storybook =
    fable.book("Bootstrap Components", [
      fable.external_stylesheet("https://cdn.jsdelivr.net/npm/bootstrap@5.3.6/dist/css/bootstrap.min.css"),
      fable.chapter("Components", [
        button_story(),
      ]),
    ])

  let assert Ok(_) = fable.start(storybook)
}
```

You can also use `fable.stylesheet(css)` for inline CSS.

## API reference

Further documentation can be found at <https://hexdocs.pm/lustre_fable>.

## Development

```sh
gleam run   # Run the project
gleam test  # Run the tests
gleam docs build  # Build documentation
```
