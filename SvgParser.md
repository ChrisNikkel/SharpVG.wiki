# SvgParser

## Definition

```F#
type ParseMode =
    | Lenient   // unknown elements preserved as raw passthrough (default)
    | Strict    // unknown elements also emit a ParseWarning

type ParseWarning =
    {
        Message: string
        ElementName: string option
    }

type ParseError =
    {
        Message: string
        ElementName: string option
    }

type ParseResult<'T> =
    {
        Value: 'T
        Warnings: ParseWarning list
    }
```

## Description

`SvgParser` loads SVG content into the SharpVG model. It supports SVG strings, files, streams, gzip-compressed SVGZ files, and SVG elements embedded in HTML pages. The result is a typed `Svg` value that can be inspected, mutated with `Svg.*` helpers, and re-rendered.

Recognized elements — `circle`, `ellipse`, `rect`, `line`, `path`, `polygon`, `polyline`, `text`, `image`, `g`, `use`, `a`, `linearGradient`, `radialGradient`, `clipPath`, `mask`, `pattern`, `marker`, `filter`, `symbol` — are parsed into their native SharpVG types. Unrecognized elements are preserved as [RawElement](RawElement) values so the document round-trips without data loss.

CSS `<style>` blocks are parsed and applied to matching elements. Class selectors (`.foo`) and element-type selectors (`circle`, `rect`, …) are supported. Inline `style` attributes take precedence over stylesheet rules.

Each entry point returns a `Result` so parse errors are explicit. Non-fatal issues (unrecognized elements in `Strict` mode) appear in `ParseResult.Warnings`.

## Functions

### Parsing

| Function | Signature | Description |
| --- | --- | --- |
| `SvgParser.ofString` | `string -> Result<ParseResult<Svg>, ParseError>` | parse SVG from a string (Lenient mode) |
| `SvgParser.ofStringWith` | `ParseMode -> string -> Result<ParseResult<Svg>, ParseError>` | parse SVG from a string with explicit mode |
| `SvgParser.ofFile` | `string -> Result<ParseResult<Svg>, ParseError>` | parse SVG from a file path (Lenient) |
| `SvgParser.ofFileWith` | `ParseMode -> string -> Result<ParseResult<Svg>, ParseError>` | parse SVG from a file with explicit mode |
| `SvgParser.ofStream` | `Stream -> Result<ParseResult<Svg>, ParseError>` | parse SVG from a stream (Lenient) |
| `SvgParser.ofStreamWith` | `ParseMode -> Stream -> Result<ParseResult<Svg>, ParseError>` | parse SVG from a stream with explicit mode |
| `SvgParser.ofGzipStream` | `Stream -> Result<ParseResult<Svg>, ParseError>` | parse SVGZ (gzip-compressed) from a stream (Lenient) |
| `SvgParser.ofGzipStreamWith` | `ParseMode -> Stream -> Result<ParseResult<Svg>, ParseError>` | parse SVGZ from a stream with explicit mode |
| `SvgParser.ofGzipStreamWithLimit` | `ParseMode -> int64 -> Stream -> Result<ParseResult<Svg>, ParseError>` | parse SVGZ with a custom decompressed size limit (default limit is `SvgParser.defaultMaxDecompressedBytes`, 64 MiB) |
| `SvgParser.ofGzipFile` | `string -> Result<ParseResult<Svg>, ParseError>` | parse SVGZ from a file path (Lenient) |
| `SvgParser.ofGzipFileWith` | `ParseMode -> string -> Result<ParseResult<Svg>, ParseError>` | parse SVGZ from a file with explicit mode |
| `SvgParser.ofHtmlString` | `string -> Result<ParseResult<Svg>, ParseError> list` | extract and parse all SVGs embedded in an HTML string (Lenient) |
| `SvgParser.ofHtmlStringWith` | `ParseMode -> string -> Result<ParseResult<Svg>, ParseError> list` | extract and parse SVGs from HTML with explicit mode |
| `SvgParser.ofHtmlFile` | `string -> Result<ParseResult<Svg>, ParseError> list` | extract and parse all SVGs embedded in an HTML file (Lenient) |
| `SvgParser.ofHtmlFileWith` | `ParseMode -> string -> Result<ParseResult<Svg>, ParseError> list` | extract and parse SVGs from an HTML file with explicit mode |

### Post-parse

