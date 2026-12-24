# RawElement

## Definition

```F#
type RawElement =
    {
        TagName: string
        Attributes: Attribute list
        Children: RawContent list
    }
and RawContent =
    | RawChild of RawElement
    | RawText of string
```

## Description

`RawElement` is a generic XML/SVG node that SharpVG uses as a passthrough container for SVG elements it does not model natively. When `SvgParser` encounters an unrecognized element it wraps the node as a `RawElement` so the document round-trips faithfully without losing content.

`RawElement.create` throws `ArgumentException` if the tag name contains whitespace or markup characters, and `RawText` content is escaped on output.

You can inspect or construct raw elements directly, but the primary use is through the `Element` API — `Element.isRaw`, `Element.rawContent`, and `Element.ofRaw` bridge between the typed and raw worlds.

`RawElement.toString` produces valid SVG/XML output: self-closing when there is no body, and properly nested otherwise.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `RawElement.create` | `string -> Attribute list -> RawContent list -> RawElement` | create a raw element with a tag name, attributes, and children |
| `RawElement.toString` | `RawElement -> string` | render to an SVG/XML string |

### Element helpers for raw content

| Function | Signature | Description |
| --- | --- | --- |
| `Element.isRaw` | `Element -> bool` | true if the element wraps a `RawElement` |
| `Element.rawContent` | `Element -> RawElement option` | extract the underlying `RawElement`, if any |
| `Element.ofRaw` | `RawElement -> Element` | wrap a `RawElement` in an `Element` |

## Usage

### Inspecting unknown elements after parsing

```F#
open SharpVG

let svgString = """<svg><foreignObject width="100" height="50"><p>Hello</p></foreignObject></svg>"""

match SvgParser.ofString svgString with
| Error e -> printfn "Parse error: %s" e.Message
| Ok result ->
    result.Value
    |> Svg.findAll Element.isRaw
    |> List.iter (fun element ->
        match Element.rawContent element with
        | Some raw -> printfn "Unknown element: <%s>" raw.TagName
        | None -> ())
```

### Constructing a raw element

```F#
let attribute = Attribute.createCSS "width" "100"
let raw = RawElement.create "foreignObject" [ attribute ] []
let element = Element.ofRaw raw
```

### Stripping unknown elements

```F#
match SvgParser.ofString svgString with
| Error e -> printfn "Parse error: %s" e.Message
| Ok result ->
    let cleanSvg = result.Value |> SvgParser.stripUnknown
    cleanSvg |> Svg.toString |> printf "%s"
```

## Pipeline

`SvgParser.ofString` → `Svg.findAll Element.isRaw` → `Element.rawContent` → inspect or `SvgParser.stripUnknown`

See also: [SvgParser](SvgParser), [Element](Element)
