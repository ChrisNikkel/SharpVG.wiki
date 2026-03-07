# Group

## Definition

```F#
type Group = {
    Name: ElementId option
    Body: Body
    Transforms: seq<Transform>
}
and GroupElement =
    | Group of Group
    | Element of Element
and Body =
    seq<GroupElement>
```

## Description

`Group` is used to create a [SVG group](https://www.w3.org/TR/SVG/struct.html#Groups). Groups collect multiple elements (and nested groups) so you can apply a single transform, name, or style set to them. The `<g>` element is used in the output.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Group.empty` | `Group` | an empty group |
| `Group.ofSeq` | `seq<Element> -> Group` | create a group from a sequence of elements |
| `Group.ofList` | `list<Element> -> Group` | create a group from a list of elements |
| `Group.ofArray` | `array<Element> -> Group` | create a group from an array of elements |
| `Group.withBody` | `Body -> Group -> Group` | replace the group body |
| `Group.withTransform` | `Transform -> Group -> Group` | set a single [Transform](Transform) on the group |
| `Group.withTransforms` | `seq<Transform> -> Group -> Group` | set transform(s) on the group |
| `Group.addTransform` | `Transform -> Group -> Group` | add a [Transform](Transform) to the group |
| `Group.withName` | `string -> Group -> Group` | set the group's id |
| `Group.addElement` | `Element -> Group -> Group` | add an [Element](Element) to the group |
| `Group.addElements` | `seq<Element> -> Group -> Group` | add elements to the group |
| `Group.asCartesian` | `Length -> Length -> Group -> Group` | flip the y-axis and apply a translation for cartesian (math) coordinates |
| `Group.toStyleSet` | `Group -> Set<Style>` | collect all styles used by elements (and nested groups) in the group |
| `Group.toString` | `Group -> string` | convert a group to a string |

## Creating groups

```F#
open SharpVG

// Empty group
let empty = Group.empty

// From a list of elements
let center = Point.ofInts (50, 50)
let radius = Length.ofInt 20
let position = Point.ofInts (10, 10)
let area = Area.ofInts (40, 30)
let circle = Circle.create center radius |> Element.create
let rect = Rect.create position area |> Element.create
let group = Group.ofList [ circle; rect ]
// Or: Group.ofSeq (seq { circle; rect }), Group.ofArray [| circle; rect |]
```

## Cartesian coordinates

**Group.asCartesian** flips the y-axis and applies a translation so you can use cartesian (math) coordinates:

```F#
let originX = Length.ofInt 0
let originY = Length.ofInt 100
let group = Group.ofList [ circle; rect ]
    |> Group.asCartesian originX originY
```

## Styles from a group

**Group.toStyleSet** collects all styles used by elements (and nested groups) in the group. Useful for generating a `<style>` block that covers only those styles.

## Usage

### Example: named group with transform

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
let group = [ circle; rect ] |> Group.ofList |> Group.withName "myGroup"
    |> Group.withTransform transform

let groupElement = group |> Element.create
groupElement |> Element.toString
```

### Output

```html
<g id="myGroup" transform="translate(100, 50)"><circle r="20" cx="25" cy="25"/><rect width="30" height="30" x="0" y="0"/></g>
```
