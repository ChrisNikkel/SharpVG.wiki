# FilterEffect

## Definition

```F#
type FilterEffectSource =
    | SourceGraphic
    | SourceAlpha
    | BackgroundImage
    | BackgroundAlpha
    | FillPaint
    | StrokePaint
    | NamedFilterEffect of FilterEffect

type TransferFuncType =
    | Identity
    | Table
    | Discrete
    | Linear
    | Gamma

type LightSource =
    | DistantLight of azimuth: float * elevation: float
    | PointLight of x: float * y: float * z: float
    | SpotLight of x: float * y: float * z: float * pointsAtX: float * pointsAtY: float * pointsAtZ: float

type MorphologyOperator =
    | Erode
    | Dilate

type TurbulenceType =
    | FractalNoise
    | Turbulence

type FilterEffect =
    | Blend of mode: string * in1: FilterEffectSource * in2: FilterEffectSource
    | ColorMatrix of type': string * values: float list
    | ComponentTransfer of funcR: TransferFuncType * funcG: TransferFuncType * funcB: TransferFuncType * funcA: TransferFuncType
    | Composite of operator: string * in1: FilterEffectSource * in2: FilterEffectSource
    | ConvolveMatrix of order: int * kernelMatrix: float list
    | DiffuseLighting of surfaceScale: float * diffuseConstant: float * light: LightSource
    | DisplacementMap of scale: float * xChannel: string * yChannel: string * in1: FilterEffectSource * in2: FilterEffectSource
    | Flood of color: Color * opacity: float
    | GaussianBlur of stdDeviation: float
    | Image of href: string
    | Merge of inputs: FilterEffectSource list
    | Morphology of operator: MorphologyOperator * radius: float
    | Offset of dx: float * dy: float
    | SpecularLighting of surfaceScale: float * specularConstant: float * specularExponent: float * light: LightSource
    | Turbulence of type': TurbulenceType * baseFrequency: float * numOctaves: int
    | Named of name: string * effect: FilterEffect
```

## Description

`FilterEffect` describes a single SVG filter primitive. Primitives can be chained by referencing a named effect as the input (`NamedFilterEffect`) of a downstream primitive. A `Filter` wraps one or more primitives and is added to a definitions block via `SvgDefinitions.addFilter`, then referenced from a style with `Style.withFilter`.

### Light sources

`DiffuseLighting` and `SpecularLighting` require a `LightSource`:

- `DistantLight` — directional light defined by azimuth and elevation angles.
- `PointLight` — omnidirectional light at a 3-D position.
- `SpotLight` — focused light from a position aimed at a target point.

### Chaining primitives

Use `FilterEffect.withName` to give a primitive a result name, then pass `NamedFilterEffect thatEffect` as the `in` argument of the next primitive. `SourceGraphic` and `SourceAlpha` refer to the original element being filtered.

## Functions

| Function | Signature | Description |
| --- | --- | --- |
| `FilterEffect.createGaussianBlur` | `float -> FilterEffect` | create a Gaussian blur with the given standard deviation |
| `FilterEffect.createOffset` | `Point -> FilterEffect` | create an offset primitive |
| `FilterEffect.createOffsetWithInput` | `Point -> FilterEffectSource -> FilterEffect` | create an offset with a specific input source |
| `FilterEffect.createFlood` | `Color -> float -> FilterEffect` | create a flood fill with a color and opacity |
| `FilterEffect.createBlend` | `string -> FilterEffectSource -> FilterEffectSource -> FilterEffect` | create a blend of two sources with a blend mode |
| `FilterEffect.createComposite` | `string -> FilterEffectSource -> FilterEffectSource -> FilterEffect` | composite two sources using a Porter-Duff operator |
| `FilterEffect.createColorMatrix` | `string -> float list -> FilterEffect` | apply a color matrix transformation |
| `FilterEffect.createComponentTransfer` | `TransferFuncType -> TransferFuncType -> TransferFuncType -> TransferFuncType -> FilterEffect` | apply per-channel transfer functions (R, G, B, A) |
| `FilterEffect.createConvolveMatrix` | `int -> float list -> FilterEffect` | apply a convolution matrix of the given order |
| `FilterEffect.createDiffuseLighting` | `float -> float -> LightSource -> FilterEffect` | add diffuse lighting with a light source |
| `FilterEffect.createSpecularLighting` | `float -> float -> float -> LightSource -> FilterEffect` | add specular lighting with a light source |
| `FilterEffect.createDisplacementMap` | `float -> string -> string -> FilterEffectSource -> FilterEffectSource -> FilterEffect` | displace pixels using a displacement map |
| `FilterEffect.createMerge` | `FilterEffectSource list -> FilterEffect` | merge multiple filter results into one layer |
| `FilterEffect.createMorphology` | `MorphologyOperator -> float -> FilterEffect` | dilate or erode shapes (`Dilate` / `Erode`) |
| `FilterEffect.createTurbulence` | `TurbulenceType -> float -> int -> FilterEffect` | generate a noise texture (`FractalNoise` or `Turbulence`) |
| `FilterEffect.createImage` | `string -> FilterEffect` | embed an external image as a filter primitive |
| `FilterEffect.withName` | `FilterEffect -> string -> FilterEffect` | assign a result name so this primitive can be referenced by subsequent primitives |
| `Filter.create` | `FilterEffect -> Filter` | create a Filter wrapping a single effect (or a chain) |
| `Filter.withId` | `string -> Filter -> Filter` | set the filter id used by `Style.withFilter` |

## Usage

### Drop shadow

```F#
open SharpVG

// Drop shadow effect
let blur = FilterEffect.createGaussianBlur 4.0 |> FilterEffect.withName "blur"
let offset = FilterEffect.createOffsetWithInput (Point.ofInts (3, 3)) (NamedFilterEffect blur)
let shadow = FilterEffect.withName offset "shadow"
let merge = FilterEffect.createMerge [NamedFilterEffect shadow; SourceGraphic]
let filter = Filter.create merge |> Filter.withId "dropShadow"
let definitions = SvgDefinitions.create |> SvgDefinitions.addFilter filter
let style = Style.createWithFill (Color.ofName Colors.Blue) |> Style.withFilter "dropShadow"
```

### Noise texture using Turbulence

```F#
let turbulence = FilterEffect.createTurbulence FractalNoise 0.65 3
let filter = Filter.create turbulence |> Filter.withId "noise"
```

### Bold outline using Morphology dilate

```F#
let dilate = FilterEffect.createMorphology Dilate 2.0
let filter = Filter.create dilate |> Filter.withId "outline"
```

## Pipeline

`FilterEffect.create*` → `FilterEffect.withName` (optional, for chaining) → `Filter.create` → `Filter.withId` → `SvgDefinitions.addFilter` → `Style.withFilter "id"` → [Style](Style)
