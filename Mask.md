# Mask

## Definition

```F#
type Mask =
    {
        Id: ElementId
        MaskUnits: FilterUnits option
        MaskContentUnits: FilterUnits option
        Location: Point option
        Size: Area option
        Body: Body
    }
```

## Description

A `Mask` defines an alpha-based clipping region. Unlike a [ClipPath](ClipPath) which clips by geometry, a mask uses the opacity and luminance of the mask shapes to determine visibility of the target element. **White = fully visible**, **black = fully hidden**, and grey values produce partial transparency.

Masks must be defined in a `<defs>` block (via `SvgDefinitions.addMask`) and referenced from a style using `Style.withMask`.

`MaskUnits` controls the coordinate space for the mask region itself: `UserSpaceOnUse` (default — absolute SVG coordinates) or `ObjectBoundingBox` (relative to the element's bounding box).

`MaskContentUnits` controls the coordinate space for the content inside the mask: `UserSpaceOnUse` (default) or `ObjectBoundingBox`.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Mask.create` | `ElementId -> Mask` | create an empty mask with the given id |
| `Mask.withMaskUnits` | `FilterUnits -> Mask -> Mask` | set the coordinate space for the mask region |
| `Mask.withMaskContentUnits` | `FilterUnits -> Mask -> Mask` | set the coordinate space for the mask content |
| `Mask.withLocation` | `Point -> Mask -> Mask` | set the position of the mask region |
| `Mask.withSize` | `Area -> Mask -> Mask` | set the size of the mask region |
| `Mask.addElement` | `Element -> Mask -> Mask` | add one element to the mask |
| `Mask.addElements` | `seq<Element> -> Mask -> Mask` | add multiple elements to the mask |
| `Mask.ofElement` | `ElementId -> Element -> Mask` | create a mask from a single element |
| `Mask.ofElements` | `ElementId -> seq<Element> -> Mask` | create a mask from a sequence of elements |

## Usage

```F#
open SharpVG

// Create a white circle as the mask shape (white = visible)
let maskCircle =
    Circle.create (Point.ofInts (100, 100)) (Length.ofInt 80)
    |> Element.createWithStyle (Style.createWithFill (Color.ofName Colors.White))

let mask = Mask.ofElement "fade" maskCircle

let maskedStyle =
    Style.createWithFill (Color.ofName Colors.Red)
    |> Style.withMask "fade"

let rect =
    Rect.create Point.origin (Area.ofInts (200, 200))
    |> Element.createWithStyle maskedStyle

let definitions = SvgDefinitions.create |> SvgDefinitions.addMask mask

[ rect ]
|> Svg.ofList
|> Svg.withDefinitions definitions
|> Svg.toString
```

## Pipeline

Shape → `Element.create` → `Mask.ofElement` → `SvgDefinitions.addMask` → `Style.withMask "id"` → [Style](Style)
