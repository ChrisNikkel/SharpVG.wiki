# Animation

## Definition

```F#
type AnimateValuesChange = {
    AttributeName: string
    AttributeValues: string list
    AttributeType: AttributeType
}

type AnimationType =
    | Set of SetChange
    | Animate of AnimateChange
    | AnimateValues of AnimateValuesChange
    | Transform of From: Transform * To: Transform
    | TransformValues of transformType: string * values: Transform list
    | Motion of Motion

type Animation = {
    AnimationType: AnimationType
    Timing: Timing
    Additive: Additive option
    KeyTimes: list<double>
    KeySplines: list<string>
}
```

Related types: **Timing** (see [Timing](Timing)), **Additive** (`Replace` | `Sum`), **CalculationMode** (`Discrete` | `Linear` | `Paced` | `Spline`).

## Description

SharpVG supports SVG animation via the `Animation` module. Animations can change attributes over time, animate transforms, or follow a motion path. [Timing](Timing) controls when and how long each animation runs.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Animation.createTransform` | `Timing -> Transform -> Transform -> Animation` | create a transform animation from one value to another |
| `Animation.createTransformWithValues` | `Timing -> Transform list -> Animation` | create a transform animation through multiple keyframe values |
| `Animation.createSet` | `Timing -> AttributeType -> string -> string -> Animation` | discrete attribute change at a specific time |
| `Animation.createAnimation` | `Timing -> AttributeType -> string -> string -> string -> Animation` | animate an attribute from one value to another |
| `Animation.createAnimationWithValues` | `Timing -> AttributeType -> string -> string list -> Animation` | animate an attribute through multiple keyframe values |
| `Animation.createMotion` | `Timing -> Path -> CalculationMode option -> Animation` | animate an element along a path |
| `Animation.withAdditive` | `Additive -> Animation -> Animation` | set additive mode (e.g. `Additive.Sum`) |
| `Animation.withKeyTimes` | `list<float> -> Animation -> Animation` | set key times (0.0–1.0) aligned with each value in the values list |
| `Animation.withKeySplines` | `list<string> -> Animation -> Animation` | set cubic Bézier control points for `calcMode="spline"` (one per interval) |
| `Animation.addKeyTime` | `float -> Animation -> Animation` | add a key time to the animation |

Timing is created with `Timing.create` (pass a `TimeSpan` for when the animation begins), then optionally configured:

| Function | Description |
| --- | --- |
| `Timing.withDuration` | how long the animation runs |
| `Timing.withMediaDuration` | use media duration (e.g. for media elements) |
| `Timing.withEnd` | end time |
| `Timing.withMinimum` / `Timing.withMaximum` | min/max duration |
| `Timing.withResart` | `Always`, `WhenNotActive`, or `Never` |
| `Timing.withRepetition` | repeat count and/or repeat duration |
| `Timing.withFinalState` | `Freeze` (hold final state) or `Remove` (revert) |

## Usage

### Basic timing

```F#
open SharpVG
open System

let beginTime = TimeSpan.FromSeconds 1.0
let timing = Timing.create beginTime
```

### Duration and repeat

```F#
let beginTime = TimeSpan.FromSeconds 0.0
let duration = TimeSpan.FromSeconds 3.0
let timing = Timing.create beginTime
    |> Timing.withDuration duration
    |> Timing.withRepetition { RepeatCount = RepeatCountValue.Indefinite; RepeatDuration = None }
```

### Restart and fill

```F#
let beginTime = TimeSpan.FromSeconds 2.0
let duration = TimeSpan.FromSeconds 1.0
let timing = Timing.create beginTime
    |> Timing.withDuration duration
    |> Timing.withResart Always
    |> Timing.withFinalState Freeze
```

### Transform animation

Animate an element's transform from one value to another (e.g. rotate, scale, translate):

```F#
open SharpVG
open System

let pivot = Length.ofInt 20
let fromTransform = Transform.createRotate 0.0 pivot pivot
let toTransform = Transform.createRotate 360.0 pivot pivot
let beginTime = TimeSpan.FromSeconds 0.0
let duration = TimeSpan.FromSeconds 2.0
let timing = Timing.create beginTime
    |> Timing.withDuration duration
    |> Timing.withRepetition { RepeatCount = RepeatCountValue.Indefinite; RepeatDuration = None }

let animation = Animation.createTransform timing fromTransform toTransform
let position = Point.ofInts (10, 10)
let area = Area.ofInts (40, 40)
let rect = Rect.create position area
    |> Element.create
    |> Element.withAnimation animation

