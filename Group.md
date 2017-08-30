# Group

## Definition

```F#

type Group = {
    Id: string option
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

`Group` is used to create a [SVG group](https://www.w3.org/TR/SVG/struct.html#Groups).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Group.ofList` | `List -> Group` | convert a list of elements into a group SVG block |
| `Group.ofArray` | `Array -> Group` | convert an array of elements into a group SVG block |
| `Group.withBody` | `Body -> Group -> Group` | convert a list of elements into a group SVG block |
| `Group.withTransform` | `Transform -> Group -> Group` |  |
| `Group.withTransforms` | `seq<Transform> -> Group -> Group` |  |
| `Group.addTransform` | `Transform -> Group -> Group` |  |
| `Group.withId` | `string -> Group -> Group` |  |
| `Group.addElement` | `Element -> Group -> Group` |  |
| `Group.addElements` | `seq<Element> -> Group -> Group` |  |
| `Group.asCartesian` | `float -> float -> Group -> Group` |  |
| `Group.toString` | `Group -> string` | convert a group to a string |

## Usage

### Example
```F#
```

### Output
```html
```