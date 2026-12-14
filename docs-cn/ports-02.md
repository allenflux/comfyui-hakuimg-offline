# HakuImg · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [LicykStyle](#node-11) | `LicykStyle` | 18 / 0 | `IMAGE` |
| [OutlineExpansion](#node-12) | `OutlineExpansion` | 4 / 0 | `IMAGE` |
| [Pixelize](#node-13) | `Pixelize` | 8 / 0 | `IMAGE` |
| [PixelOE](#node-14) | `PixelOE` | 10 / 0 | `IMAGE` |
| [PreResize](#node-15) | `PreResize` | 4 / 0 | `IMAGE` |
| [SaveImageWithCustomExif](#node-16) | `SaveImageWithCustomExif` | 2 / 0 | 执行终点 |
| [Sketch](#node-17) | `Sketch` | 9 / 0 | `IMAGE` |
| [TiltShift](#node-18) | `TiltShift` | 3 / 0 | `IMAGE` |

<a name="node-11"></a>

### LicykStyle

工作流标识 `LicykStyle`　·　菜单 `image/HakuImg`

![LicykStyle · 接线图](art/node-011.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `noise_strength` | `FLOAT` | 0 ～ 1 |
| 必填 | `noise_r` | `INT` | 0 ～ 255 |
| 必填 | `noise_g` | `INT` | 0 ～ 255 |
| 必填 | `noise_b` | `INT` | 0 ～ 255 |
| 必填 | `offset_percentage` | `INT` | 0 ～ 100 |
| 必填 | `opacity` | `INT` | 0 ～ 255 |
| 必填 | `chromatic_strength` | `FLOAT` | 0 ～ 1 |
| 必填 | `chromatic_blur` | `BOOLEAN` | 布尔值 |
| 必填 | `glow_strength` | `FLOAT` | 0 ～ 2 |
| 必填 | `glow_threshold` | `FLOAT` | 0 ～ 1 |
| 必填 | `glow_radius` | `FLOAT` | 0.5 ～ 10 |
| 必填 | `glow_r` | `INT` | 0 ～ 255 |
| 必填 | `glow_g` | `INT` | 0 ～ 255 |
| 必填 | `glow_b` | `INT` | 0 ～ 255 |
| 必填 | `glow_soft_focus` | `FLOAT` | 0 ～ 1 |
| 必填 | `glow_edge_softness` | `FLOAT` | 0 ～ 1 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-12"></a>

### OutlineExpansion

工作流标识 `OutlineExpansion`　·　菜单 `image/HakuImg`

![OutlineExpansion · 接线图](art/node-012.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `img` | `IMAGE` | 图像批次 |
| 必填 | `pixel_size` | `INT` | 1 ～ 32 |
| 必填 | `thickness` | `INT` | 1 ～ 6 |
| 必填 | `device` | `COMBO` | 下拉选项 |
| 输出 1 | `oe_image` | `IMAGE` | 图像批次 |
| 输出 2 | `oe_weight` | `IMAGE` | 图像批次 |

<a name="node-13"></a>

### Pixelize

工作流标识 `Pixelize`　·　菜单 `image/HakuImg`

![Pixelize · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `colors` | `INT` | 2 ～ 256 |
| 必填 | `dot_size` | `INT` | 1 ～ 32 |
| 必填 | `outline` | `INT` | 0 ～ 10 |
| 必填 | `smooth` | `INT` | 0 ～ 10 |
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `precise` | `INT` | 0 ～ 1024 |
| 必填 | `resize` | `BOOLEAN` | 布尔值 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-14"></a>

### PixelOE

工作流标识 `PixelOE`　·　菜单 `image/HakuImg`

![PixelOE · 接线图](art/node-014.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `pixel_size` | `INT` | 1 ～ 32 |
| 必填 | `thickness` | `INT` | 0 ～ 6 |
| 必填 | `img` | `IMAGE` | 图像批次 |
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `color_quant` | `BOOLEAN` | 布尔值 |
| 必填 | `no_post_upscale` | `BOOLEAN` | 布尔值 |
| 必填 | `num_colors` | `INT` | 2 ～ 256 |
| 必填 | `quant_mode` | `COMBO` | 下拉选项 |
| 必填 | `dither_mode` | `COMBO` | 下拉选项 |
| 必填 | `device` | `COMBO` | 下拉选项 |
| 输出 1 | `pixel_image` | `IMAGE` | 图像批次 |
| 输出 2 | `oe_image` | `IMAGE` | 图像批次 |
| 输出 3 | `oe_weight` | `IMAGE` | 图像批次 |

<a name="node-15"></a>

### PreResize

工作流标识 `PreResize`　·　菜单 `image/HakuImg`

![PreResize · 接线图](art/node-015.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `img` | `IMAGE` | 图像批次 |
| 必填 | `target_pixels` | `INT` | 1 ～ 1024 |
| 必填 | `pixel_size` | `INT` | 1 ～ 32 |
| 必填 | `device` | `COMBO` | 下拉选项 |
| 输出 1 | `img` | `IMAGE` | 图像批次 |

<a name="node-16"></a>

### SaveImageWithCustomExif

工作流标识 `SaveImageWithCustomExif`　·　菜单 `image/HakuImg`

![SaveImageWithCustomExif · 接线图](art/node-016.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `filename_prefix` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-17"></a>

### Sketch

工作流标识 `Sketch`　·　菜单 `image/HakuImg`

![Sketch · 接线图](art/node-017.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `kernel_size` | `INT` | 0 ～ 25 |
| 必填 | `sigma` | `FLOAT` | 1 ～ 5 |
| 必填 | `k_sigma` | `FLOAT` | 1 ～ 5 |
| 必填 | `epsilon` | `FLOAT` | -0.2 ～ 0.2 |
| 必填 | `phi` | `FLOAT` | 1 ～ 50 |
| 必填 | `gamma` | `FLOAT` | 0.75 ～ 1 |
| 必填 | `color_mode` | `COMBO` | 下拉选项 |
| 必填 | `scale` | `BOOLEAN` | 布尔值 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-18"></a>

### TiltShift

工作流标识 `TiltShift`　·　菜单 `image/HakuImg`

![TiltShift · 接线图](art/node-018.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `tilt_shift_focus_ratio` | `FLOAT` | -3 ～ 3 |
| 必填 | `tilt_shift_dof` | `INT` | 10 ～ 100 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)
