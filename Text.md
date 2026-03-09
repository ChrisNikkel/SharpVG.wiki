# Text

## Definition

```F#
type TextAnchor =
    | Start
    | Middle
    | End
    | Inherit

type TextDecoration =
    | Underline
    | StrikeThrough

type WritingMode =
    | HorizontalTopToBottom
    | VerticalRightToLeft
    | VerticalLeftToRight

type FontWeight =
    | NormalWeight
    | BoldWeight
    | BolderWeight
    | LighterWeight
    | NumericWeight of int

type FontStyle =
    | NormalStyle
    | ItalicStyle
    | ObliqueStyle

type Text =
    {
        Position: Point
        Body: string
        FontFamily: string option
        FontSize: float option
        Anchor: TextAnchor option
        LetterSpacing: float option
        Decoration: TextDecoration option
        WritingMode: WritingMode option
        FontWeight: FontWeight option
        FontStyle: FontStyle option
    }
```

## Description

`Text` is used to create a [SVG text block](https://www.w3.org/TR/SVG/text.html).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Text.create` | `Point -> string -> Text` | create a text block at a specified [Point](Point) with a string body |
| `Text.withFont` | `string -> float -> Text -> Text` | set both font family and font size |
| `Text.withFontFamily` | `string -> Text -> Text` | set the font family |
| `Text.withFontSize` | `float -> Text -> Text` | set the font size |
| `Text.withFontWeight` | `FontWeight -> Text -> Text` | set the font weight (`NormalWeight`, `BoldWeight`, `BolderWeight`, `LighterWeight`, or `NumericWeight n`) |
| `Text.withFontStyle` | `FontStyle -> Text -> Text` | set the font style (`NormalStyle`, `ItalicStyle`, or `ObliqueStyle`) |
| `Text.withAnchor` | `TextAnchor -> Text -> Text` | set the text anchor (horizontal alignment) |
| `Text.withLetterSpacing` | `float -> Text -> Text` | set the letter spacing |
| `Text.withDecoration` | `TextDecoration -> Text -> Text` | add text decoration (`Underline` or `StrikeThrough`) |
| `Text.withWritingMode` | `WritingMode -> Text -> Text` | set the writing mode |
| `Text.toString` | `Text -> string` | convert a text block to a string |

## Usage

### Example
```F#
let position = Point.ofInts (55, 45)

let style = Style.create (Name Colors.White) (Name Colors.Black) (Length.ofInt 1) 1.0 1.0

Text.create position "Hello World!"
  |> Text.withFontWeight BoldWeight
  |> Text.withFontStyle ItalicStyle
  |> Element.createWithStyle style
  |> printf "%O"
```

### Output
```html
<text stroke="black" stroke-width="1" fill="white" opacity="1" x="55" y="45" font-weight="bold" font-style="italic">Hello World!</text>
```
