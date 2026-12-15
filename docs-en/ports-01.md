# HakuImg · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [BlendImage](#node-1) | `BlendImage` | 21 / 11 | `IMAGE` |
| [Blur](#node-2) | `Blur` | 2 / 0 | `IMAGE` |
| [Chromatic](#node-3) | `Chromatic` | 3 / 0 | `IMAGE` |
| [Color](#node-4) | `Color` | 12 / 0 | `IMAGE` |
| [Curve](#node-5) | `Curve` | 25 / 0 | `IMAGE` |
| [CustomExif](#node-6) | `CustomExif` | 2 / 0 | `IMAGE` |
| [Flip](#node-7) | `Flip` | 2 / 0 | `IMAGE` |
| [Glow](#node-8) | `Glow` | 4 / 0 | `IMAGE` |
| [InOutPaint](#node-9) | `InOutPaint` | 7 / 0 | `IMAGE` |
| [LenDistortion](#node-10) | `LenDistortion` | 3 / 0 | `IMAGE` |

<a name="node-1"></a>

### BlendImage

Workflow ID `BlendImage` · Menu `image/HakuImg`

![BlendImage · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images_count` | `INT` | 1 to 5 |
| Required | `alpha_1` | `FLOAT` | 0 to 1 |
| Required | `mask_blur_1` | `FLOAT` | 0 to 32 |
| Required | `mask_strength_1` | `FLOAT` | 0 to 1 |
| Required | `mode_1` | `COMBO` | Dropdown |
| Required | `alpha_2` | `FLOAT` | 0 to 1 |
| Required | `mask_blur_2` | `FLOAT` | 0 to 32 |
| Required | `mask_strength_2` | `FLOAT` | 0 to 1 |
| Required | `mode_2` | `COMBO` | Dropdown |
| Required | `alpha_3` | `FLOAT` | 0 to 1 |
| Required | `mask_blur_3` | `FLOAT` | 0 to 32 |
| Required | `mask_strength_3` | `FLOAT` | 0 to 1 |
| Required | `mode_3` | `COMBO` | Dropdown |
| Required | `alpha_4` | `FLOAT` | 0 to 1 |
| Required | `mask_blur_4` | `FLOAT` | 0 to 32 |
| Required | `mask_strength_4` | `FLOAT` | 0 to 1 |
| Required | `mode_4` | `COMBO` | Dropdown |
| Required | `alpha_5` | `FLOAT` | 0 to 1 |
| Required | `mask_blur_5` | `FLOAT` | 0 to 32 |
| Required | `mask_strength_5` | `FLOAT` | 0 to 1 |
| Required | `mode_5` | `COMBO` | Dropdown |
| Optional | `bg_color` | `INT` | 0 to 16777215 |
| Optional | `image_1` | `IMAGE` | Image batch |
| Optional | `mask_1` | `MASK` | Mask |
| Optional | `image_2` | `IMAGE` | Image batch |
| Optional | `mask_2` | `MASK` | Mask |
| Optional | `image_3` | `IMAGE` | Image batch |
| Optional | `mask_3` | `MASK` | Mask |
| Optional | `image_4` | `IMAGE` | Image batch |
| Optional | `mask_4` | `MASK` | Mask |
| Optional | `image_5` | `IMAGE` | Image batch |
| Optional | `mask_5` | `MASK` | Mask |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-2"></a>

### Blur

Workflow ID `Blur` · Menu `image/HakuImg`

![Blur · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `blur` | `INT` | 0 to 128 |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-3"></a>

### Chromatic

Workflow ID `Chromatic` · Menu `image/HakuImg`

![Chromatic · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `strength` | `FLOAT` | 0 to 3 |
| Required | `blur` | `BOOLEAN` | Boolean |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-4"></a>

### Color

Workflow ID `Color` · Menu `image/HakuImg`

![Color · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `temperature` | `INT` | -100 to 100 |
| Required | `hue` | `INT` | -90 to 90 |
| Required | `brightness` | `INT` | -100 to 100 |
| Required | `contrast` | `INT` | -100 to 100 |
| Required | `saturation` | `INT` | -100 to 100 |
| Required | `gamma` | `FLOAT` | 0.2 to 2.2 |
| Required | `exposure_offset` | `FLOAT` | 0 to 1 |
| Required | `vignette` | `FLOAT` | 0 to 1 |
| Required | `noise` | `FLOAT` | 0 to 1 |
| Required | `sharpness` | `FLOAT` | 0 to 1 |
| Required | `hdr` | `FLOAT` | 0 to 1 |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-5"></a>

### Curve

Workflow ID `Curve` · Menu `image/HakuImg`

![Curve · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `all_x_point_1` | `INT` | 0 to 255 |
| Required | `all_y_point_1` | `INT` | 0 to 255 |
| Required | `all_x_point_2` | `INT` | 0 to 255 |
| Required | `all_y_point_2` | `INT` | 0 to 255 |
| Required | `all_x_point_3` | `INT` | 0 to 255 |
| Required | `all_y_point_3` | `INT` | 0 to 255 |
| Required | `r_x_point_1` | `INT` | 0 to 255 |
| Required | `r_y_point_1` | `INT` | 0 to 255 |
| Required | `r_x_point_2` | `INT` | 0 to 255 |
| Required | `r_y_point_2` | `INT` | 0 to 255 |
| Required | `r_x_point_3` | `INT` | 0 to 255 |
| Required | `r_y_point_3` | `INT` | 0 to 255 |
| Required | `g_x_point_1` | `INT` | 0 to 255 |
| Required | `g_y_point_1` | `INT` | 0 to 255 |
| Required | `g_x_point_2` | `INT` | 0 to 255 |
| Required | `g_y_point_2` | `INT` | 0 to 255 |
| Required | `g_x_point_3` | `INT` | 0 to 255 |
| Required | `g_y_point_3` | `INT` | 0 to 255 |
| Required | `b_x_point_1` | `INT` | 0 to 255 |
| Required | `b_y_point_1` | `INT` | 0 to 255 |
| Required | `b_x_point_2` | `INT` | 0 to 255 |
| Required | `b_y_point_2` | `INT` | 0 to 255 |
| Required | `b_x_point_3` | `INT` | 0 to 255 |
| Required | `b_y_point_3` | `INT` | 0 to 255 |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-6"></a>

### CustomExif

Workflow ID `CustomExif` · Menu `image/HakuImg`

![CustomExif · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `custom_exif` | `STRING` | Text |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-7"></a>

### Flip

Workflow ID `Flip` · Menu `image/HakuImg`

![Flip · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `axis` | `COMBO` | Dropdown |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-8"></a>

### Glow

Workflow ID `Glow` · Menu `image/HakuImg`

![Glow · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `glow_mode` | `COMBO` | Dropdown |
| Required | `blur` | `INT` | 2 to 128 |
| Required | `strength` | `FLOAT` | 0 to 1 |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-9"></a>

### InOutPaint

Workflow ID `InOutPaint` · Menu `image/HakuImg`

![InOutPaint · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `width` | `INT` | Integer |
| Required | `height` | `INT` | Integer |
| Required | `align_top` | `INT` | Integer |
| Required | `align_left` | `INT` | Integer |
| Required | `align_bottom` | `INT` | Integer |
| Required | `align_right` | `INT` | Integer |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-10"></a>

### LenDistortion

Workflow ID `LenDistortion` · Menu `image/HakuImg`

![LenDistortion · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `lens_distortion_k1` | `FLOAT` | -1 to 1 |
| Required | `lens_distortion_k2` | `FLOAT` | -1 to 1 |
| Output 1 | `image` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Next](ports-02.md)
