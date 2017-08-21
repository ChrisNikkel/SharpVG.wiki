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

`Element` is the container that holds a SVG tag along with its properties such as the [Style](Style), [Transform](Transform), and [Animation](Animation).  All basic elements need to be boxed in an Element before being add to via (Svg)[Svg] module.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Element.create` | `BaseElement -> Element` | creates an element from a base element |
| `Element.withStyle` | `Style -> Element -> Element` | adds a style to an element |
| `Element.withTransform` | `Transform -> Element -> Element` | adds a [Transform](Transform) to an element |
| `Element.withAnimation` | `Animation -> Element -> Element` | adds a [Animation](Animation) to an element |
| `Element.withAnimations` | `seq<Animation> -> Element -> Element` | adds a sequence of animations to an element |
| `Element.addAnimation` | `Animation -> Element -> Element` | adds another [Animation](Animation) to the animations of an element |
| `Element.withId` | `string -> Element -> Element` | adds an id to an element |
| `Element.withClass` | `string -> Element -> Element` | adds a class to an element |
| `Element.withClasses` | `seq<string> -> Element -> Element` | adds a sequence of classes to an element  |
| `Element.addClass` | `string -> Element -> Element` | adds another class to the classes of an element |
| `Element.ofLine` | `Line -> Element` | creates an element from a [Line](Line) |
| `Element.ofText` | `Text -> Element` | creates an element from a [Text](Text) |
| `Element.ofImage` | `Image -> Element` | creates an element from an [Image](Image) |
| `Element.ofCircle` | `Circle -> Element` | creates an element from a [Circle](Circle) |
| `Element.ofEllipse` | `Ellipse -> Element` | creates an element from an [Ellipse](Ellipse) |
| `Element.ofRect` | `Rect -> Element` | creates an element from a [Rect](Rect) |
| `Element.ofPolygon` | `Polygon -> Element` | creates an element from a [Polygon](Polygon) |
| `Element.ofPolyline` | `Polyline -> Element` | creates an element from a [Polyline](Polyline) |
| `Element.ofPath` | `Path -> Element` | creates an element from a [Path](Path) |
| `Element.ofAnimation` | `Animation -> Element` | creates an element from an [Animation](Animation) |
| `Element.toString` | `Element -> string` | convert an element to a string |
| `Element.setTo` | `Timing -> Element -> Element` | creates an element with an animation to the element specified (see [Animation](Animation) for detailed information) |

## Usage

### Example
```F#
let center = Point.ofInts (60, 60)
let radius = Length.ofInt 50
let style = Style.createNamed color color Length.one 1.0 "Simple"

Circle.create center radius
  |> Element.ofCircle
  |> Element.withStyle style
  |> Element.toString
  |> printf "%A"
```

### Output
```
"<circle class="Simple" r="50" cx="60" cy="60"/>"
```