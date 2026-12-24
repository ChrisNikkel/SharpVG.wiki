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

type FontVariant =
    | NormalVariant
    | SmallCaps

type TextBaseline =
    | AutoBaseline
    | MiddleBaseline
    | HangingBaseline
    | CentralBaseline
    | TextBeforeEdge
    | TextAfterEdge

type LengthAdjust =
    | Spacing
    | SpacingAndGlyphs

type TSpan =
    {
        Body: string
        Position: Point option   // x, y absolute position
        Offset: Point option     // dx, dy relative offset
        FontFamily: string option
        FontSize: float option
        FontWeight: FontWeight option
        FontStyle: FontStyle option
        FontVariant: FontVariant option
        Baseline: TextBaseline option
    }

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
        FontVariant: FontVariant option
        Baseline: TextBaseline option
        AlignmentBaseline: TextBaseline option
        WordSpacing: float option
        TextLength: float option
        LengthAdjust: LengthAdjust option
        Spans: TSpan list
    }
```

## Description

`Text` is used to create a [SVG text block](https://www.w3.org/TR/SVG/text.html).

Text bodies (including `TSpan` and `TextPath` bodies) are plain text. Characters such as `<` and `&` are escaped on output, so pass `"a < b"` rather than `"a &lt; b"`, and don't embed markup in a body string.

## Text Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Text.create` | `Point -> string -> Text` | create a text block at a specified [Point](Point) with a string body |
| `Text.withFont` | `string -> float -> Text -> Text` | set both font family and font size |
| `Text.withFontFamily` | `string -> Text -> Text` | set the font family |
| `Text.withFontSize` | `float -> Text -> Text` | set the font size |
| `Text.withFontWeight` | `FontWeight -> Text -> Text` | set the font weight (`NormalWeight`, `BoldWeight`, `BolderWeight`, `LighterWeight`, or `NumericWeight n`) |
| `Text.withFontStyle` | `FontStyle -> Text -> Text` | set the font style (`NormalStyle`, `ItalicStyle`, or `ObliqueStyle`) |
| `Text.withFontVariant` | `FontVariant -> Text -> Text` | set the font variant (`NormalVariant` or `SmallCaps`) |
| `Text.withAnchor` | `TextAnchor -> Text -> Text` | set the text anchor (horizontal alignment) |
| `Text.withLetterSpacing` | `float -> Text -> Text` | set the letter spacing |
| `Text.withDecoration` | `TextDecoration -> Text -> Text` | add text decoration (`Underline` or `StrikeThrough`) |
| `Text.withWritingMode` | `WritingMode -> Text -> Text` | set the writing mode |
| `Text.withBaseline` | `TextBaseline -> Text -> Text` | set the dominant-baseline attribute |
| `Text.withAlignmentBaseline` | `TextBaseline -> Text -> Text` | set the alignment-baseline attribute |
| `Text.withWordSpacing` | `float -> Text -> Text` | set the word spacing |
| `Text.withTextLength` | `float -> Text -> Text` | set the textLength (total rendered width) |
| `Text.withLengthAdjust` | `LengthAdjust -> Text -> Text` | set how textLength is distributed (`Spacing` or `SpacingAndGlyphs`) |
| `Text.addSpan` | `TSpan -> Text -> Text` | append a TSpan to the text element |
| `Text.withSpans` | `TSpan list -> Text -> Text` | replace all TSpans with the given list |
| `Text.toString` | `Text -> string` | convert a text block to a string |

## TSpan Functions

| Function | Signature | Description |
| --- | --- | --- |
| `TSpan.create` | `string -> TSpan` | create a span with a body string |
| `TSpan.withPosition` | `Point -> TSpan -> TSpan` | set an absolute x/y position for the span |
| `TSpan.withOffset` | `Point -> TSpan -> TSpan` | set a relative dx/dy offset for the span |
| `TSpan.withFontFamily` | `string -> TSpan -> TSpan` | set the font family |
| `TSpan.withFontSize` | `float -> TSpan -> TSpan` | set the font size |
| `TSpan.withFontWeight` | `FontWeight -> TSpan -> TSpan` | set the font weight |
| `TSpan.withFontStyle` | `FontStyle -> TSpan -> TSpan` | set the font style |
| `TSpan.withFontVariant` | `FontVariant -> TSpan -> TSpan` | set the font variant |
| `TSpan.withBaseline` | `TextBaseline -> TSpan -> TSpan` | set the dominant-baseline |
| `TSpan.toTag` | `TSpan -> Tag` | convert a span to a Tag |
| `TSpan.toString` | `TSpan -> string` | convert a span to a string |

## Usage

### Basic example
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

### Mixed font styles with TSpan

Use `Text.addSpan` to embed `<tspan>` elements for inline style changes within a single text block:

```F#
Text.create (Point.ofInts (10, 40)) "Hello "
|> Text.addSpan (TSpan.create "world" |> TSpan.withFontWeight BoldWeight)
|> Text.addSpan (TSpan.create "!" |> TSpan.withFontStyle ItalicStyle)
|> Element.create
|> Element.toString
```

### Output
```html
<text x="10" y="40">Hello <tspan font-weight="bold">world</tspan><tspan font-style="italic">!</tspan></text>
```
