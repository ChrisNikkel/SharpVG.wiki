| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |

# Type Definition

```F#
type Length =
    | UserSpace of float
    | Pixels of int
    | Em of float
    | Percent of float```

# Description

`Length` is used to described a distance in coordinate space often from the origin.  It is the foundation to other base types such as [Point](Point) and [Area](Area).

# Constants

| Constant | Description |
| --- | --- |
| `empty` | zero length |
| `full` | 100% length |

# Functions

| Function | Description |
| --- | --- |
| `ofUserSpace` | takes a float and |

| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |

# Usage