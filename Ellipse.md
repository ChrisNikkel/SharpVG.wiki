# Ellipse

## Definition

```F#
type Ellipse =
    {
        Center: Point
        Radius: Point
    }
```

## Description

`Ellipse` is used to create a [SVG ellipse](https://www.w3.org/TR/SVG/shapes.html#EllipseElement).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Ellipse.create` | `Point -> Length -> Ellipse` | create a Ellipse with a specified [Point](Point) for the center and a [Point](Point) for the radius |
| `Ellipse.toString` | `Ellipse -> string` | convert a Ellipse to a string |

## Usage

### Example
```F#
let center =  Point.ofInts (55, 45)
let radius = Point.ofInts (5, 1)

let style = Style.create (Name Colors.Red) (Name Colors.Green) (Length.ofInt 3) 1.0

Ellipse.create center radius
  |> Element.ofEllipse
  |> Element.withStyle style
  |> Element.toString
  |> printf "%s"
```

### Output
```html
<ellipse stroke="green" stroke-width="3" fill="red" opacity="1" cx="55" cy="45" rx="5" ry="1"/>
```