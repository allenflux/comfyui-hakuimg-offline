# HakuImg

[简体中文](README.md) · English

## About

Adjust tone curves, apply lens effects and embed custom EXIF fields when saving the finished image.

**Features**

- Edit the master curve and individual RGB curves
- Apply glow, tilt-shift and lens distortion effects
- Embed custom EXIF fields when saving images

<a name="catalog"></a>

[Browse all 18 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Adjust tone curves and save EXIF metadata</summary>

1. Load the source image.
2. Adjust the tone curve.
3. Set custom EXIF fields.
4. Save the image with metadata.

Nodes · [Curve](docs-en/ports-01.md#node-5) · [CustomExif](docs-en/ports-01.md#node-6) · [SaveImageWithCustomExif](docs-en/ports-02.md#node-16)

![Adjust tone curves and save EXIF metadata (Chinese diagram)](docs-cn/art/workflow.svg)

![Curve wiring diagram](docs-cn/art/node-005.svg)

</details>

<details>
<summary>Vertical flip</summary>

The workflow flips a solid image vertically with `axis=vertical`.

Example node · [Flip](docs-en/ports-01.md#node-7)

![Vertical flip](docs-cn/art/node-007.svg)

</details>

<details>
<summary>Blend two illustrations</summary>

![Blend two illustrations](assets/BlendImage.jpg)

</details>

<details>
<summary>Turn a color illustration into line art</summary>

![Turn a color illustration into line art](assets/Sketch.jpg)

</details>

## ComfyUI workflow

[Vertical flip · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/041-haku-flip.json)

The preview should measure `96 × 64` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-hakuimg-offline@1.1.7 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Curve`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
