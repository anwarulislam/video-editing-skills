---
name: robust-video-matting
description: Extract a human foreground and alpha matte for compositing text, charts or replacement backgrounds behind a speaker.
---

Use a full [RobustVideoMatting](https://github.com/PeterL1n/RobustVideoMatting) checkout with its inference dependencies and matching model checkpoint. The [CLI source](upstream/inference.py) here documents the flags and requires the rest of the project.

1. Check input frame rate, resolution, duration and rotation. Make a short test copy that includes moving hair or hands. Reserve a new output directory with space for PNG frames.
2. From the upstream checkout, substitute absolute paths and the available device. Use the variant matching the checkpoint.

```sh
python inference.py --variant mobilenetv3 --checkpoint "$CHECKPOINT" \
  --device "$DEVICE" --input-source "$CLIP" --output-type png_sequence \
  --output-composition "$OUT/rgba" --output-alpha "$OUT/alpha"
```

3. Inspect the RGBA sequence on dark and light backgrounds. If fine edges break up, test a higher downsample ratio up to 1. Reduce it if memory runs out. Process frames in order for temporal consistency.
4. For text behind a speaker, stack original video, text, then RGBA foreground. Apply alpha only once. Match source timing, retain original audio and verify the last frame stays in sync. Return frame paths and settings before processing a longer take.
