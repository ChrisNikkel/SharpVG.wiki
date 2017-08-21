# Line

## Definition

```F#
type Line =
    {
        Point1: Point
        Point2: Point
    }
```

## Description

`Line` is used to create a [SVG line](https://www.w3.org/TR/SVG/shapes.html#LineElement) between two points

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Line.create` | `Point -> Point -> Line` | create a line from two [Points](Point) |
| `Line.toString` | `Line -> string` | convert a Line to a string |

## Usage

### Example
```F#
let start = Point.ofInts (5, 0)
let finish =  Point.ofInts (60, 9)

let style = Style.create (Name Colors.Cyan) (Name Colors.Blue) (Length.ofInt 3) 1.0

Line.create start finish
  |> Element.ofLine
  |> Element.withStyle style
  |> Element.toString
  |> printf "%s"
```

### Output
```html
<line stroke="blue" stroke-width="3" fill="cyan" opacity="1" x1="5" y1="0" x2="60" y2="9"/>
```