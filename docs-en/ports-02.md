# HakuImg · Node reference

[Node index](nodes.md) · [Previous](ports-01.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [LicykStyle](#node-11) | `LicykStyle` | 18 / 0 | `IMAGE` |
| [OutlineExpansion](#node-12) | `OutlineExpansion` | 4 / 0 | `IMAGE` |
| [Pixelize](#node-13) | `Pixelize` | 8 / 0 | `IMAGE` |
| [PixelOE](#node-14) | `PixelOE` | 10 / 0 | `IMAGE` |
| [PreResize](#node-15) | `PreResize` | 4 / 0 | `IMAGE` |
| [SaveImageWithCustomExif](#node-16) | `SaveImageWithCustomExif` | 2 / 0 | Output node |
| [Sketch](#node-17) | `Sketch` | 9 / 0 | `IMAGE` |
| [TiltShift](#node-18) | `TiltShift` | 3 / 0 | `IMAGE` |

<a name="node-11"></a>

### LicykStyle

Workflow ID `LicykStyle` · Menu `image/HakuImg`

![LicykStyle · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `seed` | `INT` | Integer |
| Required | `noise_strength` | `FLOAT` | 0 to 1 |
| Required | `noise_r` | `INT` | 0 to 255 |
| Required | `noise_g` | `INT` | 0 to 255 |
| Required | `noise_b` | `INT` | 0 to 255 |
| Required | `offset_percentage` | `INT` | 0 to 100 |
| Required | `opacity` | `INT` | 0 to 255 |
| Required | `chromatic_strength` | `FLOAT` | 0 to 1 |
| Required | `chromatic_blur` | `BOOLEAN` | Boolean |
| Required | `glow_strength` | `FLOAT` | 0 to 2 |
| Required | `glow_threshold` | `FLOAT` | 0 to 1 |
| Required | `glow_radius` | `FLOAT` | 0.5 to 10 |
| Required | `glow_r` | `INT` | 0 to 255 |
| Required | `glow_g` | `INT` | 0 to 255 |
| Required | `glow_b` | `INT` | 0 to 255 |
| Required | `glow_soft_focus` | `FLOAT` | 0 to 1 |
| Required | `glow_edge_softness` | `FLOAT` | 0 to 1 |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-12"></a>

### OutlineExpansion

Workflow ID `OutlineExpansion` · Menu `image/HakuImg`

![OutlineExpansion · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `img` | `IMAGE` | Image batch |
| Required | `pixel_size` | `INT` | 1 to 32 |
| Required | `thickness` | `INT` | 1 to 6 |
| Required | `device` | `COMBO` | Dropdown |
| Output 1 | `oe_image` | `IMAGE` | Image batch |
| Output 2 | `oe_weight` | `IMAGE` | Image batch |

<a name="node-13"></a>

### Pixelize

Workflow ID `Pixelize` · Menu `image/HakuImg`

![Pixelize · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `colors` | `INT` | 2 to 256 |
| Required | `dot_size` | `INT` | 1 to 32 |
| Required | `outline` | `INT` | 0 to 10 |
| Required | `smooth` | `INT` | 0 to 10 |
| Required | `mode` | `COMBO` | Dropdown |
| Required | `precise` | `INT` | 0 to 1024 |
| Required | `resize` | `BOOLEAN` | Boolean |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-14"></a>

### PixelOE

Workflow ID `PixelOE` · Menu `image/HakuImg`

![PixelOE · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `pixel_size` | `INT` | 1 to 32 |
| Required | `thickness` | `INT` | 0 to 6 |
| Required | `img` | `IMAGE` | Image batch |
| Required | `mode` | `COMBO` | Dropdown |
| Required | `color_quant` | `BOOLEAN` | Boolean |
| Required | `no_post_upscale` | `BOOLEAN` | Boolean |
| Required | `num_colors` | `INT` | 2 to 256 |
| Required | `quant_mode` | `COMBO` | Dropdown |
| Required | `dither_mode` | `COMBO` | Dropdown |
| Required | `device` | `COMBO` | Dropdown |
| Output 1 | `pixel_image` | `IMAGE` | Image batch |
| Output 2 | `oe_image` | `IMAGE` | Image batch |
| Output 3 | `oe_weight` | `IMAGE` | Image batch |

<a name="node-15"></a>

### PreResize

Workflow ID `PreResize` · Menu `image/HakuImg`

![PreResize · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `img` | `IMAGE` | Image batch |
| Required | `target_pixels` | `INT` | 1 to 1024 |
| Required | `pixel_size` | `INT` | 1 to 32 |
| Required | `device` | `COMBO` | Dropdown |
| Output 1 | `img` | `IMAGE` | Image batch |

<a name="node-16"></a>

### SaveImageWithCustomExif

Workflow ID `SaveImageWithCustomExif` · Menu `image/HakuImg`

![SaveImageWithCustomExif · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `filename_prefix` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-17"></a>

### Sketch

Workflow ID `Sketch` · Menu `image/HakuImg`

![Sketch · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `kernel_size` | `INT` | 0 to 25 |
| Required | `sigma` | `FLOAT` | 1 to 5 |
| Required | `k_sigma` | `FLOAT` | 1 to 5 |
| Required | `epsilon` | `FLOAT` | -0.2 to 0.2 |
| Required | `phi` | `FLOAT` | 1 to 50 |
| Required | `gamma` | `FLOAT` | 0.75 to 1 |
| Required | `color_mode` | `COMBO` | Dropdown |
| Required | `scale` | `BOOLEAN` | Boolean |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-18"></a>

### TiltShift

Workflow ID `TiltShift` · Menu `image/HakuImg`

![TiltShift · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `tilt_shift_focus_ratio` | `FLOAT` | -3 to 3 |
| Required | `tilt_shift_dof` | `INT` | 10 to 100 |
| Output 1 | `image` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-01.md)
