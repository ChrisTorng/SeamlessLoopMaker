# SeamlessLoopMaker

![Project preview](docs/project-preview.webp)

Actual CLI run and timeline preview with a generated silent animation.

Turn short videos into seamless loops, especially animated projection backgrounds. Preserves the source span where possible, trims only as needed, and verifies the encoded seam using visual and motion metrics. Audio is crossfaded by default (qsin); video uses linear blending.

## Requirements

Windows, Python 3.11+ and FFmpeg/FFprobe on PATH.

```powershell
py -m pip install -r requirements.txt
py seamless_loop.py input.mp4
py seamless_loop.py input.mp4 --preview-repeats 3 --preview-timeline
```

The first command produces `input_loop.mp4` and `input_loop.json`; the second also produces a repeated seam-check preview with a transparent moving timeline **inside the original frame**. Timeline alone defaults to three repeats. The printed edit summary and JSON record trimming, transition duration, final cycle duration, encoded seam verification and retries.

| Option | Purpose |
| --- | --- |
| `--mute` | Remove audio. |
| `--transition auto` or `--transition 0.5` | Automatically select or fix overlap duration. |
| `--small-trim-ratio 0.05` | Set minimal-trim search range. |
| `--min-duration-ratio 0.85 --max-duration-ratio 0.99` | Fallback span limits. |
| `--report result.json` | Change report path. |

The overlap makes the output cycle shorter than the source by the transition duration even when no source frames are discarded. Broader SSIM/optical-flow search is used only if full-span and minimal-trim candidates fail.

[MIT License](LICENSE).
