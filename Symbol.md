# Symbol

## Definition

```F#
type Symbol =
    {
        ViewBox: ViewBox
        Size: Area option
        Position: Point option
        Reference: Point option
        PreserveAspectRatio: PreserveAspectRatio option
        Elements: seq<Element>
    }
```

## Description

`Symbol` defines a reusable SVG template in a `<symbol>` element. Symbols are not rendered directly — they must be placed in a `<defs>` block and instantiated with `Use`. A symbol has its own [ViewBox](ViewBox), so its contents are drawn in the symbol's coordinate space and scaled to the `Use` element's size.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Symbol.create` | `ViewBox -> Symbol` | create an empty symbol with the given viewBox |
| `Symbol.withSize` | `Area option -> Symbol -> Symbol` | set the intrinsic width and height of the symbol |
| `Symbol.withPosition` | `Point option -> Symbol -> Symbol` | set the x/y position of the symbol |
| `Symbol.withReference` | `Point option -> Symbol -> Symbol` | set the reference point (`refX`/`refY`) within the viewBox |
| `Symbol.withPreserveAspectRatio` | `PreserveAspectRatio -> Symbol -> Symbol` | set scaling behavior when the viewport aspect ratio differs |
| `Symbol.withBody` | `seq<Element> -> Symbol -> Symbol` | replace the symbol's child elements |
| `Symbol.addElement` | `Element -> Symbol -> Symbol` | add a single element to the symbol |
| `Symbol.addElements` | `seq<Element> -> Symbol -> Symbol` | add multiple elements to the symbol |
| `Symbol.toString` | `Symbol -> string` | convert the symbol to an SVG string |

## Usage

```F#
open SharpVG

// Create a reusable icon symbol
let viewBox = ViewBox.create Point.origin (Area.ofInts (100, 100))
let center = Point.ofInts (50, 50)
let radius = Length.ofInt 40
let fillStyle = Style.createWithFill (Color.ofName Colors.Blue)

let iconSymbol =
    Symbol.create viewBox
    |> Symbol.withBody [
        Circle.create center radius |> Element.createWithStyle fillStyle
    ]
    |> Element.createWithName "icon"

// Place the symbol at multiple positions via Use
let position1 = Point.ofInts (10, 10)
let position2 = Point.ofInts (120, 10)
let use1 = Use.create iconSymbol position1 |> Element.create
let use2 = Use.create iconSymbol position2 |> Element.create

let definitions = SvgDefinitions.create |> SvgDefinitions.addElement iconSymbol

[ use1; use2 ]
|> Svg.ofElementsWithDefinitions definitions
|> Svg.toString
|> printf "%s"
```

### Output

```html
<svg><defs><symbol id="icon" viewBox="0 0 100 100"><circle fill="blue" r="40" cx="50" cy="50"/></symbol></defs><use href="#icon" x="10" y="10"/><use href="#icon" x="120" y="10"/></svg>
```

## Pipeline

`ViewBox.create` → `Symbol.create` → `Symbol.withBody` → `Element.createWithName` → `SvgDefinitions.addElement` → `Use.create` → [Svg](Svg)

See also: [ViewBox](ViewBox), [Use](Use), [PreserveAspectRatio](PreserveAspectRatio), [SvgDefinitions](SvgDefinitions)
