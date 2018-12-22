# Color

## Definition

```F#
type Element = {
        Id: string option
        Classes: seq<string>
        BaseTag: Tag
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
| `Element.create` | `^T: (static member ToTag: ^T -> Tag)> -> Element` | creates an element from anything that implements ToTag |
| `Element.withStyle` | `Style -> Element -> Element` | adds a style to an element |
| `Element.withTransform` | `Transform -> Element -> Element` | adds a [Transform](Transform) to an element |
| `Element.withAnimation` | `Animation -> Element -> Element` | adds a [Animation](Animation) to an element |
| `Element.withAnimations` | `seq<Animation> -> Element -> Element` | adds a sequence of animations to an element |
| `Element.addAnimation` | `Animation -> Element -> Element` | adds another [Animation](Animation) to the animations of an element |
| `Element.withId` | `string -> Element -> Element` | adds an id to an element |
| `Element.withClass` | `string -> Element -> Element` | adds a class to an element |
| `Element.withClasses` | `seq<string> -> Element -> Element` | adds a sequence of classes to an element  |
| `Element.addClass` | `string -> Element -> Element` | adds another class to the classes of an element |
| `Element.toString` | `Element -> string` | convert an element to a string |
| `Element.setTo` | `Timing -> Element -> Element` | creates an element with an animation to the element specified (see [Animation](Animation) for detailed information) |

## Usage

### Example
```F#
let center = Point.ofInts (60, 60)
let radius = Length.ofInt 50
let style = Style.createNamed color color Length.one 1.0 "Simple"

Circle.create center radius
  |> Element.create
  |> Element.withStyle style
  |> Element.toString
  |> printf "%A"
```

### Output
```
"<circle class="Simple" r="50" cx="60" cy="60"/>"
```