rect |> Element.toString
```

### Set (discrete attribute change)

`Set` changes an attribute to a value at a specific time (no interpolation). For example, hide an element after 1 second by setting `visibility` to `"hidden"`:

```F#
let position = Point.ofInts (10, 10)
let area = Area.ofInts (40, 40)
let rect = Rect.create position area |> Element.create

let beginTime = TimeSpan.FromSeconds 1.0
let timing = Timing.create beginTime
let animation = Animation.createSet timing AttributeType.XML "visibility" "hidden"
let rectWithSet = rect |> Element.withAnimation animation

rectWithSet |> Element.toString
```

This produces a `<rect>` with a child `<set>`; when the animation begins (after 1s), the rect becomes hidden.

### Animate (from/to)

Animate an attribute from one value to another:

```F#
let beginTime = TimeSpan.FromSeconds 0.0
let duration = TimeSpan.FromSeconds 3.0
let timing = Timing.create beginTime |> Timing.withDuration duration
let animation = Animation.createAnimation timing AttributeType.XML "cy" "50" "250"
```

Use with `Element.withAnimation`; for linked animation use `Element.withHref "#targetId"`.

### Animate with values (multi-keyframe)

Use `createAnimationWithValues` to animate through more than two values. Pair with `withKeyTimes` and optionally `withKeySplines` (for `calcMode="spline"`):

```F#
// Pulse opacity: 1 → 0.2 → 1 → 0.2 → 1
let timing = Timing.create (TimeSpan.FromSeconds 0.0)
    |> Timing.withDuration (TimeSpan.FromSeconds 2.0)
    |> Timing.withRepetition { RepeatCount = RepeatCountValue.Indefinite; RepeatDuration = None }

let animation =
    Animation.createAnimationWithValues timing AttributeType.XML "opacity" ["1"; "0.2"; "1"; "0.2"; "1"]
    |> Animation.withKeyTimes [0.0; 0.25; 0.5; 0.75; 1.0]
```

### Transform with values (multi-keyframe)

Animate a transform through multiple positions using `createTransformWithValues`. All transforms in the list must be the same type:

```F#
let pivot = Length.ofInt 50
let t0 = Transform.createRotate 0.0 pivot pivot
let t1 = Transform.createRotate 120.0 pivot pivot
let t2 = Transform.createRotate 240.0 pivot pivot
let t3 = Transform.createRotate 360.0 pivot pivot

let timing = Timing.create (TimeSpan.FromSeconds 0.0)
    |> Timing.withDuration (TimeSpan.FromSeconds 3.0)
    |> Timing.withRepetition { RepeatCount = RepeatCountValue.Indefinite; RepeatDuration = None }

let animation = Animation.createTransformWithValues timing [t0; t1; t2; t3]
```

### Motion (path-based)

Animate an element along a path:

```F#
let startingPoint = Point.ofInts (50, 50)
let pathPoint1 = Point.ofInts (100, 100)
let pathPoint2 = Point.ofInts (200, 50)
let path = Path.empty
    |> Path.addMoveTo Absolute startingPoint
    |> Path.addLinesTo Absolute (seq { pathPoint1; pathPoint2 })
let beginTime = TimeSpan.FromSeconds 0.0
let duration = TimeSpan.FromSeconds 2.0
let timing = Timing.create beginTime
    |> Timing.withDuration duration
    |> Timing.withRepetition { RepeatCount = RepeatCountValue.Indefinite; RepeatDuration = None }
let animation = Animation.createMotion timing path (Some CalculationMode.Paced)

let radius = Length.ofInt 10
let circle = Circle.create startingPoint radius
    |> Element.create
    |> Element.withAnimation animation
```

## Attaching to elements

- **Element.withAnimation** — add one animation to an [Element](Element).
- **Element.withAnimations** — add multiple animations (e.g. scale + rotate + translate).
- **Element.withHref** — use with a standalone animation element to target another element by id (e.g. `#"id"`).

## Options

- **withAdditive**: `Animation.withAdditive Additive.Sum` for additive animation.
- **withKeyTimes**: `Animation.withKeyTimes [0.0; 0.25; 0.5; 0.75; 1.0]` — one entry per value, first must be `0.0`, last must be `1.0`.
- **withKeySplines**: `Animation.withKeySplines ["0.5 0 0.5 1"; "0.5 0 0.5 1"]` — one Bézier curve per interval (values − 1 entries), requires `calcMode="spline"` (use `CalculationMode.Spline` in `createMotion` or set manually).
