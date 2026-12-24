# Svg

## Definition

```F#
type Svg = {
    Body: Body
    Definitions: SvgDefinitions option
    Size: Area option
    ViewBox: ViewBox option
    Title: string option
    Description: string option
}
```

## Description

`Svg` is the top-level container that turns elements (and groups) into an SVG document or a full HTML page. It is used to create an SVG snippet or HTML with embedded SVG.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Svg.ofSeq` | `seq<Element> -> Svg` | create a Svg from a sequence of elements |
| `Svg.ofList` | `list<Element> -> Svg` | create a Svg from a list of elements |
| `Svg.ofArray` | `array<Element> -> Svg` | create a Svg from an array of elements |
| `Svg.ofElement` | `Element -> Svg` | create a Svg from an [Element](Element) |
| `Svg.ofGroup` | `Group -> Svg` | create a Svg from a [Group](Group) |
| `Svg.ofElementsWithDefinitions` | `SvgDefinitions -> seq<Element> -> Svg` | create a Svg with a definitions block and a sequence of elements as the body |
| `Svg.withDefinitions` | `SvgDefinitions -> Svg -> Svg` | attach a definitions block (rendered as `<defs>...</defs>`) to a Svg |
| `Svg.withSize` | `Area -> Svg -> Svg` | add a size to a Svg |
| `Svg.withViewBox` | `ViewBox -> Svg -> Svg` | add a viewBox to a Svg |
| `Svg.withTitle` | `string -> Svg -> Svg` | add a `<title>` element (improves accessibility) |
| `Svg.withDescription` | `string -> Svg -> Svg` | add a `<desc>` element (improves accessibility) |
| `Svg.toString` | `Svg -> string` | convert a Svg to a string |
| `Svg.toHtml` | `string -> Svg -> string` | convert a Svg to an HTML document with the given title |
| `Svg.toHtmlWithCss` | `string -> string -> Svg -> string` | convert a Svg to an HTML document with the given title and inline CSS |

## Usage

### Example
```F#
let center = Point.ofInts (60, 60)
let radius = Length.ofInt 50
let style = Style.create (Name Colors.Violet) (Name Colors.Indigo) (Length.ofInt 3) 1.0 1.0

Circle.create center radius
  |> Element.createWithStyle style
  |> Svg.ofElement
  |> Svg.toHtml "Example"
  |> printf "%s"
```

### Output
```html
<!DOCTYPE html>
<html>
<head>
<title>Example</title>
</head>
<body>
<svg><circle stroke="indigo" stroke-width="3" fill="violet" opacity="1" r="50" cx="60" cy="60"/></svg>
</body>
</html>
```

## Definitions (defs)

Reusable content (symbols, filters, gradients, etc.) can be placed in a **definitions** block so it is not rendered directly; reference it by id (e.g. with `<use href="#id">`). Build a **SvgDefinitions** and attach it to the Svg.

- **SvgDefinitions.create** — start an empty definitions block.
- **SvgDefinitions.addElement** / **SvgDefinitions.addGroup** — add elements or groups (referenced items must have an id, e.g. via `Element.withName`).
- **SvgDefinitions.addGradient** — add a [Gradient](Gradient) (linear or radial).
- **SvgDefinitions.addClipPath** — add a [ClipPath](ClipPath).
- **SvgDefinitions.addMarker** — add a [Marker](Marker) (arrowhead, etc.).
- **SvgDefinitions.addFilter** — add a [Filter](Filter).
- **SvgDefinitions.addMask** — add a [Mask](Mask).
- **SvgDefinitions.addPattern** — add a [Pattern](Pattern).

### Example: symbol in definitions, use in body
```F#
let viewBox = ViewBox.create Point.origin Area.full
let symbolContent = [ Circle.create Point.origin (Length.ofInt 10) |> Element.create ]
let circleIconSymbol = Symbol.create viewBox |> Symbol.withBody symbolContent |> Element.createWithName "icon"
let useEl = Use.create circleIconSymbol Point.origin |> Element.create

let definitions = SvgDefinitions.create |> SvgDefinitions.addElement circleIconSymbol
let svg = [ useEl ] |> Svg.ofElementsWithDefinitions definitions
// Or: let svg = [ useEl ] |> Svg.ofSeq |> Svg.withDefinitions definitions
```

The output will contain `<defs><symbol id="icon">...</symbol></defs>` followed by `<use href="#icon" .../>`.

## Optional: size and viewBox

Use **Svg.withSize** and **Svg.withViewBox** to set the SVG dimensions and coordinate system:

```F#
let size = Area.ofInts (400, 300)
let viewBoxMin = Point.ofInts (0, 0)
let viewBoxSize = Area.ofInts (100, 100)
let svg =
    rect |> Svg.ofElement
    |> Svg.withSize size
    |> Svg.withViewBox (ViewBox.create viewBoxMin viewBoxSize)
```

## HTML with CSS

Use `Svg.toHtmlWithCss` to embed a `<style>` block in the generated HTML page:

```F#
let center = Point.ofInts (60, 60)
let radius = Length.ofInt 50
let css = "circle { cursor: pointer; }"

Circle.create center radius
|> Element.create
|> Svg.ofElement
|> Svg.toHtmlWithCss "Example" css
|> printf "%s"
```

Pass an empty string `""` for `css` to get the same output as `toHtml`.

## Pipeline

Shape or [Group](Group) → [Element](Element) (optional [Style](Style)) → Svg (ofElement / ofSeq) → toString or toHtml.

See also: [SvgDefinitions](SvgDefinitions), [ViewBox](ViewBox), [Symbol](Symbol), [Use](Use)
