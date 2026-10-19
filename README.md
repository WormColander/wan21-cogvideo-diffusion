# Open-Weights Diffusion Video Generation with Wan 2.1, CogVideoX & ComfyUI

Open-Weights Diffusion Video Generation with Wan 2.1, CogVideoX & ComfyUI — production Agent Skills (wan-2-1-video-gen, cogvideox-inference, comfyui-video-workflow, ai-video-gen-kit, video) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `WormColander/wan21-cogvideo-diffusion`
- **Skills**: 9 domain-native Agent Skills
- **Stacks**: CSS / Compositor-Only Keyframes, @property Tokens & Scroll View Timelines (1), FFmpeg / Multi-Rendition fMP4 HLS ABR Ladder, BT.709 Color & EBU R128 Loudness (1), JSON / ComfyUI API Prompt Graph, Tiled VAE Decode & VideoHelperSuite Export (1), Python / Diffusers CogVideoXPipeline, 3D-VAE Slicing & CPU Offload (1), Python / Diffusers WanPipeline, FP32 AutoencoderKLWan & Flow-Shift Scheduling (1), Python / FFmpeg 9:16 Vertical Reframing, EMA Pan Smoothing & Safe-Zone Guards (1), Python / Faster-Whisper VAD Word Timestamps & ASS Karaoke Subtitle Builder (1), Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing (1), TypeScript / Remotion 4 Compositions, Spring Kinematics & calculateMetadata (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add WormColander/wan21-cogvideo-diffusion
```

List available skills or install specific skills selectively:

```bash
npx skills add WormColander/wan21-cogvideo-diffusion --list
npx skills add WormColander/wan21-cogvideo-diffusion --skill wan-2-1-video-gen
npx skills add WormColander/wan21-cogvideo-diffusion --skill wan-2-1-video-gen --skill cogvideox-inference
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`wan-2-1-video-gen`](./skills/wan-2-1-video-gen/SKILL.md) | Wan 2.1 Video Gen | Diffusion Video Models | Python / Diffusers WanPipeline, FP32 AutoencoderKLWan & Flow-Shift Scheduling | [`check-wan-2-1-video-gen.mjs`](./skills/wan-2-1-video-gen/scripts/check-wan-2-1-video-gen.mjs) | `npx skills add WormColander/wan21-cogvideo-diffusion --skill wan-2-1-video-gen` |
| 2 | [`cogvideox-inference`](./skills/cogvideox-inference/SKILL.md) | CogVideoX Inference | Diffusion Video Models | Python / Diffusers CogVideoXPipeline, 3D-VAE Slicing & CPU Offload | [`check-cogvideox-inference.mjs`](./skills/cogvideox-inference/scripts/check-cogvideox-inference.mjs) | `npx skills add WormColander/wan21-cogvideo-diffusion --skill cogvideox-inference` |
| 3 | [`comfyui-video-workflow`](./skills/comfyui-video-workflow/SKILL.md) | ComfyUI Video Workflow | Diffusion Video Models | JSON / ComfyUI API Prompt Graph, Tiled VAE Decode & VideoHelperSuite Export | [`check-comfyui-video-workflow.mjs`](./skills/comfyui-video-workflow/scripts/check-comfyui-video-workflow.mjs) | `npx skills add WormColander/wan21-cogvideo-diffusion --skill comfyui-video-workflow` |
| 4 | [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | AI Video Gen Kit | AI Video Generation | Python / Multi-Backend Diffusion Video Pipelines, Shot Continuity & FFmpeg Muxing | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx skills add WormColander/wan21-cogvideo-diffusion --skill ai-video-gen-kit` |
| 5 | [`video`](./skills/video/SKILL.md) | Video | Video Generation And Editing | FFmpeg / Multi-Rendition fMP4 HLS ABR Ladder, BT.709 Color & EBU R128 Loudness | [`check-video.mjs`](./skills/video/scripts/check-video.mjs) | `npx skills add WormColander/wan21-cogvideo-diffusion --skill video` |
| 6 | [`remotion`](./skills/remotion/SKILL.md) | Remotion | Programmatic Video Rendering | TypeScript / Remotion 4 Compositions, Spring Kinematics & calculateMetadata | [`check-remotion.mjs`](./skills/remotion/scripts/check-remotion.mjs) | `npx skills add WormColander/wan21-cogvideo-diffusion --skill remotion` |
| 7 | [`animation`](./skills/animation/SKILL.md) | Animation | Motion And Animation | CSS / Compositor-Only Keyframes, @property Tokens & Scroll View Timelines | [`check-animation.mjs`](./skills/animation/scripts/check-animation.mjs) | `npx skills add WormColander/wan21-cogvideo-diffusion --skill animation` |
| 8 | [`youtube-shorts-crop`](./skills/youtube-shorts-crop/SKILL.md) | YouTube Shorts Crop | Short Form Video Pipelines | Python / FFmpeg 9:16 Vertical Reframing, EMA Pan Smoothing & Safe-Zone Guards | [`check-youtube-shorts-crop.mjs`](./skills/youtube-shorts-crop/scripts/check-youtube-shorts-crop.mjs) | `npx skills add WormColander/wan21-cogvideo-diffusion --skill youtube-shorts-crop` |
| 9 | [`whisper-auto-captions`](./skills/whisper-auto-captions/SKILL.md) | Whisper Auto Captions | Audio Speech And Music AI | Python / Faster-Whisper VAD Word Timestamps & ASS Karaoke Subtitle Builder | [`check-whisper-auto-captions.mjs`](./skills/whisper-auto-captions/scripts/check-whisper-auto-captions.mjs) | `npx skills add WormColander/wan21-cogvideo-diffusion --skill whisper-auto-captions` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`wan-2-1-video-gen`](./skills/wan-2-1-video-gen/SKILL.md) | Production Wan2.1 (1.3B and 14B) flow-matching video generation engineering covering resolution-matched `flow_shift` UniPC scheduling, FP32 3D-VAE color fidelity, `4n + 1` frame invariants, and VRAM offload hygiene. | [Architecture](./skills/wan-2-1-video-gen/references/architecture-rules.md) · [Checklist](./skills/wan-2-1-video-gen/references/verification-checklist.md) |
| [`cogvideox-inference`](./skills/cogvideox-inference/SKILL.md) | Production CogVideoX text-to-video and image-to-video inference engineering covering `4k + 1` frame-count invariants, `bfloat16` precision, `CogVideoXDPMScheduler`, 3D-VAE tiling/slicing, and deterministic CUDA teardown. | [Architecture](./skills/cogvideox-inference/references/architecture-rules.md) · [Checklist](./skills/cogvideox-inference/references/verification-checklist.md) |
| [`comfyui-video-workflow`](./skills/comfyui-video-workflow/SKILL.md) | Production headless ComfyUI video generation workflows using strict API-format JSON graphs, pinned checkpoint/sampler seeds, VRAM-safe `VAEDecodeTiled`, and deterministic VideoHelperSuite MP4 assembly. | [Architecture](./skills/comfyui-video-workflow/references/architecture-rules.md) · [Checklist](./skills/comfyui-video-workflow/references/verification-checklist.md) |
| [`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md) | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V adapters with pinned seeds, VRAM isolation, and atomic FFmpeg concat mastering. | [Architecture](./skills/ai-video-gen-kit/references/architecture-rules.md) · [Checklist](./skills/ai-video-gen-kit/references/verification-checklist.md) |
| [`video`](./skills/video/SKILL.md) | Production FFmpeg video transcoding and streaming packaging covering GOP-aligned ABR ladders, explicit BT.709 color-space signaling, EBU R128 loudness normalization, and fragmented MP4 HLS output. | [Architecture](./skills/video/references/architecture-rules.md) · [Checklist](./skills/video/references/verification-checklist.md) |
| [`remotion`](./skills/remotion/SKILL.md) | Production Remotion programmatic video engineering covering deterministic frame-driven motion, clamped spring interpolation, dynamic `calculateMetadata` duration sizing, and zero-flicker asset preloading. | [Architecture](./skills/remotion/references/architecture-rules.md) · [Checklist](./skills/remotion/references/verification-checklist.md) |
| [`animation`](./skills/animation/SKILL.md) | Production UI and motion-graphics animation engineering enforcing compositor-only `transform`/`opacity` keyframes, physics-calibrated `linear()` spring curves, scroll-driven timelines, and reduced-motion accessibility. | [Architecture](./skills/animation/references/architecture-rules.md) · [Checklist](./skills/animation/references/verification-checklist.md) |
| [`youtube-shorts-crop`](./skills/youtube-shorts-crop/SKILL.md) | Production 16:9-to-9:16 vertical video reframing for YouTube Shorts, Reels, and TikTok covering hysteresis-smoothed active-speaker tracking, velocity-clamped panning, even-pixel crop bounds, and UI safe zones. | [Architecture](./skills/youtube-shorts-crop/references/architecture-rules.md) · [Checklist](./skills/youtube-shorts-crop/references/verification-checklist.md) |
| [`whisper-auto-captions`](./skills/whisper-auto-captions/SKILL.md) | Production automatic speech captioning using Faster-Whisper Silero VAD, word-level timestamp alignment, mobile-safe line-wrap grouping, ASS override sanitization, and karaoke `\kf` subtitle generation. | [Architecture](./skills/whisper-auto-captions/references/architecture-rules.md) · [Checklist](./skills/whisper-auto-captions/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
wan21-cogvideo-diffusion/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── wan-2-1-video-gen/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-wan-2-1-video-gen.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/wan-2-1-video-gen/scripts/check-wan-2-1-video-gen.mjs
node skills/wan-2-1-video-gen/scripts/check-wan-2-1-video-gen.mjs --json --cwd .
node skills/wan-2-1-video-gen/scripts/check-wan-2-1-video-gen.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Worm Colander. See [LICENSE](./LICENSE).
