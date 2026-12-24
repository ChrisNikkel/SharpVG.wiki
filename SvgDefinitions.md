# SvgDefinitions

## Definition

```F#
type SvgDefinitionsContent =
    | ElementDef of Element
    | GroupDef of Group
    | GradientDef of Gradient
    | ClipPathDef of ClipPath
    | MarkerDef of Marker
    | FilterDef of Filter
    | MaskDef of Mask
    | PatternDef of Pattern

type SvgDefinitions = {
    Contents: seq<SvgDefinitionsContent>
}
```

## Description

`SvgDefinitions` builds a `<defs>` block — the SVG section that holds reusable content which is not rendered directly. Items defined here (gradients, clip paths, filters, symbols, etc.) can be referenced by id from elements elsewhere in the document.

Attach a definitions block to a `Svg` via `Svg.withDefinitions` or `Svg.ofElementsWithDefinitions`.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `SvgDefinitions.create` | `SvgDefinitions` | an empty definitions block (same as `SvgDefinitions.empty`) |
| `SvgDefinitions.empty` | `SvgDefinitions` | an empty definitions block |
| `SvgDefinitions.withContents` | `seq<SvgDefinitionsContent> -> SvgDefinitions -> SvgDefinitions` | replace all contents |
| `SvgDefinitions.addElement` | `Element -> SvgDefinitions -> SvgDefinitions` | add an element (must have an id via `Element.withName`) |
| `SvgDefinitions.addElements` | `seq<Element> -> SvgDefinitions -> SvgDefinitions` | add multiple elements |
| `SvgDefinitions.addGroup` | `Group -> SvgDefinitions -> SvgDefinitions` | add a [Group](Group) |
| `SvgDefinitions.addGradient` | `Gradient -> SvgDefinitions -> SvgDefinitions` | add a [Gradient](Gradient) |
| `SvgDefinitions.addClipPath` | `ClipPath -> SvgDefinitions -> SvgDefinitions` | add a [ClipPath](ClipPath) |
| `SvgDefinitions.addMarker` | `Marker -> SvgDefinitions -> SvgDefinitions` | add a [Marker](Marker) |
| `SvgDefinitions.addFilter` | `Filter -> SvgDefinitions -> SvgDefinitions` | add a [Filter](Filter) |
| `SvgDefinitions.addMask` | `Mask -> SvgDefinitions -> SvgDefinitions` | add a [Mask](Mask) |
| `SvgDefinitions.addPattern` | `Pattern -> SvgDefinitions -> SvgDefinitions` | add a [Pattern](Pattern) |
| `SvgDefinitions.toStyles` | `SvgDefinitions -> seq<Style>` | collect all styles from elements/groups in the definitions block |
| `SvgDefinitions.toString` | `SvgDefinitions -> string` | convert to a `<defs>...</defs>` string |

## Usage

### Multiple reusable items

```F#
open SharpVG

// Define a gradient
let stops =
    [ GradientStop.create 0.0 (Color.ofName Colors.Blue)
      GradientStop.create 1.0 (Color.ofName Colors.White) ]
let gradient =
    LinearGradient.create "grad" (Point.ofFloats (0.0, 0.0)) (Point.ofFloats (1.0, 0.0)) stops
    |> Gradient.ofLinear

// Define a clip path
let clipCircle =
    Circle.create (Point.ofInts (100, 100)) (Length.ofInt 80)
    |> Element.create
let clipPath = ClipPath.ofElement "clip" clipCircle

// Combine into definitions
let definitions =
    SvgDefinitions.create
    |> SvgDefinitions.addGradient gradient
    |> SvgDefinitions.addClipPath clipPath

let fillStyle = Style.createWithFill (Color.ofUrl "grad") |> Style.withClipPath "clip"
let rect =
    Rect.create (Point.ofInts (20, 20)) (Area.ofInts (160, 160))
    |> Element.createWithStyle fillStyle

[ rect ]
|> Svg.ofElementsWithDefinitions definitions
|> Svg.toString
|> printf "%s"
```

## Pipeline

`SvgDefinitions.create` → `SvgDefinitions.add*` (chained) → `Svg.withDefinitions` or `Svg.ofElementsWithDefinitions` → [Svg](Svg)

See also: [Gradient](Gradient), [ClipPath](ClipPath), [Marker](Marker), [Filter](Filter), [Mask](Mask), [Pattern](Pattern), [Symbol](Symbol)
