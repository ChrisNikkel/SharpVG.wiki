# Style

## Definition

```F#
type StrokeLinecap = ButtLinecap | RoundLinecap | SquareLinecap
type StrokeLinejoin = MiterLinejoin | RoundLinejoin | BevelLinejoin
type FillRule = NonZero | EvenOdd
type Visibility = Visible | Hidden | Collapse
type Display = Inline | DisplayNone

type Style =
    {
        Fill : Color option;
        Stroke : Color option;
        StrokeWidth : Length option;
        Opacity: float option;
        FillOpacity: float option;
        Name: string option;
        StrokeLinecap: StrokeLinecap option;
        StrokeLinejoin: StrokeLinejoin option;
        StrokeDashArray: float list option;
        StrokeDashOffset: float option;
        FillRule: FillRule option;
        ClipPath: string option;
        Filter: string option;
        MarkerStart: string option;
        MarkerMid: string option;
        MarkerEnd: string option;
        StrokeMiterLimit: float option;
        Mask: string option;
        Visibility: Visibility option;
        Display: Display option;
    }
```

## Description

`Style` is used to decorate SVG elements with colors and pen sizes.  It uses [Color](Color) and [Length](Length) to describe its attributes.  Naming styles enables them to be reused and reduces the overall size of the resulting SVG.

## Recommended: Pens

SharpVG uses **[Pen](Pen)** for stroke and fill in most examples. Build a `Style` from one or two pens, then attach it to an element.

### Creating pens

```F#
open SharpVG

let blue = Color.ofName Colors.Blue
let indigo = Color.ofName Colors.Indigo
let penWidth = Length.ofInt 3

let strokePen = Pen.create blue
let strokePen2 = Pen.createWithOpacityAndWidth indigo 1.0 penWidth

let p = Pen.cyan
```

### Style from pens

- **Style.createWithPen** — builds a style with that pen as the **stroke** (fill = None).
- **Style.withFillPen** — add or replace **fill** with a pen's color and opacity.
- **Style.withStrokePen** — set **stroke** from a pen on an existing style.

Example: rect with cyan fill and blue stroke:

```F#
let strokeColor = Color.ofName Colors.Blue
let fillColor = Color.ofName Colors.Cyan
let penWidth = Length.ofInt 3
let strokePen = Pen.createWithOpacityAndWidth strokeColor 1.0 penWidth
let fillPen = Pen.create fillColor
let style = Style.createWithPen strokePen |> Style.withFillPen fillPen
let position = Point.ofInts (10, 10)
let area = Area.ofInts (50, 50)
Rect.create position area
|> Element.createWithStyle style
|> Element.toString
```

### Styling flow

```mermaid
flowchart LR
    StrokePen[Stroke Pen] --> StyleObj[Style]
    FillPen[Fill Pen] --> StyleObj
    StyleObj --> Element[Element]
```

## Constants

