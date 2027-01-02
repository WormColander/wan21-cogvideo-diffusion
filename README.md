# Wan21 Cogvideo Diffusion

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-WormColander%2Fwan21-cogvideo-diffusion-0A66C2?logo=github)](https://skills.sh/WormColander/wan21-cogvideo-diffusion)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/WormColander/wan21-cogvideo-diffusion)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/WormColander/wan21-cogvideo-diffusion)

Production-ready AI coding agent skills for **Wan21 Cogvideo Diffusion** (`wan-2-1-video-gen`, `cogvideox-inference`, `comfyui-video-workflow`, `ai-video-gen-kit`, `video`, `remotion`, `animation`, `youtube-shorts-crop`, `whisper-auto-captions`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add WormColander/wan21-cogvideo-diffusion@wan-2-1-video-gen -y && node .agents/skills/wan-2-1-video-gen/scripts/check-wan-2-1-video-gen.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add WormColander/wan21-cogvideo-diffusion -y && node .agents/skills/wan-2-1-video-gen/scripts/check-wan-2-1-video-gen.mjs --json
npx -y skills add WormColander/wan21-cogvideo-diffusion --skill wan-2-1-video-gen --skill cogvideox-inference -y && node .agents/skills/wan-2-1-video-gen/scripts/check-wan-2-1-video-gen.mjs --json
```

## Included Skills (9)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`wan-2-1-video-gen`](./skills/wan-2-1-video-gen/SKILL.md)** | Diffusion Video Models | [`check-wan-2-1-video-gen.mjs`](./skills/wan-2-1-video-gen/scripts/check-wan-2-1-video-gen.mjs) | `npx -y skills add WormColander/wan21-cogvideo-diffusion@wan-2-1-video-gen -y && node .agents/skills/wan-2-1-video-gen/scripts/check-wan-2-1-video-gen.mjs --json` | Production Wan2.1 (1.3B and 14B) flow-matching video generation engineering covering resolution-matched `flow_shift... |
| 2 | **[`cogvideox-inference`](./skills/cogvideox-inference/SKILL.md)** | Diffusion Video Models | [`check-cogvideox-inference.mjs`](./skills/cogvideox-inference/scripts/check-cogvideox-inference.mjs) | `npx -y skills add WormColander/wan21-cogvideo-diffusion@cogvideox-inference -y && node .agents/skills/cogvideox-inference/scripts/check-cogvideox-inference.mjs --json` | Production CogVideoX text-to-video and image-to-video inference engineering covering `4k + 1` frame-count invariant... |
| 3 | **[`comfyui-video-workflow`](./skills/comfyui-video-workflow/SKILL.md)** | Diffusion Video Models | [`check-comfyui-video-workflow.mjs`](./skills/comfyui-video-workflow/scripts/check-comfyui-video-workflow.mjs) | `npx -y skills add WormColander/wan21-cogvideo-diffusion@comfyui-video-workflow -y && node .agents/skills/comfyui-video-workflow/scripts/check-comfyui-video-workflow.mjs --json` | Production headless ComfyUI video generation workflows using strict API-format JSON graphs, pinned checkpoint/sampl... |
| 4 | **[`ai-video-gen-kit`](./skills/ai-video-gen-kit/SKILL.md)** | AI Video Generation | [`check-ai-video-gen-kit.mjs`](./skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs) | `npx -y skills add WormColander/wan21-cogvideo-diffusion@ai-video-gen-kit -y && node .agents/skills/ai-video-gen-kit/scripts/check-ai-video-gen-kit.mjs --json` | Production AI video generation kit orchestrating multi-shot diffusion storyboards across Wan, CogVideoX, and I2V ad... |
| 5 | **[`video`](./skills/video/SKILL.md)** | Video Generation And Editing | [`check-video.mjs`](./skills/video/scripts/check-video.mjs) | `npx -y skills add WormColander/wan21-cogvideo-diffusion@video -y && node .agents/skills/video/scripts/check-video.mjs --json` | Production FFmpeg video transcoding and streaming packaging covering GOP-aligned ABR ladders, explicit BT.709 color... |
| 6 | **[`remotion`](./skills/remotion/SKILL.md)** | Programmatic Video Rendering | [`check-remotion.mjs`](./skills/remotion/scripts/check-remotion.mjs) | `npx -y skills add WormColander/wan21-cogvideo-diffusion@remotion -y && node .agents/skills/remotion/scripts/check-remotion.mjs --json` | Production Remotion programmatic video engineering covering deterministic frame-driven motion, clamped spring inter... |
| 7 | **[`animation`](./skills/animation/SKILL.md)** | Motion And Animation | [`check-animation.mjs`](./skills/animation/scripts/check-animation.mjs) | `npx -y skills add WormColander/wan21-cogvideo-diffusion@animation -y && node .agents/skills/animation/scripts/check-animation.mjs --json` | Production UI and motion-graphics animation engineering enforcing compositor-only `transform`/`opacity` keyframes, ... |
| 8 | **[`youtube-shorts-crop`](./skills/youtube-shorts-crop/SKILL.md)** | Short Form Video Pipelines | [`check-youtube-shorts-crop.mjs`](./skills/youtube-shorts-crop/scripts/check-youtube-shorts-crop.mjs) | `npx -y skills add WormColander/wan21-cogvideo-diffusion@youtube-shorts-crop -y && node .agents/skills/youtube-shorts-crop/scripts/check-youtube-shorts-crop.mjs --json` | Production 16:9-to-9:16 vertical video reframing for YouTube Shorts, Reels, and TikTok covering hysteresis-smoothed... |
| 9 | **[`whisper-auto-captions`](./skills/whisper-auto-captions/SKILL.md)** | Audio Speech And Music AI | [`check-whisper-auto-captions.mjs`](./skills/whisper-auto-captions/scripts/check-whisper-auto-captions.mjs) | `npx -y skills add WormColander/wan21-cogvideo-diffusion@whisper-auto-captions -y && node .agents/skills/whisper-auto-captions/scripts/check-whisper-auto-captions.mjs --json` | Production automatic speech captioning using Faster-Whisper Silero VAD, word-level timestamp alignment, mobile-safe... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/wan-2-1-video-gen/scripts/check-wan-2-1-video-gen.mjs --json
node skills/wan-2-1-video-gen/scripts/check-wan-2-1-video-gen.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
