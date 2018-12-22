# Polyline

## Definition

```F#
type Polyline =
    {
        Points: seq<Point>
    }
```

## Description

`Polyline` is used to create a [SVG polyline](https://www.w3.org/TR/SVG/shapes.html#PolylineElement).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Polyline.create` | `seq<Point> -> Polyline` | create a Polyline with a sequence of [Points](Point) |
| `Polyline.empty` | `Polyline` | create an empty Polyline |
| `Polyline.ofSeq` | `seq<Point> -> Polyline` | create a Polyline with a sequence of [Points](Point) |
| `Polyline.ofList` | `Point list -> Polyline` | create a Polyline with a list of [Points](Point) |
| `Polyline.ofArray` | `Point [] -> Polyline` | create a Polyline with an array of [Points](Point) |
| `Polyline.toString` | `Polyline -> string` | convert a Polyline to a string |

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
  |> Element.createWithStyle style
  |> printf "%O"
```

### Output
```html
<polyline stroke="red" stroke-width="3" fill="yellow" opacity="1" points="55,45 45,45 45,15 10,5"/>
```