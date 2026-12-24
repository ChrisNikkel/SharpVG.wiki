# Graphic

## Definition

```F#
type Graphic =
    | Path of Path
    | Polygon of Polygon
    | Polyline of Polyline
    | Image of Image
    | Circle of Circle
    | Ellipse of Ellipse
    | Line of Line
    | Rect of Rect
    | Text of Text
    | Use of Use
```

## Description

`Graphic` is a discriminated union that wraps every concrete shape type so they can be stored together in a heterogeneous collection. Because F# lists and sequences are homogeneous, you cannot mix a `Circle` and a `Rect` in one list without a common type — `Graphic` is that type.

`Graphic.toElement` converts any case to an `Element`, which is the form accepted by `Svg`, `Group`, and other composition helpers.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Graphic.ofPath` | `Path -> Graphic` | wrap a [Path](Path) |
| `Graphic.ofPolygon` | `Polygon -> Graphic` | wrap a [Polygon](Polygon) |
| `Graphic.ofPolyline` | `Polyline -> Graphic` | wrap a [Polyline](Polyline) |
| `Graphic.ofImage` | `Image -> Graphic` | wrap an [Image](Image) |
| `Graphic.ofCircle` | `Circle -> Graphic` | wrap a [Circle](Circle) |
| `Graphic.ofEllipse` | `Ellipse -> Graphic` | wrap an [Ellipse](Ellipse) |
| `Graphic.ofLine` | `Line -> Graphic` | wrap a [Line](Line) |
| `Graphic.ofRect` | `Rect -> Graphic` | wrap a [Rect](Rect) |
| `Graphic.ofText` | `Text -> Graphic` | wrap a [Text](Text) |
| `Graphic.ofUse` | `Use -> Graphic` | wrap a [Use](Use) |
| `Graphic.toElement` | `Graphic -> Element` | convert to an [Element](Element) for rendering |

## Usage

### Heterogeneous shape list

```F#
open SharpVG

let center = Point.ofInts (50, 50)
let radius = Length.ofInt 30
let position = Point.ofInts (10, 10)
let area = Area.ofInts (80, 60)

let shapes : Graphic list =
    [ Graphic.ofCircle (Circle.create center radius)
      Graphic.ofRect (Rect.create position area) ]

let elements = shapes |> List.map Graphic.toElement

elements
|> Svg.ofElements
|> Svg.toString
|> printf "%s"
```

### With style

```F#
let strokeColor = Color.ofName Colors.Black
let fillColor = Color.ofName Colors.Red
let penWidth = Length.ofInt 2
let strokePen = Pen.create strokeColor penWidth
let style = Style.create strokePen fillColor

let styledElements =
    shapes
    |> List.map (Graphic.toElement >> Element.withStyle style)
```

## Pipeline

`Shape.create` → `Graphic.of*` → `Graphic.toElement` → [Svg](Svg) or [Group](Group)

See also: [Element](Element), [Group](Group), [Svg](Svg)
