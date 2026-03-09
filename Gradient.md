# Gradient

## Definition

```F#
type GradientStop =
    {
        Offset: float
        Color: Color
        Opacity: float option
    }

type SpreadMethod = Pad | Reflect | Repeat

type LinearGradient =
    {
        Id: ElementId
        Point1: Point
        Point2: Point
        GradientUnits: FilterUnits option
        SpreadMethod: SpreadMethod option
        GradientTransform: Transform option
        Href: string option
        Stops: GradientStop list
    }

type RadialGradient =
    {
        Id: ElementId
        Center: Point
        Focal: Point option
        Radius: Length
        GradientUnits: FilterUnits option
        SpreadMethod: SpreadMethod option
        GradientTransform: Transform option
        Href: string option
        Stops: GradientStop list
    }

type Gradient =
    | Linear of LinearGradient
    | Radial of RadialGradient
```

## Description

Gradients are paint servers that smoothly transition between colors. They must be defined in a `<defs>` block (via `SvgDefinitions.addGradient`) and referenced by id from a `fill` or `stroke` using `Color.ofUrl`.

`GradientUnits` controls the coordinate space: `ObjectBoundingBox` (default — 0–1 relative to the element) or `UserSpaceOnUse` (absolute SVG coordinates).

## GradientStop Functions

| Function | Signature | Description |
| --- | --- | --- |
| `GradientStop.create` | `float -> Color -> GradientStop` | create a stop at the given offset (0.0–1.0) with a color |
| `GradientStop.createWithOpacity` | `float -> Color -> float -> GradientStop` | create a stop with an explicit opacity |
| `GradientStop.withOpacity` | `float -> GradientStop -> GradientStop` | add opacity to an existing stop |

## LinearGradient Functions

| Function | Signature | Description |
| --- | --- | --- |
| `LinearGradient.create` | `ElementId -> Point -> Point -> GradientStop list -> LinearGradient` | create a linear gradient from point1 to point2 with a list of stops |
| `LinearGradient.withGradientUnits` | `FilterUnits -> LinearGradient -> LinearGradient` | set the gradient coordinate space |
| `LinearGradient.withSpreadMethod` | `SpreadMethod -> LinearGradient -> LinearGradient` | set how the gradient behaves outside its bounds (`Pad`, `Reflect`, or `Repeat`) |
| `LinearGradient.withGradientTransform` | `Transform -> LinearGradient -> LinearGradient` | apply a Transform to the gradient coordinate system |
| `LinearGradient.withHref` | `string -> LinearGradient -> LinearGradient` | inherit stops from another gradient by id |

## RadialGradient Functions

| Function | Signature | Description |
| --- | --- | --- |
| `RadialGradient.create` | `ElementId -> Point -> Length -> GradientStop list -> RadialGradient` | create a radial gradient with a center point, radius, and stops |
| `RadialGradient.withFocal` | `Point -> RadialGradient -> RadialGradient` | set the focal point (where the gradient originates) |
| `RadialGradient.withGradientUnits` | `FilterUnits -> RadialGradient -> RadialGradient` | set the gradient coordinate space |
| `RadialGradient.withSpreadMethod` | `SpreadMethod -> RadialGradient -> RadialGradient` | set how the gradient behaves outside its bounds (`Pad`, `Reflect`, or `Repeat`) |
| `RadialGradient.withGradientTransform` | `Transform -> RadialGradient -> RadialGradient` | apply a Transform to the gradient coordinate system |
| `RadialGradient.withHref` | `string -> RadialGradient -> RadialGradient` | inherit stops from another gradient by id |

## Gradient Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Gradient.ofLinear` | `LinearGradient -> Gradient` | wrap a linear gradient |
| `Gradient.ofRadial` | `RadialGradient -> Gradient` | wrap a radial gradient |

## Usage

### Linear gradient fill

```F#
open SharpVG

let stops =
    [ GradientStop.create 0.0 (Color.ofName Colors.Blue)
      GradientStop.create 1.0 (Color.ofName Colors.White) ]

let gradient =
    LinearGradient.create "blueWhite" (Point.ofFloats (0.0, 0.0)) (Point.ofFloats (1.0, 0.0)) stops
    |> Gradient.ofLinear

let definitions =
    SvgDefinitions.create |> SvgDefinitions.addGradient gradient

let fillStyle = Style.createWithFill (Color.ofUrl "blueWhite")

let rect =
    Rect.create (Point.ofInts (10, 10)) (Area.ofInts (200, 100))
    |> Element.createWithStyle fillStyle

[ rect ]
|> Svg.ofList
|> Svg.withDefinitions definitions
|> Svg.toString
|> printf "%s"
```

### Radial gradient

```F#
let stops =
    [ GradientStop.create 0.0 (Color.ofName Colors.Yellow)
      GradientStop.createWithOpacity 1.0 (Color.ofName Colors.Red) 0.0 ]

let gradient =
    RadialGradient.create "sunburst" (Point.ofFloats (0.5, 0.5)) (Length.ofFloat 0.5) stops
    |> Gradient.ofRadial
```

## Pipeline

`GradientStop.create` → `LinearGradient.create` / `RadialGradient.create` → `Gradient.ofLinear` / `Gradient.ofRadial` → `SvgDefinitions.addGradient` → `Color.ofUrl` → [Style](Style)
