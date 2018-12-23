# Rect

## Definition

```F#
type Rect =
    {
        UpperLeft: Point
        Size: Area
        CornerRadius: Point option
    }
```

## Description

`Rect` is used to create a [SVG rectangle](https://www.w3.org/TR/SVG/shapes.html#RectElement).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Rect.create` | `Point -> Area -> Rect` | create a Rect with a specified [Point](Point) for the upper left corner and [Area](Area) |
| `Rect.withCornerRadius` | `Point -> Rect -> Rect` | add rounded corners with a specific radius defined by a [Point](Point) |
| `Rect.toString` | `Rect -> string` | convert a Rect to a string |
## Usage

### Example
```F#
let upperLeft =  Point.ofInts (55, 45)
let area = Area.ofInts (25, 15)

let style = Style.create (Name Colors.Red) (Name Colors.Green) (Length.ofInt 3) 1.0 1.0

Rect.create upperLeft area
  |> Element.createWithStyle style
  |> printf "%O"
```

### Output
```html
<rect stroke="green" stroke-width="3" fill="red" opacity="1" x="55" y="45" width="25" height="15"/>
```