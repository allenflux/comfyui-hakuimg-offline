# ComfyUI-HakuImg · 接线图册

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

```mermaid
flowchart LR
    N["BlendImage"]
    A["images_count · INT<br/>alpha_1 · FLOAT<br/>mask_blur_1 · FLOAT<br/>mask_strength_1 · FLOAT<br/>另有 17 项"] -->|必填| N
    B["bg_color · INT<br/>image_1 · IMAGE<br/>mask_1 · MASK<br/>image_2 · IMAGE<br/>另有 7 项"] -->|可选| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Blur"]
    A["image · IMAGE<br/>blur · INT"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `blur` | `INT` | 0 ～ 128 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### Chromatic

工作流标识 `Chromatic`　·　菜单 `image/HakuImg`

```mermaid
flowchart LR
    N["Chromatic"]
    A["image · IMAGE<br/>strength · FLOAT<br/>blur · BOOLEAN"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `strength` | `FLOAT` | 0 ～ 3 |
| 必填 | `blur` | `BOOLEAN` | 布尔值 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-4"></a>

### Color

工作流标识 `Color`　·　菜单 `image/HakuImg`

```mermaid
flowchart LR
    N["Color"]
    A["image · IMAGE<br/>temperature · INT<br/>hue · INT<br/>brightness · INT<br/>另有 8 项"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Curve"]
    A["image · IMAGE<br/>all_x_point_1 · INT<br/>all_y_point_1 · INT<br/>all_x_point_2 · INT<br/>另有 21 项"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["CustomExif"]
    A["image · IMAGE<br/>custom_exif · STRING"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `custom_exif` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-7"></a>

### Flip

工作流标识 `Flip`　·　菜单 `image/HakuImg`

```mermaid
flowchart LR
    N["Flip"]
    A["image · IMAGE<br/>axis · COMBO"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `axis` | `COMBO` | 下拉选项 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-8"></a>

### Glow

工作流标识 `Glow`　·　菜单 `image/HakuImg`

```mermaid
flowchart LR
    N["Glow"]
    A["image · IMAGE<br/>glow_mode · COMBO<br/>blur · INT<br/>strength · FLOAT"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["InOutPaint"]
    A["image · IMAGE<br/>width · INT<br/>height · INT<br/>align_top · INT<br/>另有 3 项"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["LenDistortion"]
    A["image · IMAGE<br/>lens_distortion_k1 · FLOAT<br/>lens_distortion_k2 · FLOAT"] -->|必填| N
    N -->|输出| Z["image · IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `lens_distortion_k1` | `FLOAT` | -1 ～ 1 |
| 必填 | `lens_distortion_k2` | `FLOAT` | -1 ～ 1 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
