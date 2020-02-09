# Path

## Definition

```F#
type PathPositioning =
    | Relative
    | Absolute

type EllipticalArcPathParameters =
    {
        Radius: Point
        RotationXAxis: float
        LargeArc: bool
        Sweep: bool
        Point: Point
    }

type ParameterizedPathPart =
    | HorizontalLineTo of Length seq
    | VerticalLineTo of Length seq
    | MoveTo of Point seq
    | LineTo of Point seq
    | CubicBezierCurveTo of (Point * Point * Point) seq
    | SmoothCubicBezierCurveTo of (Point * Point) seq
    | QuadraticBezierCurveTo of (Point * Point) seq
    | SmoothQuadraticBezierCurveTo of Point seq
    | EllipticalArcCurveTo of EllipticalArcPathParameters seq

type PathPart =
    | RelativePathPart of PathPositioning * ParameterizedPathPart
    | ClosePath

type Path =
    {
        PathParts: PathPart seq
    }
```

## Description

`Path` is used to create a [SVG path](https://www.w3.org/TR/SVG/paths.html).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Path.empty` | `Path` | create an empty path |
| `Path.addHorizontalLineTo` | `PathPositioning -> Length -> Path -> Path` | add a horizontal line of [Length](Length) to a path |
| `Path.addHorizontalLinesTo` | `PathPositioning -> seq<Length> -> Path -> Path` | add horizontal lines of [Length](Length) to a path |
| `Path.addVerticallLineTo` | `PathPositioning -> Length -> Path -> Path` | add a vertical line of [Length](Length) to a path |
| `Path.addVerticalLinesTo` | `PathPositioning -> seq<Length> -> Path -> Path` | add vertical lines of [Length](Length) to a path |
| `Path.addMoveTo` | `PathPositioning -> Point -> Path -> Path` | add a move to a [Point](Point) to a path |
| `Path.addMovesTo` | `PathPositioning -> seq<Point> -> Path -> Path` | add moves to some [Points](Point) to a path |
| `Path.addLineTo` | `PathPositioning -> Point -> Path -> Path` | add a line to a [Point](Point) to a path |
| `Path.addLinesTo` | `PathPositioning -> seq<Point> -> Path -> Path` | add lines to some [Points](Point) to a path |
| `Path.addCubicBezierCurveTo` | | |
| `Path.addCubicBezierCurvesTo` | | |
| `Path.addSmoothCubicBezierCurveTo` | | |
| `Path.addSmoothCubicBezierCurvesTo` | | |
| `Path.addQuadradicBezierCurveTo` | | |
| `Path.addQuadradicBezierCurvesTo` | | |
| `Path.addSmoothQuadradicBezierCurveTo` | | |
| `Path.addSmoothQuadradicBezierCurvesTo` | | |
| `Path.addClosePath` | `Path -> Path` | close a path |
| `Path.toString` | `Path -> string` | convert a path to a string |

## Usage

### Example
```F#
let path =
    Path.empty
        |> Path.addMoveTo Absolute (Point.ofFloats (10.0, 10.0))
        |> Path.addLineTo Absolute (Point.ofFloats (90.0, 90.0))
        |> Path.addVerticalLineTo Absolute (Length.ofFloat 10.0)
        |> Path.addHorizontalLineTo Absolute (Length.ofFloat 50.0)
 
let style = Style.create (Name Colors.Yellow) (Name Colors.Red) (Length.ofInt 3) 1.0

path
  |> Element.createWithStyle style
  |> printf "%A"
```

### Output
```html
<path stroke="red" stroke-width="3" fill="yellow" opacity="1" d="M10,10 L90,90 V10 H50"/>
```