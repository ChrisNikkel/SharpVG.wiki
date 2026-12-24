# Use

## Definition

```F#
type Use =
    {
        Name: ElementId
        Position: Point
        Size: Area option
    }
```

## Description

`Use` renders a named element (defined in `<defs>` or elsewhere in the document) at a given position. It produces a `<use href="#id" .../>` element. The referenced element must have an id — set one with `Element.withName` before adding it to definitions.

Use `Use.create` when you are certain the element has a name, or `Use.tryCreate` for safe handling when the element may not have one.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Use.create` | `Element -> Point -> Use` | create a Use referencing the element's id at the given position; throws if the element has no id |
| `Use.tryCreate` | `Element -> Point -> Use option` | safe version — returns `None` if the element has no id |
| `Use.toString` | `Use -> string` | convert to an SVG `<use>` string |

## Usage

```F#
open SharpVG

// Define a circle symbol in defs
let center = Point.ofInts (0, 0)
let radius = Length.ofInt 20
let circleElement =
    Circle.create center radius
    |> Element.createWithName "dot"

let definitions =
    SvgDefinitions.create
    |> SvgDefinitions.addElement circleElement

// Place the symbol at two positions
let position1 = Point.ofInts (50, 50)
let position2 = Point.ofInts (150, 80)
let use1 = Use.create circleElement position1 |> Element.create
let use2 = Use.create circleElement position2 |> Element.create

[ use1; use2 ]
|> Svg.ofElementsWithDefinitions definitions
|> Svg.toString
|> printf "%s"
```

### Output

```html
<svg><defs><circle id="dot" r="20" cx="0" cy="0"/></defs><use href="#dot" x="50" y="50"/><use href="#dot" x="150" y="80"/></svg>
```

## Pipeline

`Element.createWithName` → `SvgDefinitions.addElement` → `Use.create` → `Element.create` → [Svg](Svg)
