# Anchor

## Definition

```F#
type Anchor =
    {
        Url: string
        Elements: seq<Element>
    }
```

## Description

`Anchor` wraps one or more SVG elements in an `<a>` hyperlink tag. Clicking any element inside the anchor navigates to the given URL. The output element is `<a xlink:href="...">...</a>`.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Anchor.create` | `string -> Anchor` | create an empty anchor with the given URL |
| `Anchor.withBody` | `seq<Element> -> Anchor -> Anchor` | replace the anchor's child elements |
| `Anchor.addElement` | `Element -> Anchor -> Anchor` | add a single element to the anchor |
| `Anchor.addElements` | `seq<Element> -> Anchor -> Anchor` | add multiple elements to the anchor |
| `Anchor.toString` | `Anchor -> string` | convert the anchor to an SVG string |

## Usage

```F#
open SharpVG

let center = Point.ofInts (50, 50)
let radius = Length.ofInt 40
let style = Style.createWithFill (Color.ofName Colors.Blue)

let circle =
    Circle.create center radius
    |> Element.createWithStyle style

let anchor =
    Anchor.create "https://example.com"
    |> Anchor.addElement circle

anchor |> Anchor.toString |> printf "%s"
```

### Output

```html
<a xlink:href="https://example.com"><circle fill="blue" r="40" cx="50" cy="50"/></a>
```

## Pipeline

Shape → `Element.create` → `Anchor.addElement` → `Anchor.toString`
