# Mission 2: Subtitling *Tears of Steel* (EN → EL)

Greek subtitles for the short film *Tears of Steel*, for the fictional streaming client **Nebula Stream**, following the Netflix Greek Timed Text Style Guide.

![Greek subtitle on screen](screenshot.png)

*Tears of Steel* (CC) Blender Foundation | mango.blender.org, licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

## The brief

- **Source:** English dialogue file `TOS-en.srt` (76 subtitles; dialogue from 00:00:23 to 00:09:27 in a 12-minute film).
- **Target:** Greek subtitles for streaming, including forced narratives (on-screen text).
- **Limits:** max 42 characters per line, max 2 lines, max 17 characters per second, min duration 833 ms, max duration 7 s, min gap 83 ms (2 frames).
- **Rules:** `01-terminology/style-guide.md`, section 7.

## Tools

| Tool | Used for |
|---|---|
| Trados Studio 2026 | Translation, translation memory, termbase, QA (QA Checker, Tag Verifier, Terminology Verifier) |
| Studio Subtitling (RWS AppStore) | Live subtitle checks and video preview inside Trados |
| Subtitle Edit 5.5.0 | Timing against the audio waveform, subtitle QA, forced narratives, positioning |

## Workflow

1. **Set-up in Trados:** project with the client TM and the Mission 1 termbase; file analysis.
2. **Translation** in the Trados Editor, with the video preview.
3. **Condensing** to the reading-speed limit; every non-obvious cut is logged.
4. **QA in Trados:** Verify Files. The Studio Subtitling verifier crashes batch verification in Trados 2026, so the subtitle limits were checked in Subtitle Edit instead (diagnosis in the decision log).
5. **TM update**, then export of the Greek SRT.
6. **Subtitle Edit:** client rules set, error list exported, 9 zero-length gaps fixed, timings adjusted to the speech, remaining lines condensed. Text changes were made in Trados too, so the TM matches the delivered subtitles.
7. **Forced narratives:** on-screen text spotted, translated and timed, and positioned at the top where it overlaps dialogue.
8. **Final QA:** error list exported before and after.

## Results

- **Before:** 31 errors in 24 subtitles (13 reading speed, 18 gaps too short).
- **After:** all remaining reading-speed cases are within the documented tolerance, except one documented exception (a character's name kept at its first mention). The only other entries are two intentional overlaps: a forced narrative at the top while dialogue is at the bottom.

## Files

| File | What it is |
|---|---|
| `TOS-el.srt` | Final Greek subtitles (85: 76 dialogue + 9 forced narratives) |
| `TOS-en.srt` | English source file |
| `decision-log.md` | Translation, condensing, timing and QA decisions, with the reasons |
| `TOS-el-errors.txt` | Subtitle Edit error list before the fixes |
| `TOS-el-errors-after.txt` | Error list after the fixes |
| `TOS-el-errors-final.txt` | Final error list, with forced narratives |
| `verify-files-report.html` | Trados Verify Files report |
| `analysis-report.xlsx` | Trados analysis of the source file |
| `screenshot.png` | A Greek subtitle on screen |

The video file and the Trados working files are not included. The film can be downloaded from mango.blender.org.
