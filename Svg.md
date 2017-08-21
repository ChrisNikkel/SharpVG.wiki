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
| `Svg.ofSeq` | `seq<Element> -> Svg` | create a Svg from a sequence of elements |
| `Svg.ofList` | `list<Element> -> Svg` | create a Svg from a list of elements |
| `Svg.ofArray` | `array<Element> -> Svg` | create a Svg from an array of elements |
| `Svg.ofElement` | `Element -> Svg` | create a Svg from an [Element](Element) |
| `Svg.ofGroup` | `Group -> Svg` | create a Svg from a [Group](Group) |
| `Svg.ofPlot` | `Plot -> Svg` | create a Svg from a [Plot](Plot) |
| `Svg.withSize` | `Area -> Svg -> Svg` | add a size to a Svg |
| `Svg.withViewbox` | `Point -> Area -> Svg -> Svg` | add an offset and size to a Svg |
| `Svg.toString` | `Svg -> string` | convert a Svg to a string |
| `Svg.toHtml` | `Svg -> string -> string` | convert a Svg to a html document |

## Usage

### Example
```F#
```

### Output
```
```