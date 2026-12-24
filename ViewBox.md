# ViewBox

## Definition

```F#
type ViewBox =
    {
        Minimum: Point
        Size: Area
    }
```

## Description

`ViewBox` defines the internal coordinate system of an SVG or `<symbol>` element. It maps the logical coordinate space (where shapes are drawn) onto the physical viewport. Combined with `Svg.withViewBox` or `Symbol.create`, it enables scaling, zooming, and panning effects.

The `viewBox` attribute takes four values: `min-x min-y width height`. `ViewBox.create` takes a `Point` (minimum corner) and an `Area` (size).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `ViewBox.create` | `Point -> Area -> ViewBox` | create a viewBox from a minimum corner point and a size |
| `ViewBox.toAttributes` | `ViewBox -> Attribute list` | convert a viewBox to SVG attribute form (used internally) |

## Usage

### Setting a viewBox on an SVG

```F#
open SharpVG

let center = Point.ofInts (50, 50)
let radius = Length.ofInt 40
let circle = Circle.create center radius |> Element.create

let size = Area.ofInts (400, 400)
let viewBoxMin = Point.ofInts (0, 0)
let viewBoxSize = Area.ofInts (100, 100)
let viewBox = ViewBox.create viewBoxMin viewBoxSize

circle
|> Svg.ofElement
|> Svg.withSize size
|> Svg.withViewBox viewBox
|> Svg.toString
|> printf "%s"
```

This renders a 400×400 pixel SVG whose internal coordinate space is 100×100 units, so shapes drawn at coordinates 0–100 fill the full viewport.

### Output

```html
<svg width="400" height="400" viewBox="0 0 100 100"><circle r="40" cx="50" cy="50"/></svg>
```

## Pipeline

`ViewBox.create` → `Svg.withViewBox` or `Symbol.create` → [Svg](Svg) / [Symbol](Symbol)
