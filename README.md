# Video editing skills

Ten agent skills from the workflow in Ash Senpai’s **EDIT10** guide. Start with a copy of your footage. Ask for a timecoded edit list before cutting, approve stills before animating, and listen to the dialogue alone before mixing sound.

| # | Skill | What to ask for |
|---|---|---|
| 01 | [Rough Cut](skills/rough-cut) | Find false starts and keep the last complete take. |
| 02 | [Free B-roll](skills/b-roll) | Find three shots of tea being poured and report usage terms. |
| 03 | [Motion Graphics](skills/motion-graphics) | Animate a price chart using the project typeface. |
| 04 | [Storyboard](skills/storyboard) | Preview the cup, costs and profit as three stills. |
| 05 | [HyperFrames](skills/hyperframes) | Render a five-second opening with timed titles. |
| 06 | [OpenScreen Capture](skills/openscreen-capture) | Record a tutorial with pointer tracking. |
| 07 | [Gaze Correction Camera](skills/gaze-correction-cam) | Check live eye contact before recording on macOS. |
| 08 | [Robust Video Matting](skills/robust-video-matting) | Place a chart behind the presenter. |
| 09 | [MMAudio](skills/mmaudio) | Sync one soft tap to the cup touching the table. |
| 10 | [ACE-Step 1.5](skills/acestep) | Generate a quiet instrumental bed for narration. |

## Original contributors

[Matt Penny (@matt-j-penny)](https://github.com/matt-j-penny) created Rough Cut, Free B-roll, Motion Graphics and Storyboard. See [his commits in this repository](https://github.com/anwarulislam/video-editing-skills/commits/main/?author=matt-j-penny) and the [full contributor list with project credits](CONTRIBUTORS.md).

## Use one skill

Clone this repository and review the selected folder. From the clone, copy it into your Claude Code project. Replace the example project path and skill name as needed.

```sh
project=/absolute/path/to/project
skill=rough-cut
mkdir -p "$project/.claude/skills" &&
  test ! -e "$project/.claude/skills/$skill" &&
  cp -R "skills/$skill" "$project/.claude/skills/"
```

The command skips an existing destination. Start a new session in that project. Try “Use rough-cut to list repeated takes in sample.mp4 with timestamps. Wait for my approval before editing.”

Review each skill’s dependencies before running scripts. Apps, models, API services and optional companion skills are separate. OpenScreen needs its capture tools. HyperFrames includes a usage event you can decline. ACE-Step needs its API running. Keep credentials outside version control. Check stock asset and model terms before publishing.

## Credits and reuse

See [contributors and pinned sources](CONTRIBUTORS.md) for all ten imports. Seven skills come directly from upstream. Entries 07–09 pair new instructions with original reference files. The ACE-Step script is marked executable here.

Keep this collection private pending redistribution permission for Matt Penny’s first four projects, which lack an explicit license at the imported revisions. Other imports retain their own license files. MMAudio checkpoint terms differ from its code license.

Rough Cut and Free B-roll bundle their shared ContentAgent reference documents so each folder works independently.
