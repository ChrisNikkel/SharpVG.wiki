# Svg

## Definition

```F#
type Viewbox = {
    Minimum: Point
    Size: Area
}

type Svg = {
    Body: Body
    Size: Area option
    Viewbox: Viewbox option
}
```

## Description

`Svg` is used to create a SVG snippet or HTML with embedded SVG.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Svg.ofSeq` | `seq<Element> -> Svg` | |
| `Svg.ofList` | `list<Element> -> Svg` | |
| `Svg.ofArray` | `array<Element> -> Svg` | |
| `Svg.ofElement` | `Element -> Svg` | |
| `Svg.ofGroup` | `Group -> Svg` | |
| `Svg.ofPlot` | `Plot -> Svg` | |
| `Svg.withSize` | `Area -> Svg -> Svg` | |
| `Svg.withViewbox` | `Point -> Area -> Svg -> Svg` | |
| `Svg.toString` | `Svg -> string` | |
| `Svg.toHtml` | `Svg -> string -> string` | |

## Usage

### Example
```F#
```

### Output
```
```