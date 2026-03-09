# ClipPath

## Definition

```F#
type ClipPath =
    {
        Id: ElementId
        ClipPathUnits: FilterUnits option
        Body: Body
    }
```

## Description

A `ClipPath` defines a clipping region. Elements inside the clip path act as a mask — only the parts of a target element that fall within the clipping region are rendered. Clip paths must be defined in a `<defs>` block (via `SvgDefinitions.addClipPath`) and referenced from a style using `Style.withClipPath`.

`ClipPathUnits` controls the coordinate space: `UserSpaceOnUse` (default — absolute SVG coordinates) or `ObjectBoundingBox` (relative to the element's bounding box).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `ClipPath.create` | `ElementId -> ClipPath` | create an empty clip path with the given id |
| `ClipPath.withClipPathUnits` | `FilterUnits -> ClipPath -> ClipPath` | set the coordinate space |
| `ClipPath.addElement` | `Element -> ClipPath -> ClipPath` | add one element to the clipping region |
| `ClipPath.addElements` | `seq<Element> -> ClipPath -> ClipPath` | add multiple elements to the clipping region |
| `ClipPath.ofElement` | `ElementId -> Element -> ClipPath` | create a clip path from a single element |
| `ClipPath.ofElements` | `ElementId -> seq<Element> -> ClipPath` | create a clip path from a sequence of elements |

## Usage

```F#
open SharpVG

// Define a circular clip region
let clipCircle =
    Circle.create (Point.ofInts (100, 100)) (Length.ofInt 80)
    |> Element.create

let clipPath = ClipPath.ofElement "myClip" clipCircle

// Apply the clip path to an image or shape
let clippedStyle = Style.createWithFill (Color.ofName Colors.Red) |> Style.withClipPath "myClip"

let rect =
    Rect.create Point.origin (Area.ofInts (200, 200))
    |> Element.createWithStyle clippedStyle

let definitions = SvgDefinitions.create |> SvgDefinitions.addClipPath clipPath

[ rect ]
|> Svg.ofList
|> Svg.withDefinitions definitions
|> Svg.toString
|> printf "%s"
```

## Pipeline

Shape → `Element.create` → `ClipPath.ofElement` → `SvgDefinitions.addClipPath` → `Style.withClipPath "id"` → [Style](Style)
