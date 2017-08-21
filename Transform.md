# Transform

## Definition

```F#
type Transform =
    | Matrix of A: Length * B: Length * C: Length * D: Length * E: Length * F: Length
    | Translate of X: Length * Y: Length option
    | Scale of X: Length * Y: Length option
    | Rotate of Angle: float * Point: ((Length * Length) option) // TODO: Use point instead of Length*Length
    | SkewX of Angle: float
    | SkewY of Angle: float
```

## Description

`Transform` is used to create a [SVG transform](https://www.w3.org/TR/SVG/coords.html#TransformAttribute).

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Transform.createMatrix` | `Length * Length * Length * Length * Length * Length -> Transform` |  |
| `Transform.createTranslate` | `Length -> Transform` |  |
| `Transform.createScale` | `Length -> Transform` |  |
| `Transform.createRotate` | `float -> (Length * Length) option -> Transform` |  |
| `Transform.createSkewX` | `float -> Transform` |  |
| `Transform.createSkewY` | `float -> Transform` |  |
| `Transform.withX` | `Length -> Transform -> Transform` |  |
| `Transform.withY` | `Length -> Transform -> Transform` |  |
| `Transform.toString` | `Transform -> string` |  |

## Usage

### Example
```F#
```

### Output
```html
```