# Element

## Definition

```F#
type Element = {
    Name: ElementId option
    Classes: seq<string>
    BaseTag: Tag
    Style: Style option
    Href: string option
    Transforms: seq<Transform>
    Animations: seq<Animation>
}
```

## Description

An **Element** is the renderable wrapper for a shape or a [Group](Group). It carries the underlying tag (from the shape or group), plus optional style, id, transforms, and animations. All basic shapes need to be wrapped in an Element before being added via the [Svg](Svg) module.

## Composition

```mermaid
flowchart TB
    subgraph ElementContent[Element]
        BaseTag[BaseTag from Shape or Group]
        Style[Style optional]
        Name[Name optional]
        Transforms[Transforms optional]
        Animations[Animations optional]
        Href[Href optional]
    end
```

- **BaseTag**: The shape or group provides this via `ToTag` (e.g. circle → `<circle ...>`, group → `<g ...>`).
- **Style**, **Name**, **Transforms**, **Animations**, **Href**: Optional; add with the `with*` functions.

## What can become an Element

Any type that has a static `ToTag` member can be passed to `Element.create` or `Element.createWithStyle`:

- All shapes: [Circle](Circle), [Rect](Rect), [Line](Line), [Ellipse](Ellipse), [Polygon](Polygon), [Polyline](Polyline), [Path](Path), [Text](Text), [Image](Image)
- **Group** — so `group |> Element.create` yields an element whose tag is `<g>...</g>`

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Element.create` | `^T: (static member ToTag: ^T -> Tag) -> Element` | creates an element from anything that implements ToTag |
| `Element.createWithStyle` | `Style -> ^T -> Element` | creates an element with a [Style](Style) |
| `Element.withStyle` | `Style -> Element -> Element` | set or replace the element's style |
| `Element.withName` | `string -> Element -> Element` | set the element's id (for `href="#id"` and animations targeting it) |
| `Element.withHref` | `string -> Element -> Element` | set href (e.g. `#"targetId"` for an animation element that targets another) |
| `Element.withTransform` | `Transform -> Element -> Element` | set a single [Transform](Transform) |
| `Element.withTransforms` | `seq<Transform> -> Element -> Element` | set transform(s) |
| `Element.withAnimation` | `Animation -> Element -> Element` | add one [Animation](Animation) |
| `Element.withAnimations` | `seq<Animation> -> Element -> Element` | add multiple animations |
| `Element.addAnimation` | `Animation -> Element -> Element` | add another [Animation](Animation) to the element |
| `Element.withClass` | `string -> Element -> Element` | add a class to the element |
| `Element.withClasses` | `seq<string> -> Element -> Element` | add classes to the element |
| `Element.addClass` | `string -> Element -> Element` | add another class |
| `Element.toString` | `Element -> string` | convert an element to a string |
| `Element.setTo` | `Timing -> Element -> Element` | creates an element with an animation to the element specified (see [Animation](Animation)) |

## Modifiers

- **withStyle** — set or replace the element's style.
- **withName** — set the element's id (for `href="#id"` and animations targeting it).
- **withTransform** / **withTransforms** — set transform(s).
- **withAnimation** / **withAnimations** — add animation(s).
- **withHref** — set `href` (e.g. `#"targetId"` for an animation element that targets another).

## Usage

### Example: basic element with style

```F#
let center = Point.ofInts (60, 60)
let radius = Length.ofInt 50
let style = Style.createNamed color color Length.one 1.0 1.0 "Simple"

Circle.create center radius
  |> Element.createWithStyle style
  |> printf "%O"
```

### Output

```
"<circle class="Simple" r="50" cx="60" cy="60"/>"
```

### Example: named circle with transform and animation

```F#
let center = Point.ofInts (25, 25)
let radius = Length.ofInt 20
let translateX = Length.ofInt 10
let circle = Circle.create center radius
    |> Element.create
    |> Element.withName "myCircle"
    |> Element.withTransform (Transform.createTranslate translateX)
    |> Element.withAnimation someAnimation
```

### From element to output

Use [Svg](Svg): `element |> Svg.ofElement |> Svg.toHtml "Title"` to get an HTML document containing the SVG, or `element |> Svg.ofElement |> Svg.toString` for the SVG string only.
