# Transform

## Definition

```F#
type Transform =
    | Matrix of A: Length * B: Length * C: Length * D: Length * E: Length * F: Length
    | Translate of X: Length * Y: Length option
    | Scale of X: Length * Y: Length option
    | Rotate of Angle: float * Point: ((Length * Length) option)
    | SkewX of Angle: float
    | SkewY of Angle: float
```

## Description

Transforms modify the coordinate system of an element (position, scale, rotation, skew). They can be applied to elements or groups. `Transform` is used to create a [SVG transform](https://www.w3.org/TR/SVG/coords.html#TransformAttribute).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Transform.createMatrix` | `Length * Length * Length * Length * Length * Length -> Transform` | create a matrix transform |
| `Transform.createTranslate` | `Length -> Transform` | create a translation transform |
| `Transform.createScale` | `Length -> Transform` | create a scale transform |
| `Transform.createRotate` | `float -> (Length * Length) option -> Transform` | create a rotate transform |
| `Transform.createSkewX` | `float -> Transform` | create a transform to skew the X axis |
| `Transform.createSkewY` | `float -> Transform` | create a transform to skew the Y axis |
| `Transform.withX` | `Length -> Transform -> Transform` | used with rotate to add a X attribute |
| `Transform.withY` | `Length -> Transform -> Transform` | used with rotate, scale, and translate to add a Y attribute |
| `Transform.toString` | `Transform -> string` | converts the transform to a string |

## Creating transforms

```F#
open SharpVG

let translateX = Length.ofInt 10
let translateY = Length.ofInt 20
let move = Transform.createTranslate translateX |> Transform.withY translateY

let scaleX = Length.ofFloat 2.0
let scaleY = Length.ofFloat 2.0
let scale = Transform.createScale scaleX |> Transform.withY scaleY

let pivot = Length.ofInt 50
let rotate = Transform.createRotate 90.0 pivot pivot

let skewX = Transform.createSkewX 15.0
let skewY = Transform.createSkewY 10.0
```

## Multiple transforms

Use a sequence of transforms; they are combined into one `transform` attribute (applied in order). Use **Transforms.toAttribute** to build the attribute from a sequence:

```F#
let translateX = Length.ofInt 10
let scaleAmount = Length.ofInt 2
let pivot = Length.ofInt 0
let transforms = seq {
    Transform.createTranslate translateX
    Transform.createScale scaleAmount
    Transform.createRotate 45.0 pivot pivot
}
let attr = Transforms.toAttribute transforms
```

## Usage

### Example: group with transform

```F#
let center = Point.ofInts (25, 25)
let radius = Length.ofInt 20
let position = Point.ofInts (0, 0)
let area = Area.ofInts (30, 30)
let circle = Circle.create center radius |> Element.create
let rect = Rect.create position area |> Element.create

let translateX = Length.ofInt 100
let translateY = Length.ofInt 50
let transform = Transform.createTranslate translateX |> Transform.withY translateY
let group = [ circle; rect ]
    |> Group.ofList
    |> Group.withTransform transform
    |> Element.create

group |> Element.toString
```

### Output

```html
<g transform="translate(100, 50)"><circle r="20" cx="25" cy="25"/><rect width="30" height="30" x="0" y="0"/></g>
```