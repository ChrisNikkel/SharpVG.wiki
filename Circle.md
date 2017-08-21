# Circle

## Definition

```F#
type Circle =
    {
        Center: Point
        Radius: Length
    }
```

## Description

`Circle` is used to create a [SVG circle](https://www.w3.org/TR/SVG/shapes.html#CircleElement).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Circle.create` | `Point -> Length -> Circle` | create a Ellipse with a specified [Point](Point) for the center and a [Length](Length) of the radius |
| `Circle.toString` | `Circle -> string` | convert a Circle to a string |

## Usage

### Example
```F#
let center =  Point.ofInts (15, 15)
let radius = Length.ofInt 5

let style = Style.create (Name Colors.Cyan) (Name Colors.Blue) (Length.ofInt 3) 1.0

Circle.create center radius
  |> Element.ofCircle
  |> Element.withStyle style
  |> Element.toString
  |> printf "%s"
```

### Output
```html
<circle stroke="blue" stroke-width="3" fill="cyan" opacity="1" r="5" cx="15" cy="15"/>
```