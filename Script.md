# Script

## Description

`Script` embeds ECMAScript (JavaScript) directly inside an SVG document as a `<script>` element using a CDATA section. This allows SVG elements to respond to events or be manipulated programmatically.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Script.toString` | `string -> string` | wrap a script string in a `<script type="application/ecmascript"><![CDATA[...]]></script>` block |

## Usage

```F#
open SharpVG

let script = Script.toString "document.getElementById('myCircle').setAttribute('fill', 'red');"

let center = Point.ofInts (50, 50)
let radius = Length.ofInt 40
let circle =
    Circle.create center radius
    |> Element.createWithName "myCircle"

let svg =
    circle
    |> Svg.ofElement
    |> Svg.toString

printf "%s%s" svg script
```

### Output

```html
<svg>...</svg><script type="application/ecmascript"><![CDATA[document.getElementById('myCircle').setAttribute('fill', 'red');]]></script>
```

> **Note:** `Script.toString` returns a raw string — append it to or embed it in the SVG string as needed for your output format.
