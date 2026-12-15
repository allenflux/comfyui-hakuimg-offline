# HakuImg

简体中文 · [English](README.en.md)

## 简介

对图片进行曲线调色、柔光、移轴、镜头畸变或像素化处理。

**主要功能**

- 分别调整整体亮度与 RGB 各通道曲线
- 提供柔光、移轴和镜头畸变效果
- 保存图片时写入自定义 EXIF 字段

<a name="catalog"></a>

[查看全部 18 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>调整明暗曲线并保存拍摄信息</summary>

用曲线分别调整暗部和高光，再按画面需要添加柔光、移轴或镜头畸变。保存前可填写自定义 EXIF 字段，将创作信息一起写入成图。

相关节点　[Curve](docs-cn/ports-01.md#node-5) · [CustomExif](docs-cn/ports-01.md#node-6) · [SaveImageWithCustomExif](docs-cn/ports-02.md#node-16)

![调整明暗曲线并保存拍摄信息](docs-cn/art/workflow.svg)

![Curve 接线图](docs-cn/art/node-005.svg)

</details>

<details>
<summary>垂直翻转图像</summary>

将 `axis` 设为 `vertical`，上下翻转一张纯色图。

示例节点　[Flip](docs-cn/ports-01.md#node-7)

![垂直翻转图像](docs-cn/art/node-007.svg)

</details>

<details>
<summary>混合两幅插画</summary>

![混合两幅插画](assets/BlendImage.jpg)

</details>

<details>
<summary>将彩色插画转换为线稿</summary>

![将彩色插画转换为线稿](assets/Sketch.jpg)

</details>

## ComfyUI 工作流

[垂直翻转图像 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/041-haku-flip.json)

预览图尺寸应为 `96 × 64` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-hakuimg-offline@1.1.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Curve`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
