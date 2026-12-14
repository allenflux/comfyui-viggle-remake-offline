# ComfyUI-Viggle-Remake · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Viggle Remake Conditioning](#node-1) | `RemakeConditioning` | 9 / 4 | `CONDITIONING` · `LATENT` |
| [Viggle Remake Keyframe Until](#node-2) | `RemakeKeyframeUntil` | 2 / 0 | `MODEL` |
| [Viggle Remake Noise](#node-3) | `RemakeNoise` | 2 / 0 | `NOISE` |
| [Viggle Remake Prefix](#node-4) | `RemakePrefix` | 5 / 0 | `LATENT` |

<a name="node-1"></a>

### Viggle Remake Conditioning

工作流标识 `RemakeConditioning`　·　菜单 `Viggle Remake`

```mermaid
flowchart LR
    N["Viggle Remake Conditioning"]
    A["clip · CLIP<br/>vae · VAE<br/>audio_vae · VAE<br/>source · IMAGE<br/>另有 5 项"] -->|必填| N
    B["audio · AUDIO<br/>ref_2 · IMAGE<br/>ref_3 · IMAGE<br/>ref_4 · IMAGE"] -->|可选| N
    N -->|输出| Z["positive · CONDITIONING<br/>latent · LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `audio_vae` | `VAE` | 图像编解码器 |
| 必填 | `source` | `IMAGE` | 图像批次 |
| 必填 | `prompt` | `STRING` | 文本 |
| 必填 | `ref_1` | `IMAGE` | 图像批次 |
| 必填 | `pins` | `STRING` | 文本 |
| 必填 | `frames` | `INT` | 90 ～ 345 |
| 必填 | `short_edge` | `INT` | 480 ～ 736 |
| 可选 | `audio` | `AUDIO` | 音频 |
| 可选 | `ref_2` | `IMAGE` | 图像批次 |
| 可选 | `ref_3` | `IMAGE` | 图像批次 |
| 可选 | `ref_4` | `IMAGE` | 图像批次 |
| 输出 1 | `positive` | `CONDITIONING` | 条件数据 |
| 输出 2 | `latent` | `LATENT` | 潜空间样本 |

<a name="node-2"></a>

### Viggle Remake Keyframe Until

工作流标识 `RemakeKeyframeUntil`　·　菜单 `Viggle Remake`

```mermaid
flowchart LR
    N["Viggle Remake Keyframe Until"]
    A["model · MODEL<br/>keyframe_until · FLOAT"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `keyframe_until` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-3"></a>

### Viggle Remake Noise

工作流标识 `RemakeNoise`　·　菜单 `Viggle Remake`

```mermaid
flowchart LR
    N["Viggle Remake Noise"]
    A["positive · CONDITIONING<br/>seed · INT"] -->|必填| N
    N -->|输出| Z["NOISE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `positive` | `CONDITIONING` | 条件数据 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `NOISE` | `NOISE` | — |

<a name="node-4"></a>

### Viggle Remake Prefix

工作流标识 `RemakePrefix`　·　菜单 `Viggle Remake`

```mermaid
flowchart LR
    N["Viggle Remake Prefix"]
    A["vae · VAE<br/>latent · LATENT<br/>prefix · IMAGE<br/>prefix_frames · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `vae` | `VAE` | 图像编解码器 |
| 必填 | `latent` | `LATENT` | 潜空间样本 |
| 必填 | `prefix` | `IMAGE` | 图像批次 |
| 必填 | `prefix_frames` | `INT` | 17 ～ 323 |
| 必填 | `prefix_at` | `INT` | -1 ～ 100000 |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

[返回节点索引](../README.md#catalog)
