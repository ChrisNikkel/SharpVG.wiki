# Style

## Definition

```F#
type Style =
    {
        Fill : Color option;
        Stroke : Color option;
        StrokeWidth : Length option;
        Opacity: float option;
        Name: string option;
    }
```

## Description

`Style` is used to decorate SVG elements with colors and pen sizes.  It uses [Color](color) and [Length](Length) to describe its attributes.  Naming styles enables them to be reused and reduces the overall size of the resulting SVG.  

## Constants

| Constant | Type | Description |
| --- | --- | --- |
| `Style.empty` | Style | a style with no attributes that can be used as a base for the `Style.with` functions |

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Style.withName` | `Style -> Style` | adds a name to a style |
| `Style.withFill` | `Color -> Style -> Style` | adds a fill attribute to a style |
| `Style.withStroke` | `Color -> Style -> Style` | adds a stroke color attribute to a style |
| `Style.withStrokeWidth` | `Length -> Style -> Style` | adds a stroke width attribute to a style |
| `Style.withOpacity` | `float -> Style -> Style` | adds a opacity attribute to a style |
| `Style.create` | `Color -> Color -> Length -> float -> Style` | creates a new style with a fill, stroke, stroke width, and opacity |
| `Style.createNamed` | `Color -> Color -> Length -> float name -> Style` | creates a new style with values for all attributes and a name |

## Usage

### Example
```F#
let area1 = Area.ofInts (20, 30)
let area2 = Area.ofFloats (25.0, 10.4)
let point1, point2 = Point.ofInts (10, 10), Point.ofInts(20, 25)
let area3 = Area.fromPoints point1 point2

printfn "area1 = %A" <| Area.toString area1
printfn "area2 = %A" <| Area.toString area2
printfn "area3 = %A" <| Area.toString area3
```

### Output
```
area1 = "20,30"
area2 = "25,10.4"
area3 = "10,15"
```