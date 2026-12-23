# Phase 6 QA Report — `Statlas`

## `ffprobe` Verification (`brag-readme.mp4`)
- **Resolution:** `1920×1080`
- **Frame rate:** `30/1`
- **Duration:** `15.000000s`
- **Frames:** `450`
- **Audio present:** `True` (`48000 Hz`)
- **Poster baked into frame 0:** `Yes` (`brag.jpg` overlaid at `n=0`, duration & audio sync preserved)
- **File size (`brag-readme.mp4`):** `0.71 MB` (`< 10 MB` GitHub limit: `PASS`)
- **File size (`teaser.gif`):** `0.64 MB` (`< 10 MB` GitHub limit: `PASS`)

## Phase 6 Rubric (1–10)
| Criterion | Score | Notes |
|---|---:|---|
| Hook | 7/10 | README stack & title hook |
| Clarity | 8/10 | Clear one-line value proposition |
| Specificity | 7/10 | Extracted from README & repo layout |
| Motion | 7/10 | Pure-time-function eased transitions |
| Typography | 9/10 | High-contrast dark theme, crisp sans/mono |
| Sound | 8/10 | 48 kHz original track normalized to -14 LUFS |
| Sharpness | 9/10 | Clean 1080p H.264 `yuv420p` BT.709 encode |

## Remaining Release-Only Items
- 4K60 masters (`brag-4k60-landscape.mp4`, `brag-4k60-vertical.mp4`, `brag-4k60-square.mp4`) are intentionally **not** committed to git to keep the repository small; render and upload to GitHub Releases when publishing.
- `README.md` was **not** modified; use `brag-output/readme-snippet.md` once ready to embed.
