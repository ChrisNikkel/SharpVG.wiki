# Color

## Definition

```F#
type BaseElement =
    | Line of Line
    | Text of Text
    | Image of Image
    | Circle of Circle
    | Ellipse of Ellipse
    | Rect of Rect
    | Polygon of seq<Point>
    | Polyline of seq<Point>
    | Path of Path
    | Animation of Animation

type Element = {
        Id: string option
        Classes: seq<string>
        Element: BaseElement
        Style: Style option
        Transform: Transform option
        Animations: seq<Animation>
    }
```

## Description

`Element` is the container that holds a SVG tag along with its properties such as the [Style](Style), [Transform](Transform), and [Animation](Animation).  All basic elements need to pass through an Element before being add to via (Svg)[Svg] module.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Element.Create` | `BaseElement -> Element` | creates an element from a base element |

## Usage

### Example
```F#
```

### Output
```
```