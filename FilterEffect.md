# FilterEffect

## Definition

```F#
type ColorMatrix =
    | Matrix of float list      // 20-value 4×5 matrix
    | Saturate of float         // 0.0–1.0
    | HueRotate of float        // degrees
    | LuminanceToAlpha

type BlendMode =
    | Normal | Multiply | Screen | Overlay | Darken | Lighten
    | ColorDodge | ColorBurn | HardLight | SoftLight
    | Difference | Exclusion | Hue | Saturation | Color | Luminosity

type Composite = Over | In | Out | Atop | Xor | Lighter | Arithmetic

type EdgeMode = Duplicate | Wrap | NoEdge

type MorphologyOperator = Erode | Dilate

type TurbulenceType = FractalNoise | TurbulenceNoise

type ChannelSelector = RedChannel | GreenChannel | BlueChannel | AlphaChannel

type TransferFuncType =
    | IdentityTransfer
    | TableValues of float list
    | DiscreteValues of float list
    | LinearTransfer of slope: float * intercept: float
    | GammaTransfer of amplitude: float * exponent: float * offset: float

type LightSource =
    | DistantLight of azimuth: float * elevation: float
    | PointLight of x: float * y: float * z: float
    | SpotLight of x: float * y: float * z: float * pointsAtX: float * pointsAtY: float * pointsAtZ: float * specularExponent: float option

type FilterEffectSource =
    | SourceGraphic | SourceAlpha
    | BackgroundImage | BackgroundAlpha
    | FillPaint | StrokePaint
    | NamedFilterEffect of NamedFilterEffect

type FilterEffect =
    {
        FilterEffectType : FilterEffectType
        Offset : Point option
        Scale : Area option
    }

type NamedFilterEffect =
    {
        FilterEffect : FilterEffect
        Name : string
    }
```

## Description

`FilterEffect` describes a single SVG filter primitive. Primitives are wrapped in a [Filter](Filter), added to definitions with `SvgDefinitions.addFilter`, and applied via `Style.withFilter "id"`.

Primitives can be chained: give an upstream effect a result name with `FilterEffect.withName`, then pass `NamedFilterEffect thatEffect` as the `in` input to the next primitive. `SourceGraphic` and `SourceAlpha` refer to the original element.

### Light sources

`DiffuseLighting` and `SpecularLighting` require a `LightSource`:
- `DistantLight` — directional light by azimuth and elevation
- `PointLight` — omnidirectional light at (x, y, z)
- `SpotLight` — focused light from (x, y, z) aimed at a target point

## Functions

### Create

