# Image

## Definition

```F#
type Image =
    {
        UpperLeft: Point
        Size: Area
        Source: string
    }
```

## Description

`Image` is used to create a [SVG image](https://www.w3.org/TR/SVG/struct.html#ImageElement).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Image.create` | `Point -> Area -> string -> Image` | create an image at a [Point](Point) for the upper left corner  with a [Area](Area) and a string for the source |
| `Image.toString` | `Image -> string` | convert an image to a string |

## Usage

### Example
```F#
let upperLeft =  Point.ofInts (55, 45)
let area =  Area.ofInts (100, 50)
let style = Style.create (Name Colors.White) (Name Colors.Black) (Length.ofInt 1) 1.0

Image.create upperLeft area "image.png"
  |> Element.ofImage
  |> Element.withStyle style
  |> Element.toString
  |> printf "%s"
```

### Output
```html
<image stroke="black" stroke-width="1" fill="white" opacity="1" x="55" y="45" height="50" width="100" xlink:href="image.png"/>