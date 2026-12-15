# Viggle Remake · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### Viggle Remake

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Viggle Remake Conditioning](ports-01.md#node-1) | `RemakeConditioning` | 9 / 4 | `CONDITIONING` · `LATENT` |
| [Viggle Remake Keyframe Until](ports-01.md#node-2) | `RemakeKeyframeUntil` | 2 / 0 | `MODEL` |
| [Viggle Remake Noise](ports-01.md#node-3) | `RemakeNoise` | 2 / 0 | `NOISE` |
| [Viggle Remake Prefix](ports-01.md#node-4) | `RemakePrefix` | 5 / 0 | `LATENT` |
