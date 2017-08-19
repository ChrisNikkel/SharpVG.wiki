# Creating a line

```F#
let start = Point.ofInts (10, 10)
let finish =  Point.ofInts (60, 60)

let style = Style.create (Name Colors.Cyan) (Name Colors.Blue) (Length.ofInt 3) 1.0

Line.create start finish
  |> Element.ofLine
  |> Element.withStyle style
  |> Element.toString
  |> printf "%A"
```
```html
<line stroke="blue" stroke-width="3" fill="cyan" opacity="1" x1="10" y1="10" x2="60" y2="60"/>
```