| Constant | Type | Description |
| --- | --- | --- |
| `Style.empty` | Style | a style with no attributes that can be used as a base for the `Style.with` functions |

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Style.withName` | `Style -> Style` | adds a name to a style (used as the CSS class or selector). Throws `ArgumentException` if the name contains `{ } ; < @ \ / " '` |
| `Style.createWithPen` | `Pen -> Style` | creates a style with a specified stroke [Pen](Pen) |
| `Style.withStrokePen` | `Pen -> Style -> Style` | adds the stroke with a specified [Pen](Pen) |
| `Style.withFillPen` | `Pen -> Style -> Style` | adds the fill with a specified [Pen](Pen) |
| `Style.withFill` | `Color -> Style -> Style` | adds a fill attribute to a style |
| `Style.withStroke` | `Color -> Style -> Style` | adds a stroke color attribute to a style |
| `Style.withStrokeWidth` | `Length -> Style -> Style` | adds a stroke width attribute to a style |
| `Style.withOpacity` | `float -> Style -> Style` | adds a opacity attribute to a style |
| `Style.withStrokeLinecap` | `StrokeLinecap -> Style -> Style` | sets stroke-linecap (`ButtLinecap`, `RoundLinecap`, or `SquareLinecap`) |
| `Style.withStrokeLinejoin` | `StrokeLinejoin -> Style -> Style` | sets stroke-linejoin (`MiterLinejoin`, `RoundLinejoin`, or `BevelLinejoin`) |
| `Style.withStrokeDashArray` | `float list -> Style -> Style` | sets stroke-dasharray (list of dash and gap lengths) |
| `Style.withStrokeDashOffset` | `float -> Style -> Style` | sets stroke-dashoffset |
| `Style.withFillRule` | `FillRule -> Style -> Style` | sets fill-rule (`NonZero` or `EvenOdd`) |
| `Style.withClipPath` | `string -> Style -> Style` | references a [ClipPath](ClipPath) by id — renders as `clip-path: url(#id)` |
| `Style.withFilter` | `string -> Style -> Style` | references a Filter by id — renders as `filter: url(#id)` |
| `Style.withMarkerStart` | `string -> Style -> Style` | references a [Marker](Marker) by id for the start of a path/line |
| `Style.withMarkerMid` | `string -> Style -> Style` | references a [Marker](Marker) by id for midpoints of a path |
| `Style.withMarkerEnd` | `string -> Style -> Style` | references a [Marker](Marker) by id for the end of a path/line |
| `Style.withStrokeMiterLimit` | `float -> Style -> Style` | sets stroke-miterlimit (caps miter joins) |
| `Style.withMask` | `string -> Style -> Style` | references a [Mask](Mask) by id — renders as `mask: url(#id)` |
| `Style.withVisibility` | `Visibility -> Style -> Style` | sets visibility (`Visible`, `Hidden`, or `Collapse`) |
| `Style.withDisplay` | `Display -> Style -> Style` | sets display (`Inline` or `DisplayNone`) |
| `Style.create` | `Color -> Color -> Length -> float -> float -> Style` | creates a new style with a fill color, stroke color, stroke width, stroke opacity, and fill opacity |
| `Style.createNamed` | `Color -> Color -> Length -> float -> name -> Style` | creates a new style with a fill color, stroke color, stroke width, stroke opacity, fill opacity, and a name |
| `Style.createWithFill` | `Color -> Style` | creates a style with the specified fill color |
| `Style.createWithStroke` | `Color -> Style` | creates a style with the specified stroke color |
| `Style.createWithStrokeWidth` | `Length -> Style` | creates a style with the specified stroke width |
| `Style.createWithOpacity` | `Color -> Style` | creates a style with the specified stroke opacity |
| `Style.createWithFillOpacity` | `Color -> Style` | creates a style with the specified fill opacity |
| `Style.isNamed` | `Style -> bool` | returns true if the style is named |
| `Style.toString` | `Style -> string` | converts a style to a string appropriate for attributes |
| `Style.toCssString` | `Style -> string` | converts a style to a string appropriate for css |
| `Styles.toString` | `Seq<Style> -> Tag` | converts a sequence of styles into a string via CDATA |
| `Styles.named` | `Seq<Style> -> seq<Style>` | removes all unnamed styles in a sequence |

## Full control: Style.create

When you need explicit fill opacity, stroke width, and both colors in one call, use **Style.create**:

```F#
Style.create fill stroke strokeWidth opacity fillOpacity
```

See the `Style` type and module in the codebase for `withFill`, `withStroke`, `withOpacity`, and named styles (for CSS classes).

## Usage

### Example
```F#
let style1 =
  Style.createWithName "Default"
    |> Style.withFill (Color.ofName Colors.Blue)
    |> Style.withStroke (Color.ofName Colors.Aqua)
    |> Style.withOpacity 0.5

let color = Color.ofPercents (0.5, 0.5, 0.5)
let style2 = Style.createNamed color color Length.one 1.0 1.0 "Boring"

let styles = seq { yield style1; yield style2; }

printfn "style1 = %s" <| Style.toString style1
printfn "style2 = %s" <| Style.toCssString style2
printfn "styles = %s" <| Styles.toString styles
```

### Output
```
style1 = "stroke:aqua;fill:blue;opacity:0.5"
style2 = ".Boring {stroke:(0.5%,0.5%,0.5%);stroke-width:1;fill:(0.5%,0.5%,0.5%);opacity:1}"
styles = "<style type="text/css"><![CDATA[.Default {stroke:aqua;fill:blue;opacity:0.5} .Boring {stroke:(0.5%,0.5%,0.5%);stroke-width:1;fill:(0.5%,0.5%,0.5%);opacity:1}]]></style>"
```