| Function | Signature | Description |
| --- | --- | --- |
| `FilterEffect.createBlend` | `BlendMode -> FilterEffect` | blend the element with its background |
| `FilterEffect.createBlendWithInput` | `BlendMode -> FilterEffectSource -> FilterEffect` | blend with one explicit input |
| `FilterEffect.createBlendWithInputs` | `BlendMode -> FilterEffectSource -> FilterEffectSource -> FilterEffect` | blend two explicit inputs |
| `FilterEffect.createColorMatrix` | `ColorMatrix -> FilterEffect` | apply a color matrix (`Matrix`, `Saturate`, `HueRotate`, `LuminanceToAlpha`) |
| `FilterEffect.createColorMatrixWithInput` | `ColorMatrix -> FilterEffectSource option -> FilterEffect` | color matrix with explicit input |
| `FilterEffect.createComponentTransfer` | `TransferFuncType -> TransferFuncType -> TransferFuncType -> TransferFuncType -> FilterEffect` | per-channel transfer (R, G, B, A) |
| `FilterEffect.createComponentTransferWithInput` | `TransferFuncType -> TransferFuncType -> TransferFuncType -> TransferFuncType -> FilterEffectSource -> FilterEffect` | component transfer with input |
| `FilterEffect.createComposite` | `Composite -> FilterEffect` | composite using a Porter-Duff operator |
| `FilterEffect.createCompositeWithInput` | `Composite -> FilterEffectSource -> FilterEffect` | composite with one input |
| `FilterEffect.createCompositeWithInputs` | `Composite -> FilterEffectSource -> FilterEffectSource -> FilterEffect` | composite two inputs |
| `FilterEffect.createConvolveMatrix` | `int -> float list -> FilterEffect` | convolution matrix of given order |
| `FilterEffect.createConvolveMatrixFull` | `int -> float list -> float option -> float option -> bool -> FilterEffect` | convolution with divisor, bias, preserveAlpha |
| `FilterEffect.createDiffuseLighting` | `float -> float -> FilterEffect` | diffuse lighting (surfaceScale, diffuseConstant) |
| `FilterEffect.createDiffuseLightingWithInput` | `float -> float -> FilterEffectSource -> FilterEffect` | diffuse lighting with explicit input |
| `FilterEffect.createDiffuseLightingWithKernelUnitLength` | `float -> float -> float -> FilterEffect` | diffuse lighting with a kernelUnitLength |
| `FilterEffect.createDisplacementMap` | `float -> ChannelSelector -> ChannelSelector -> FilterEffect` | displace pixels using a displacement map |
| `FilterEffect.createDisplacementMapWithInputs` | `float -> ChannelSelector -> ChannelSelector -> FilterEffectSource -> FilterEffectSource -> FilterEffect` | displacement map with two inputs |
| `FilterEffect.createFlood` | `Color -> FilterEffect` | solid color flood |
| `FilterEffect.createFloodWithOpacity` | `Color -> float -> FilterEffect` | flood with opacity |
| `FilterEffect.createGaussianBlur` | `float -> FilterEffect` | Gaussian blur with given standard deviation |
| `FilterEffect.createGaussianBlurWithEdgeMode` | `float -> EdgeMode -> FilterEffect` | Gaussian blur with edge mode |
| `FilterEffect.createGaussianBlurWithInput` | `float -> FilterEffectSource -> FilterEffect` | Gaussian blur with explicit input |
| `FilterEffect.createImage` | `string -> FilterEffect` | embed an external image |
| `FilterEffect.createMerge` | `FilterEffectSource list -> FilterEffect` | merge multiple inputs into one layer |
| `FilterEffect.createMorphology` | `MorphologyOperator -> float -> FilterEffect` | erode or dilate |
| `FilterEffect.createMorphologyWithInput` | `MorphologyOperator -> float -> FilterEffectSource -> FilterEffect` | morphology with explicit input |
| `FilterEffect.createOffset` | `Point -> FilterEffect` | shift the input by dx/dy |
| `FilterEffect.createOffsetWithInput` | `Point -> FilterEffectSource -> FilterEffect` | offset with explicit input |
| `FilterEffect.createSpecularLighting` | `float -> float -> float -> LightSource -> FilterEffect` | specular lighting (surfaceScale, specularConstant, specularExponent, light) |
| `FilterEffect.createSpecularLightingWithInput` | `float -> float -> float -> LightSource -> FilterEffectSource -> FilterEffect` | specular lighting with input |
| `FilterEffect.createTurbulence` | `TurbulenceType -> float -> int -> FilterEffect` | noise texture |
| `FilterEffect.createTurbulenceWithSeed` | `TurbulenceType -> float -> int -> int -> FilterEffect` | noise texture with seed |
| `FilterEffect.createDropShadow` | `float -> float -> float -> FilterEffect` | drop shadow (dx, dy, stdDeviation) |
| `FilterEffect.createDropShadowWithColor` | `float -> float -> float -> Color -> FilterEffect` | drop shadow with color |
| `FilterEffect.createDropShadowFull` | `float -> float -> float -> Color -> float -> FilterEffect` | drop shadow with color and opacity |

### Modify

| Function | Signature | Description |
| --- | --- | --- |
| `FilterEffect.withName` | `FilterEffect -> string -> NamedFilterEffect` | assign a result name for chaining |
| `FilterEffect.withOffset` | `FilterEffect -> Point option -> FilterEffect` | set x/y offset of the primitive's output region |
| `FilterEffect.withScale` | `FilterEffect -> Area option -> FilterEffect` | set width/height of the primitive's output region |

## Usage

### Gaussian blur

```F#
open SharpVG

let blur = FilterEffect.createGaussianBlur 5.0
let filter = Filter.create blur |> Filter.withId "softBlur"
let definitions = SvgDefinitions.create |> SvgDefinitions.addFilter filter
let style = Style.createWithFill (Color.ofName Colors.Blue) |> Style.withFilter "softBlur"
```

### Color matrix — desaturate

```F#
let desaturate = FilterEffect.createColorMatrix (Saturate 0.0)
let filter = Filter.create desaturate |> Filter.withId "grey"
```

### Color matrix — identity matrix

```F#
let identity =
    [ 1.0; 0.0; 0.0; 0.0; 0.0
      0.0; 1.0; 0.0; 0.0; 0.0
      0.0; 0.0; 1.0; 0.0; 0.0
      0.0; 0.0; 0.0; 1.0; 0.0 ]
let fe = FilterEffect.createColorMatrix (Matrix identity)
```

### Hue rotation

```F#
let rotate = FilterEffect.createColorMatrix (HueRotate 180.0)
let filter = Filter.create rotate |> Filter.withId "hueFlip"
```

### Noise texture

```F#
let turbulence = FilterEffect.createTurbulence FractalNoise 0.65 3
let filter = Filter.create turbulence |> Filter.withId "noise"
```

### Morphology — bold outline

```F#
let dilate = FilterEffect.createMorphology Dilate 2.0
let filter = Filter.create dilate |> Filter.withId "outline"
```

### Drop shadow

```F#
let shadow = FilterEffect.createDropShadow 3.0 3.0 4.0
let filter = Filter.create shadow |> Filter.withId "dropShadow"
```

## Pipeline

`FilterEffect.create*` → `FilterEffect.withName` (optional, for chaining) → [Filter](Filter) → `SvgDefinitions.addFilter` → `Style.withFilter "id"` → [Style](Style)

See also: [Filter](Filter), [SvgDefinitions](SvgDefinitions), [Style](Style)