| Function | Signature | Description |
| --- | --- | --- |
| `SvgParser.stripUnknown` | `Svg -> Svg` | remove all raw/unknown elements from the parsed SVG |
| `SvgParser.sanitize` | `Svg -> Result<Svg, ParseError>` | remove script and other active content (see [Sanitize untrusted SVG](#sanitize-untrusted-svg)) |
| `SvgParser.sanitizeString` | `string -> Result<string, ParseError>` | sanitize SVG markup without building the model |

## Usage

### Parse from a string

```F#
open SharpVG

let svgString = """<svg width="200" height="100"><circle r="40" cx="50" cy="50"/></svg>"""

match SvgParser.ofString svgString with
| Error e -> printfn "Parse error: %s" e.Message
| Ok result ->
    let svg = result.Value
    svg |> Svg.toString |> printf "%s"
```

### Parse from a file

```F#
match SvgParser.ofFile "diagram.svg" with
| Error e -> printfn "Error: %s" e.Message
| Ok result ->
    result.Value |> Svg.toString |> printf "%s"
```

### Parse SVGZ

```F#
match SvgParser.ofGzipFile "diagram.svgz" with
| Error e -> printfn "Error: %s" e.Message
| Ok result ->
    result.Value |> Svg.toString |> printf "%s"
```

### Extract SVGs from an HTML page

```F#
let html = System.IO.File.ReadAllText "page.html"

SvgParser.ofHtmlString html
|> List.iteri (fun i result ->
    match result with
    | Error e -> printfn "SVG %d error: %s" i e.Message
    | Ok r -> r.Value |> Svg.toString |> printfn "SVG %d: %s" i)
```

### Strict mode — surface warnings for unknown elements

```F#
match SvgParser.ofStringWith Strict svgString with
| Error e -> printfn "Parse error: %s" e.Message
| Ok result ->
    for warning in result.Warnings do
        printfn "Warning: %s" warning.Message
    result.Value |> Svg.toString |> printf "%s"
```

### Strip unrecognized elements

```F#
match SvgParser.ofString svgString with
| Error e -> printfn "Error: %s" e.Message
| Ok result ->
    let cleanSvg = result.Value |> SvgParser.stripUnknown
    cleanSvg |> Svg.toString |> printf "%s"
```

### Sanitize untrusted SVG

The parser does not sanitize. It keeps `<script>`, `<foreignObject>` and `javascript:` links so a parsed file round-trips faithfully, and `stripUnknown` does not remove dangerous links. Before you serve an SVG that a user uploaded, run it through `SvgParser.sanitize` (or `SvgParser.sanitizeString` if you only need the markup).

Sanitizing removes:

- elements outside a safe allowlist, such as `script`, `foreignObject`, `iframe` and any unknown element
- event-handler attributes (`onload`, `onclick`, ...)
- `href` values that are not safe: `javascript:`, `vbscript:` and `data:` links (raster `data:image/*` is kept on `image`), and any reference from `use`, `textPath`, gradients, patterns or filters that is not a same-document `#id`
- animations that target `href`, `style` or an event handler
- CSS containing `@import`, `expression(`, `javascript:` and similar

```F#
let uploaded = "<svg xmlns=\"http://www.w3.org/2000/svg\" onload=\"alert(1)\"><script>alert(2)</script><circle cx=\"50\" cy=\"50\" r=\"30\"/></svg>"

match SvgParser.ofString uploaded |> Result.bind (fun result -> SvgParser.sanitize result.Value) with
| Error e -> printfn "Error: %s" e.Message
| Ok safeSvg -> safeSvg |> Svg.toString |> printf "%s"
```

### Input limits

The parser rejects documents nested deeper than `SvgParser.maxDepth` (256) and never processes DTDs or external entities. SVGZ input is capped at `SvgParser.defaultMaxDecompressedBytes` (64 MiB). `ofString`, `ofFile` and `ofStream` read the whole input into memory with no size cap, so check the size of untrusted input before you parse it.

### Parse then mutate

```F#
match SvgParser.ofFile "icon.svg" with
| Error e -> printfn "Error: %s" e.Message
| Ok result ->
    let fillColor = Color.ofName Colors.Red
    let fillPen = Pen.createFill fillColor
    let style = Style.createWithFill fillColor

    let modified =
        result.Value
        |> Svg.mapElements (fun element ->
            element |> Element.withStyle style)

    modified |> Svg.toString |> printf "%s"
```

### Parse from a stream

```F#
use stream = System.IO.File.OpenRead "diagram.svg"

match SvgParser.ofStream stream with
| Error e -> printfn "Error: %s" e.Message
| Ok result ->
    result.Value |> Svg.toString |> printf "%s"
```

## Recognized elements

| SVG element | SharpVG type |
| --- | --- |
| `<circle>` | [Circle](Circle) |
| `<ellipse>` | [Ellipse](Ellipse) |
| `<rect>` | [Rect](Rect) |
| `<line>` | [Line](Line) |
| `<path>` | [Path](Path) |
| `<polygon>` | [Polygon](Polygon) |
| `<polyline>` | [Polyline](Polyline) |
| `<text>` | [Text](Text) |
| `<image>` | [Image](Image) |
| `<g>` | [Group](Group) |
| `<use>` | [Use](Use) |
| `<a>` | [Anchor](Anchor) |
| `<linearGradient>` | [Gradient](Gradient) |
| `<radialGradient>` | [Gradient](Gradient) |
| `<clipPath>` | [ClipPath](ClipPath) |
| `<mask>` | [Mask](Mask) |
| `<pattern>` | [Pattern](Pattern) |
| `<marker>` | [Marker](Marker) |
| `<filter>` | [Filter](Filter) |
| `<symbol>` | [Symbol](Symbol) |
| anything else | [RawElement](RawElement) |

## Pipeline

`SvgParser.ofString` / `ofFile` / `ofStream` / `ofGzipFile` / `ofHtmlString` → `Result<ParseResult<Svg>, ParseError>` → `SvgParser.stripUnknown` (optional) → `Svg.*` mutation helpers → `Svg.toString`

See also: [Svg](Svg), [RawElement](RawElement), [Element](Element)
