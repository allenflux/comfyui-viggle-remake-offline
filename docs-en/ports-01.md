# Viggle Remake · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Viggle Remake Conditioning](#node-1) | `RemakeConditioning` | 9 / 4 | `CONDITIONING` · `LATENT` |
| [Viggle Remake Keyframe Until](#node-2) | `RemakeKeyframeUntil` | 2 / 0 | `MODEL` |
| [Viggle Remake Noise](#node-3) | `RemakeNoise` | 2 / 0 | `NOISE` |
| [Viggle Remake Prefix](#node-4) | `RemakePrefix` | 5 / 0 | `LATENT` |

<a name="node-1"></a>

### Viggle Remake Conditioning

Workflow ID `RemakeConditioning` · Menu `Viggle Remake`

![Viggle Remake Conditioning · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip` | `CLIP` | Text encoder |
| Required | `vae` | `VAE` | VAE |
| Required | `audio_vae` | `VAE` | VAE |
| Required | `source` | `IMAGE` | Image batch |
| Required | `prompt` | `STRING` | Text |
| Required | `ref_1` | `IMAGE` | Image batch |
| Required | `pins` | `STRING` | Text |
| Required | `frames` | `INT` | 90 to 345 |
| Required | `short_edge` | `INT` | 480 to 736 |
| Optional | `audio` | `AUDIO` | Audio |
| Optional | `ref_2` | `IMAGE` | Image batch |
| Optional | `ref_3` | `IMAGE` | Image batch |
| Optional | `ref_4` | `IMAGE` | Image batch |
| Output 1 | `positive` | `CONDITIONING` | Conditioning |
| Output 2 | `latent` | `LATENT` | Latent samples |

<a name="node-2"></a>

### Viggle Remake Keyframe Until

Workflow ID `RemakeKeyframeUntil` · Menu `Viggle Remake`

![Viggle Remake Keyframe Until · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `keyframe_until` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-3"></a>

### Viggle Remake Noise

Workflow ID `RemakeNoise` · Menu `Viggle Remake`

![Viggle Remake Noise · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `positive` | `CONDITIONING` | Conditioning |
| Required | `seed` | `INT` | Integer |
| Output 1 | `NOISE` | `NOISE` | — |

<a name="node-4"></a>

### Viggle Remake Prefix

Workflow ID `RemakePrefix` · Menu `Viggle Remake`

![Viggle Remake Prefix · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `vae` | `VAE` | VAE |
| Required | `latent` | `LATENT` | Latent samples |
| Required | `prefix` | `IMAGE` | Image batch |
| Required | `prefix_frames` | `INT` | 17 to 323 |
| Required | `prefix_at` | `INT` | -1 to 100000 |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

[Node index](nodes.md)
