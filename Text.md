# Text

## Definition

```F#
type TextAnchor =
    | Start
    | Middle
    | End
    | Inherit

type Text =
    {
        UpperLeft: Point
        Body: string
        FontFamily: string option
        FontSize: int option
        Anchor: TextAnchor option
    }
```

## Description

`Text` is used to create a [SVG text block](https://www.w3.org/TR/SVG/shapes.html#TextElement)

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Text.create` | `Point -> Length -> Text` | create a text block at a specified [Point](Point) for the upper left corner and a string for the body |
| `Text.withFont` | `string -> int -> Text -> Text` | add a string font family and a integer font size to a text block |
| `Text.withFontFamily` | `string -> Text -> Text` | add a string font family to a text block |
| `Text.withFontSize` | `string -> Text -> Text` | add a integer font size to a text block |
| `Text.withAnchor` | `TextAnchor -> Text -> Text` | add a text anchor to a text block |
| `Text.toString` | `Text -> string` | convert a text block to a string |

## Usage

### Example
```F#
let upperLeft =  Point.ofInts (55, 45)

let style = Style.create (Name Colors.White) (Name Colors.Black) (Length.ofInt 1) 1.0

Text.create upperLeft "Hello World!"
  |> Element.ofText
  |> Element.withStyle style
  |> Element.toString
  |> printf "%s"
```

### Output
```html
<text stroke="black" stroke-width="1" fill="white" opacity="1" x="55" y="45">Hello World!</text>
```