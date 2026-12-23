---
name: mmaudio
description: Generate and synchronize short Foley effects or ambient sound with video using MMAudio.
---

Check the intended use first. [MMAudio](https://github.com/hkchengrex/MMAudio) lists CC BY-NC 4.0 for its checkpoints. For commercial work, resolve rights or choose a cleared sound library before generating.

1. Mark the action frame and select a short test clip around it. Describe the object, surface, room and number of impacts. Keep the dialogue track separate.
2. Confirm the upstream environment, available GPU memory and checkpoint availability. Get approval before downloading weights. Run from the complete upstream checkout in a fresh output directory. The [included demo](upstream/demo.py) is a reference.

```sh
python demo.py --duration=8 --video "$CLIP" --output "$OUT" \
  --prompt "A single ceramic cup touches a wooden table gently in a quiet room, no music"
```

3. Omit the video flag for a text-only effect. Locate the generated FLAC, audition it alone and align its transient to the contact frame on a separate track. Trim excess ambience with short fades. Reject extra impacts or unwanted speech.
4. Listen under narration at low volume. Report the file, prompt, time offset and any clipping or sync issues. Preserve the original mix.
