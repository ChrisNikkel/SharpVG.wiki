# Polygon

## Definition

```F#
seq<Points>
```

## Description

`Polygon` is used to create a polygon

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Polygon.create` | `seq<Points> -> Polygon` | create a Polygon with a sequence of [Points](Point) |
| `Polygon.toString` | `Polygon -> string` | convert a Polygon to a string |

## Usage

### Example
```F#
let upperLeft =  Point.ofInts (55, 45)
let area = Area.ofInts (25, 15)

let style = Style.create (Name Colors.Red) (Name Colors.Green) (Length.ofInt 3) 1.0

Rect.create upperLeft area
  |> Element.ofRect
  |> Element.withStyle style
  |> Element.toString
  |> printf "%s"
```

### Output
```html
<rect stroke="green" stroke-width="3" fill="red" opacity="1" x="55" y="45" height="15" width="25"/>
```