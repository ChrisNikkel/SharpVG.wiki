# PreserveAspectRatio

## Definition

```F#
type AspectRatioAlign =
    | XMinYMin | XMidYMin | XMaxYMin
    | XMinYMid | XMidYMid | XMaxYMid
    | XMinYMax | XMidYMax | XMaxYMax

type AspectRatioScale =
    | Meet
    | Slice

type PreserveAspectRatio =
    | NoPreservation
    | Uniform of AspectRatioAlign * AspectRatioScale option
```

## Description

`PreserveAspectRatio` controls how an SVG's viewBox is scaled when the viewport has a different aspect ratio. It corresponds to the SVG `preserveAspectRatio` attribute, which is used on `<svg>` and `<symbol>` elements.

- **`NoPreservation`** — renders as `none`, stretching the content to fill the viewport without preserving aspect ratio.
- **`Uniform`** — scales uniformly, aligning the viewBox within the viewport according to `AspectRatioAlign`.

**`AspectRatioAlign`** controls where the scaled viewBox is placed: the X component (`XMin`, `XMid`, `XMax`) and Y component (`YMin`, `YMid`, `YMax`) determine horizontal and vertical alignment.

**`AspectRatioScale`** (optional):
- `Meet` — scale the viewBox to fit entirely within the viewport (may leave empty space). This is the SVG default.
- `Slice` — scale the viewBox to cover the entire viewport (may clip content).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `PreserveAspectRatio.create` | `AspectRatioAlign -> PreserveAspectRatio` | create a uniform aspect ratio with default (`Meet`) scaling |
| `PreserveAspectRatio.createWithScale` | `AspectRatioAlign -> AspectRatioScale -> PreserveAspectRatio` | create a uniform aspect ratio with explicit scale behavior |
| `PreserveAspectRatio.none` | `PreserveAspectRatio` | no preservation — stretches content to fill the viewport |
| `PreserveAspectRatio.toAttribute` | `PreserveAspectRatio -> Attribute` | convert to an SVG attribute (used internally by Symbol) |
| `PreserveAspectRatio.toString` | `PreserveAspectRatio -> string` | convert to its SVG string value |

## Usage

```F#
open SharpVG

// Center the viewBox and scale to fit (meet)
let par = PreserveAspectRatio.create XMidYMid

// Center and scale to fill (slice, may clip)
let parSlice = PreserveAspectRatio.createWithScale XMidYMid Slice

// No preservation — stretch to fill
let parNone = PreserveAspectRatio.none

let viewBox = ViewBox.create Point.origin (Area.ofInts (100, 100))
let symbol =
    Symbol.create viewBox
    |> Symbol.withPreserveAspectRatio par
```

### String values

| Value | Output |
| --- | --- |
| `PreserveAspectRatio.create XMidYMid` | `xMidYMid` |
| `PreserveAspectRatio.createWithScale XMidYMid Slice` | `xMidYMid slice` |
| `PreserveAspectRatio.none` | `none` |

## Pipeline

`PreserveAspectRatio.create` → `Symbol.withPreserveAspectRatio` → [Symbol](Symbol)
