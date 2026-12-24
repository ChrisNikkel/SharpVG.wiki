# Filter

## Definition

```F#
type FilterUnits =
    | UserSpaceOnUse
    | ObjectBoundingBox

type Filter =
    {
        Id: ElementId option
        Location: Point option
        Area: Area option
        FilterUnits: FilterUnits option
        PrimitiveUnits: FilterUnits option
        FilterEffects: FilterEffect list
    }
```

## Description

`Filter` is the container for one or more [FilterEffect](FilterEffect) primitives. It renders as a `<filter>` element and must be added to a `<defs>` block via `SvgDefinitions.addFilter`, then referenced from a style using `Style.withFilter "id"`.

**`FilterUnits`** sets the coordinate space for the filter region (`x`, `y`, `width`, `height`):
- `ObjectBoundingBox` (default) — coordinates are fractions of the element's bounding box.
- `UserSpaceOnUse` — absolute SVG user-unit coordinates.

**`PrimitiveUnits`** sets the coordinate space for filter primitive attributes (lengths, positions):
- `UserSpaceOnUse` (default).
- `ObjectBoundingBox` — fractions of the bounding box.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Filter.empty` | `Filter` | an empty filter with no effects |
| `Filter.create` | `FilterEffect -> Filter` | create a filter wrapping a single effect |
| `Filter.createWithLocation` | `FilterEffect -> Point option -> Filter` | create a filter at a specific location |
| `Filter.createWithFilterUnits` | `FilterEffect -> FilterUnits option -> Filter` | create a filter with explicit filter units |
| `Filter.createWithPrimitiveUnits` | `FilterEffect -> FilterUnits option -> Filter` | create a filter with explicit primitive units |
| `Filter.withId` | `string -> Filter -> Filter` | set the filter id referenced by `Style.withFilter` |
| `Filter.withLocation` | `Filter -> Point option -> Filter` | set the filter region position |
| `Filter.withFilterUnits` | `Filter -> FilterUnits option -> Filter` | set the filter coordinate space |
| `Filter.withPrimitiveUnits` | `Filter -> FilterUnits option -> Filter` | set the primitive coordinate space |
| `Filter.withFilterEffect` | `Filter -> FilterEffect -> Filter` | replace all effects with a single effect |
| `Filter.withFilterEffects` | `Filter -> FilterEffect list -> Filter` | replace all effects |
| `Filter.addFilterEffect` | `FilterEffect -> Filter -> Filter` | append a filter effect |
| `Filter.toString` | `Filter -> string` | convert to a `<filter>` string |

## Usage

### Gaussian blur

```F#
open SharpVG

let blur = FilterEffect.createGaussianBlur 4.0
let filter = Filter.create blur |> Filter.withId "myBlur"

let definitions = SvgDefinitions.create |> SvgDefinitions.addFilter filter

let style = Style.createWithFill (Color.ofName Colors.Blue) |> Style.withFilter "myBlur"
let position = Point.ofInts (20, 20)
let area = Area.ofInts (200, 100)
let rect = Rect.create position area |> Element.createWithStyle style

[ rect ]
|> Svg.ofElementsWithDefinitions definitions
|> Svg.toString
|> printf "%s"
```

### Drop shadow (chained effects)

```F#
let blur = FilterEffect.createGaussianBlur 3.0 |> FilterEffect.withName "blur"
let offset = FilterEffect.createOffsetWithInput (Point.ofInts (4, 4)) (NamedFilterEffect blur)
let shadow = FilterEffect.withName offset "shadow"
let merge = FilterEffect.createMerge [ NamedFilterEffect shadow; SourceGraphic ]

let filter =
    Filter.create blur
    |> Filter.addFilterEffect shadow
    |> Filter.addFilterEffect merge
    |> Filter.withId "dropShadow"
```

## Pipeline

`FilterEffect.create*` → (optional `FilterEffect.withName` for chaining) → `Filter.create` → `Filter.withId` → `SvgDefinitions.addFilter` → `Style.withFilter "id"` → [Style](Style)

See also: [FilterEffect](FilterEffect), [SvgDefinitions](SvgDefinitions)
