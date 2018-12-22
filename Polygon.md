# Polygon

## Definition

```F#
type Polygon =
    {
        Points: seq<Point>
    }
```

## Description

`Polygon` is used to create a [SVG polygon](https://www.w3.org/TR/SVG/shapes.html#PolygonElement).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Polygon.create` | `seq<Point> -> Polygon` | create a Polygon with a sequence of [Points](Point) |
| `Polygon.empty` | `Polygon` | create an empty Polygon |
| `Polygon.ofSeq` | `seq<Point> -> Polygon` | create a Polygon with a sequence of [Points](Point) |
| `Polygon.ofList` | `Point list -> Polygon` | create a Polygon with a list of [Points](Point) |
| `Polygon.ofArray` | `Point [] -> Polygon` | create a Polygon with an array of [Points](Point) |
| `Polygon.toString` | `Polygon -> string` | convert a Polygon to a string |

## Usage

### Example
```F#
let points =
  seq {
    yield Point.ofInts (55, 45);
    yield Point.ofInts (45, 45);
    yield Point.ofInts (45, 15);
    yield Point.ofInts (10, 5);
  }

let style = Style.create (Name Colors.Yellow) (Name Colors.Red) (Length.ofInt 3) 1.0 1.0

points
  |> Polygon.ofSeq
  |> Element.createWithStyle style
  |> printf "%O"
```

### Output
```html
<polygon stroke="red" stroke-width="3" fill="yellow" opacity="1" points="55,45 45,45 45,15 10,5"/>
```