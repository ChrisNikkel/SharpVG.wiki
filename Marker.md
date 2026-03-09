# Marker

## Definition

```F#
type MarkerUnits =
    | StrokeWidthUnits
    | UserSpaceOnUseUnits

type MarkerOrient =
    | AutoOrient
    | AngleOrient of float

type Marker =
    {
        Id: ElementId
        ViewBox: ViewBox option
        RefPoint: Point option
        Size: Area option
        Units: MarkerUnits option
        Orient: MarkerOrient option
        Body: Body
    }
```

## Description

A `Marker` defines a graphic (arrowhead, dot, etc.) that is placed at the start, middle, or end of a path or line. Markers must be defined in a `<defs>` block (via `SvgDefinitions.addMarker`) and referenced from a style using `Style.withMarkerStart`, `Style.withMarkerMid`, or `Style.withMarkerEnd`.

- `MarkerUnits`: `StrokeWidthUnits` (default — marker size scales with stroke width) or `UserSpaceOnUseUnits` (absolute coordinates).
- `MarkerOrient`: `AutoOrient` rotates the marker to follow the path direction; `AngleOrient f` uses a fixed angle.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Marker.create` | `ElementId -> Marker` | create an empty marker with the given id |
| `Marker.withViewBox` | `ViewBox -> Marker -> Marker` | set the viewBox for the marker's coordinate system |
| `Marker.withRefPoint` | `Point -> Marker -> Marker` | set the reference point (the anchor that aligns with the path endpoint) |
| `Marker.withSize` | `Area -> Marker -> Marker` | set the rendered width and height of the marker |
| `Marker.withUnits` | `MarkerUnits -> Marker -> Marker` | set the marker units |
| `Marker.withOrient` | `MarkerOrient -> Marker -> Marker` | set the orientation |
| `Marker.addElement` | `Element -> Marker -> Marker` | add one element to the marker shape |
| `Marker.addElements` | `seq<Element> -> Marker -> Marker` | add multiple elements to the marker shape |

## Usage

### Arrowhead at the end of a line

```F#
open SharpVG

// Build the arrowhead shape (a filled triangle polygon)
let arrowShape =
    Polygon.ofList [ Point.ofInts (0, 0); Point.ofInts (10, 5); Point.ofInts (0, 10) ]
    |> Element.createWithStyle (Style.createWithFill (Color.ofName Colors.Black))

let arrowMarker =
    Marker.create "arrow"
    |> Marker.withSize (Area.ofInts (10, 10))
    |> Marker.withRefPoint (Point.ofInts (10, 5))
    |> Marker.withOrient AutoOrient
    |> Marker.addElement arrowShape

let lineStyle =
    Style.createWithStroke (Color.ofName Colors.Black)
    |> Style.withStrokeWidth (Length.ofInt 2)
    |> Style.withMarkerEnd "arrow"

let line =
    Line.create (Point.ofInts (20, 50)) (Point.ofInts (180, 50))
    |> Element.createWithStyle lineStyle

let definitions = SvgDefinitions.create |> SvgDefinitions.addMarker arrowMarker

[ line ]
|> Svg.ofList
|> Svg.withDefinitions definitions
|> Svg.toString
|> printf "%s"
```

## Pipeline

Shape → `Element.create` → `Marker.create` → `Marker.addElement` → `SvgDefinitions.addMarker` → `Style.withMarkerEnd "id"` → [Style](Style)
