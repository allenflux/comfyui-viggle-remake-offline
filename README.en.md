# Viggle Remake

[简体中文](README.md) · English

## About

Prepare character replacement for Viggle Remake from a source clip and reference images. Control keyframe timing, prefix frames, and starting noise.

**Features**

- Source video conditioning with four reference images and audio
- Adjustable cutoff for keyframe guidance with `keyframe_until`
- Configurable prefix frames and insertion point

<a name="catalog"></a>

[Browse all 4 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Replace a character using a reference image</summary>

Nodes · [Viggle Remake Conditioning](docs-en/ports-01.md#node-1) · [Viggle Remake Keyframe Until](docs-en/ports-01.md#node-2)

![Replace a character using a reference image (Chinese diagram)](docs-cn/art/workflow.svg)

![Viggle Remake Conditioning wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [Viggle Remake Conditioning](docs-en/ports-01.md#node-1).

1. Prepare source footage and a reference.
2. Encode character and scene conditions.
3. Set the keyframe cutoff.
4. Sample and review the character’s motion.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-viggle-remake-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Viggle Remake Conditioning`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
