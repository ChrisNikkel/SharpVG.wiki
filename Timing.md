# Timing

## Definition

```F#
type Restart = Always | WhenNotActive | Never

type DurationValue =
    | Duration of TimeSpan
    | Media

type RepeatCountValue =
    | RepeatCount of float
    | Indefinite

type RepeatDurationValue =
    | RepeatDuration of TimeSpan
    | Indefinite

type Repetition =
    {
        RepeatCount: RepeatCountValue
        RepeatDuration: RepeatDurationValue option
    }

type FinalState =
    | Freeze
    | Remove

type Timing =
    {
        Begin: TimeSpan option
        Duration: DurationValue option
        End: TimeSpan option
        Minimum: TimeSpan option
        Maximum: TimeSpan option
        Restart: Restart option
        Repetition: Repetition option
        FinalState: FinalState option
    }
```

## Description

`Timing` controls when and how long an [Animation](Animation) runs. It maps to the SVG SMIL timing attributes (`begin`, `dur`, `end`, `repeatCount`, etc.) and is created with `Timing.create`, then customised with `with*` functions.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `Timing.create` | `TimeSpan -> Timing` | create timing with a begin time |
| `Timing.createImmediate` | `Timing` | create timing with no begin time (animation starts immediately, no `begin` attribute emitted) |
| `Timing.withBegin` | `TimeSpan -> Timing -> Timing` | set or replace the begin time |
| `Timing.withDuration` | `TimeSpan -> Timing -> Timing` | set how long the animation runs |
| `Timing.withMediaDuration` | `Timing -> Timing` | use media duration (for media elements) |
| `Timing.withEnd` | `TimeSpan -> Timing -> Timing` | set an explicit end time |
| `Timing.withMinimum` | `TimeSpan -> Timing -> Timing` | set a minimum active duration |
| `Timing.withMaximum` | `TimeSpan -> Timing -> Timing` | set a maximum active duration |
| `Timing.withRestart` | `Restart -> Timing -> Timing` | set restart behaviour (`Always`, `WhenNotActive`, or `Never`) |
| `Timing.withRepetition` | `Repetition -> Timing -> Timing` | set repeat count and/or repeat duration |
| `Timing.withFinalState` | `FinalState -> Timing -> Timing` | set what happens when the animation ends (`Freeze` holds the final state; `Remove` reverts) |

## Usage

### Immediate start (no begin attribute)

```F#
open SharpVG
open System

let timing =
    Timing.createImmediate
    |> Timing.withDuration (TimeSpan.FromSeconds 3.0)
    |> Timing.withRepetition { RepeatCount = RepeatCountValue.Indefinite; RepeatDuration = None }
```

### Explicit begin time

```F#
let timing = Timing.create (TimeSpan.FromSeconds 1.0)
```

### Duration and indefinite repeat

```F#
let timing =
    Timing.create (TimeSpan.FromSeconds 0.0)
    |> Timing.withDuration (TimeSpan.FromSeconds 3.0)
    |> Timing.withRepetition { RepeatCount = RepeatCountValue.Indefinite; RepeatDuration = None }
```

### Restart and freeze on end

```F#
let timing =
    Timing.create (TimeSpan.FromSeconds 2.0)
    |> Timing.withDuration (TimeSpan.FromSeconds 1.0)
    |> Timing.withRestart Always
    |> Timing.withFinalState Freeze
```

Timing is passed to [Animation](Animation) factory functions such as `Animation.createTransform` and `Animation.createAnimation`.
