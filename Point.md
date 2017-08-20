# Point

## Type Definition

```F#
type Point =
    {
        X : Length;
        Y : Length;
    }
```

## Description

`Point` is used to described a location in coordinate space.  It uses [Length](Length) to describe its location however also has helper functions for creating points in user space.

## Constants

| Constant | Type | Description |
| --- | --- | --- |
| `Point.origin` | Point | the origin of the coordinate space |

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Point.create` | `Length -> Length -> Point` | creates a point at a specified location |
| `Point.ofFloats` | `float * float -> Point` | creates a point in user space from a pair of floats |
| `Point.ofInts` | `int * int -> Point` | creates a point in user space from a pair of ints |
| `Point.toFloat` | `Point -> float * float` | unboxes the float values |
| `Point.toString` | `Point -> string` | converts a point to a string |

## Usage

### Example
```F#
```

### Output
```
```