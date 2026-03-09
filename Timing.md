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
        Begin: TimeSpan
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
| `Timing.withDuration` | `TimeSpan -> Timing -> Timing` | set how long the animation runs |
| `Timing.withMediaDuration` | `Timing -> Timing` | use media duration (for media elements) |
| `Timing.withEnd` | `TimeSpan -> Timing -> Timing` | set an explicit end time |
| `Timing.withMinimum` | `TimeSpan -> Timing -> Timing` | set a minimum active duration |
| `Timing.withMaximum` | `TimeSpan -> Timing -> Timing` | set a maximum active duration |
| `Timing.withResart` | `Restart -> Timing -> Timing` | set restart behaviour (`Always`, `WhenNotActive`, or `Never`) |
| `Timing.withRepetition` | `Repetition -> Timing -> Timing` | set repeat count and/or repeat duration |
| `Timing.withFinalState` | `FinalState -> Timing -> Timing` | set what happens when the animation ends (`Freeze` holds the final state; `Remove` reverts) |

## Usage

### Simple begin time

```F#
open SharpVG
open System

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
    |> Timing.withResart Always
    |> Timing.withFinalState Freeze
```

Timing is passed to [Animation](Animation) factory functions such as `Animation.createTransform` and `Animation.createAnimation`.
