# Pattern

## Definition

```F#
type Pattern =
    {
        Id: ElementId
        Position: Point option
        Size: Area option
        PatternUnits: FilterUnits option
        PatternContentUnits: FilterUnits option
        PatternTransform: Transform option
        ViewBox: ViewBox option
        Body: Body
    }
```

## Description

A `Pattern` is a paint server that tiles its content to fill or stroke a shape. It must be defined in a `<defs>` block (via `SvgDefinitions.addPattern`) and referenced as a color using `Color.ofUrl`.

`PatternUnits` controls the coordinate space for the pattern's position and size. `ObjectBoundingBox` (coordinates relative to the element's bounding box, useful for scaling patterns automatically) or `UserSpaceOnUse` (absolute SVG coordinates — the default when not specified).

`PatternContentUnits` controls the coordinate space for the content drawn inside the pattern tile: `UserSpaceOnUse` (default) or `ObjectBoundingBox`.

`PatternTransform` applies a [Transform](Transform) to the pattern's coordinate system, enabling rotation, skew, or scaling of the tiled pattern.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Pattern.create` | `ElementId -> Area -> Pattern` | create a pattern with the given id and tile size |
| `Pattern.withPosition` | `Point -> Pattern -> Pattern` | set the position of the pattern tile origin |
| `Pattern.withSize` | `Area -> Pattern -> Pattern` | set the size of the pattern tile |
| `Pattern.withPatternUnits` | `FilterUnits -> Pattern -> Pattern` | set the coordinate space for position and size |
| `Pattern.withPatternContentUnits` | `FilterUnits -> Pattern -> Pattern` | set the coordinate space for tile content |
| `Pattern.withPatternTransform` | `Transform -> Pattern -> Pattern` | apply a transform to the pattern coordinate system |
| `Pattern.withViewBox` | `ViewBox -> Pattern -> Pattern` | set a viewBox for the pattern tile |
| `Pattern.addElement` | `Element -> Pattern -> Pattern` | add one element to the pattern tile |
| `Pattern.addElements` | `seq<Element> -> Pattern -> Pattern` | add multiple elements to the pattern tile |
| `Pattern.ofElement` | `ElementId -> Area -> Element -> Pattern` | create a pattern from a single element with the given tile size |
| `Pattern.ofElements` | `ElementId -> Area -> seq<Element> -> Pattern` | create a pattern from a sequence of elements with the given tile size |

## Usage

### Diagonal stripe pattern

```F#
open SharpVG

// Create a diagonal stripe: a thin line in a 10x10 tile
let stripeStyle = Style.createWithStroke (Color.ofName Colors.Black) |> Style.withStrokeWidth (Length.ofInt 1)
let stripe = Line.create (Point.ofInts (0, 0)) (Point.ofInts (10, 10)) |> Element.createWithStyle stripeStyle

let pattern =
    Pattern.ofElement "stripes" (Area.ofInts (10, 10)) stripe
    |> Pattern.withPatternUnits UserSpaceOnUse

let fillStyle = Style.createWithFill (Color.ofUrl "stripes")

let rect =
    Rect.create Point.origin (Area.ofInts (200, 200))
    |> Element.createWithStyle fillStyle

let definitions = SvgDefinitions.create |> SvgDefinitions.addPattern pattern

[ rect ]
|> Svg.ofList
|> Svg.withDefinitions definitions
|> Svg.toString
```

## Pipeline

Shape → `Element.create` → `Pattern.ofElement` → `SvgDefinitions.addPattern` → `Color.ofUrl "id"` → [Style](Style)
