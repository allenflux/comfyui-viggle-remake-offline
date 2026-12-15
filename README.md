# Viggle Remake

简体中文 · [English](README.en.md)

## 简介

为 Viggle Remake 人物替换准备源视频与参考图条件。

**主要功能**

- 可同时使用源视频、四张参考图和音频
- 通过 `keyframe_until` 限定关键帧的作用范围
- 自定义前缀帧及插入位置

<a name="catalog"></a>

[查看全部 4 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>用参考图替换视频人物</summary>

相关节点　[Viggle Remake Conditioning](docs-cn/ports-01.md#node-1) · [Viggle Remake Keyframe Until](docs-cn/ports-01.md#node-2)

![用参考图替换视频人物](docs-cn/art/workflow.svg)

![Viggle Remake Conditioning 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [Viggle Remake Conditioning](docs-cn/ports-01.md#node-1)。

用原片提供动作和场景，用参考图指定替换后的人物外观。调整关键帧的作用范围，再比较同一动作下角色特征与原片姿态的保持情况。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-viggle-remake-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Viggle Remake Conditioning`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-viggle-remake-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-Viggle-Remake](https://huggingface.co/Viggle/Viggle-Remake) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`4` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
