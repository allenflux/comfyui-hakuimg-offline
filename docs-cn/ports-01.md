# HakuImg · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `BlendImage`　·　菜单 `image/HakuImg`

![BlendImage · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images_count` | `INT` | 1 ～ 5 |
| 必填 | `alpha_1` | `FLOAT` | 0 ～ 1 |
| 必填 | `mask_blur_1` | `FLOAT` | 0 ～ 32 |
| 必填 | `mask_strength_1` | `FLOAT` | 0 ～ 1 |
| 必填 | `mode_1` | `COMBO` | 下拉选项 |
| 必填 | `alpha_2` | `FLOAT` | 0 ～ 1 |
| 必填 | `mask_blur_2` | `FLOAT` | 0 ～ 32 |
| 必填 | `mask_strength_2` | `FLOAT` | 0 ～ 1 |
| 必填 | `mode_2` | `COMBO` | 下拉选项 |
| 必填 | `alpha_3` | `FLOAT` | 0 ～ 1 |
| 必填 | `mask_blur_3` | `FLOAT` | 0 ～ 32 |
| 必填 | `mask_strength_3` | `FLOAT` | 0 ～ 1 |
| 必填 | `mode_3` | `COMBO` | 下拉选项 |
| 必填 | `alpha_4` | `FLOAT` | 0 ～ 1 |
| 必填 | `mask_blur_4` | `FLOAT` | 0 ～ 32 |
| 必填 | `mask_strength_4` | `FLOAT` | 0 ～ 1 |
| 必填 | `mode_4` | `COMBO` | 下拉选项 |
| 必填 | `alpha_5` | `FLOAT` | 0 ～ 1 |
| 必填 | `mask_blur_5` | `FLOAT` | 0 ～ 32 |
| 必填 | `mask_strength_5` | `FLOAT` | 0 ～ 1 |
| 必填 | `mode_5` | `COMBO` | 下拉选项 |
| 可选 | `bg_color` | `INT` | 0 ～ 16777215 |
| 可选 | `image_1` | `IMAGE` | 图像批次 |
| 可选 | `mask_1` | `MASK` | 遮罩 |
| 可选 | `image_2` | `IMAGE` | 图像批次 |
| 可选 | `mask_2` | `MASK` | 遮罩 |
| 可选 | `image_3` | `IMAGE` | 图像批次 |
| 可选 | `mask_3` | `MASK` | 遮罩 |
| 可选 | `image_4` | `IMAGE` | 图像批次 |
| 可选 | `mask_4` | `MASK` | 遮罩 |
| 可选 | `image_5` | `IMAGE` | 图像批次 |
| 可选 | `mask_5` | `MASK` | 遮罩 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-2"></a>

### Blur

工作流标识 `Blur`　·　菜单 `image/HakuImg`

![Blur · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `blur` | `INT` | 0 ～ 128 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### Chromatic

工作流标识 `Chromatic`　·　菜单 `image/HakuImg`

![Chromatic · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0 ～ 3 |
| 必填 | `blur` | `BOOLEAN` | 布尔值 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-4"></a>

### Color

工作流标识 `Color`　·　菜单 `image/HakuImg`

![Color · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `temperature` | `INT` | -100 ～ 100 |
| 必填 | `hue` | `INT` | -90 ～ 90 |
| 必填 | `brightness` | `INT` | -100 ～ 100 |
| 必填 | `contrast` | `INT` | -100 ～ 100 |
| 必填 | `saturation` | `INT` | -100 ～ 100 |
| 必填 | `gamma` | `FLOAT` | 0.2 ～ 2.2 |
| 必填 | `exposure_offset` | `FLOAT` | 0 ～ 1 |
| 必填 | `vignette` | `FLOAT` | 0 ～ 1 |
| 必填 | `noise` | `FLOAT` | 0 ～ 1 |
| 必填 | `sharpness` | `FLOAT` | 0 ～ 1 |
| 必填 | `hdr` | `FLOAT` | 0 ～ 1 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-5"></a>

### Curve

工作流标识 `Curve`　·　菜单 `image/HakuImg`

![Curve · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `all_x_point_1` | `INT` | 0 ～ 255 |
| 必填 | `all_y_point_1` | `INT` | 0 ～ 255 |
| 必填 | `all_x_point_2` | `INT` | 0 ～ 255 |
| 必填 | `all_y_point_2` | `INT` | 0 ～ 255 |
| 必填 | `all_x_point_3` | `INT` | 0 ～ 255 |
| 必填 | `all_y_point_3` | `INT` | 0 ～ 255 |
| 必填 | `r_x_point_1` | `INT` | 0 ～ 255 |
| 必填 | `r_y_point_1` | `INT` | 0 ～ 255 |
| 必填 | `r_x_point_2` | `INT` | 0 ～ 255 |
| 必填 | `r_y_point_2` | `INT` | 0 ～ 255 |
| 必填 | `r_x_point_3` | `INT` | 0 ～ 255 |
| 必填 | `r_y_point_3` | `INT` | 0 ～ 255 |
| 必填 | `g_x_point_1` | `INT` | 0 ～ 255 |
| 必填 | `g_y_point_1` | `INT` | 0 ～ 255 |
| 必填 | `g_x_point_2` | `INT` | 0 ～ 255 |
| 必填 | `g_y_point_2` | `INT` | 0 ～ 255 |
| 必填 | `g_x_point_3` | `INT` | 0 ～ 255 |
| 必填 | `g_y_point_3` | `INT` | 0 ～ 255 |
| 必填 | `b_x_point_1` | `INT` | 0 ～ 255 |
| 必填 | `b_y_point_1` | `INT` | 0 ～ 255 |
| 必填 | `b_x_point_2` | `INT` | 0 ～ 255 |
| 必填 | `b_y_point_2` | `INT` | 0 ～ 255 |
| 必填 | `b_x_point_3` | `INT` | 0 ～ 255 |
| 必填 | `b_y_point_3` | `INT` | 0 ～ 255 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-6"></a>

### CustomExif

工作流标识 `CustomExif`　·　菜单 `image/HakuImg`

![CustomExif · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `custom_exif` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-7"></a>

### Flip

工作流标识 `Flip`　·　菜单 `image/HakuImg`

![Flip · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `axis` | `COMBO` | 下拉选项 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-8"></a>

### Glow

工作流标识 `Glow`　·　菜单 `image/HakuImg`

![Glow · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `glow_mode` | `COMBO` | 下拉选项 |
| 必填 | `blur` | `INT` | 2 ～ 128 |
| 必填 | `strength` | `FLOAT` | 0 ～ 1 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-9"></a>

### InOutPaint

工作流标识 `InOutPaint`　·　菜单 `image/HakuImg`

![InOutPaint · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `width` | `INT` | 整数 |
| 必填 | `height` | `INT` | 整数 |
| 必填 | `align_top` | `INT` | 整数 |
| 必填 | `align_left` | `INT` | 整数 |
| 必填 | `align_bottom` | `INT` | 整数 |
| 必填 | `align_right` | `INT` | 整数 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-10"></a>

### LenDistortion

工作流标识 `LenDistortion`　·　菜单 `image/HakuImg`

![LenDistortion · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `lens_distortion_k1` | `FLOAT` | -1 ～ 1 |
| 必填 | `lens_distortion_k2` | `FLOAT` | -1 ～ 1 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
