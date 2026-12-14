# HakuImg

对图片进行曲线调色、柔光、移轴、镜头畸变或像素化处理。需要保留创作信息时，可自定义 EXIF 字段并随成图一起保存。

[节点索引](#catalog)　·　[示例工作流 ↗](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/041-haku-flip.json)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["载入待调色图片"] --> B["调整明暗曲线"] --> C["设置自定义相片信息"] --> D["保存带元数据的成图"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.1.7**　·　**18** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-hakuimg-offline@1.1.7 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **BlendImage**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [BlendImage](docs-cn/ports-01.md#node-1) | `BlendImage` | 21 / 11 | `IMAGE` |
| [Blur](docs-cn/ports-01.md#node-2) | `Blur` | 2 / 0 | `IMAGE` |
| [Chromatic](docs-cn/ports-01.md#node-3) | `Chromatic` | 3 / 0 | `IMAGE` |
| [Color](docs-cn/ports-01.md#node-4) | `Color` | 12 / 0 | `IMAGE` |
| [Curve](docs-cn/ports-01.md#node-5) | `Curve` | 25 / 0 | `IMAGE` |
| [CustomExif](docs-cn/ports-01.md#node-6) | `CustomExif` | 2 / 0 | `IMAGE` |
| [Flip](docs-cn/ports-01.md#node-7) | `Flip` | 2 / 0 | `IMAGE` |
| [Glow](docs-cn/ports-01.md#node-8) | `Glow` | 4 / 0 | `IMAGE` |
| [InOutPaint](docs-cn/ports-01.md#node-9) | `InOutPaint` | 7 / 0 | `IMAGE` |
| [LenDistortion](docs-cn/ports-01.md#node-10) | `LenDistortion` | 3 / 0 | `IMAGE` |
| [LicykStyle](docs-cn/ports-02.md#node-11) | `LicykStyle` | 18 / 0 | `IMAGE` |
| [OutlineExpansion](docs-cn/ports-02.md#node-12) | `OutlineExpansion` | 4 / 0 | `IMAGE` |
| [Pixelize](docs-cn/ports-02.md#node-13) | `Pixelize` | 8 / 0 | `IMAGE` |
| [PixelOE](docs-cn/ports-02.md#node-14) | `PixelOE` | 10 / 0 | `IMAGE` |
| [PreResize](docs-cn/ports-02.md#node-15) | `PreResize` | 4 / 0 | `IMAGE` |
| [SaveImageWithCustomExif](docs-cn/ports-02.md#node-16) | `SaveImageWithCustomExif` | 2 / 0 | 执行终点 |
| [Sketch](docs-cn/ports-02.md#node-17) | `Sketch` | 9 / 0 | `IMAGE` |
| [TiltShift](docs-cn/ports-02.md#node-18) | `TiltShift` | 3 / 0 | `IMAGE` |

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-hakuimg-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-HakuImg](https://github.com/licyk/ComfyUI-HakuImg) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
