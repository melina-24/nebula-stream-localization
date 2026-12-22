# Decision log – Mission 2: Subtitling *Tears of Steel* (EN → EL)

This log records the translation decisions made while subtitling, and the reasons behind them.
Rules that apply to the whole project are in `01-terminology/style-guide.md` (section 7: Subtitles).

- **Source file:** `TOS-en.srt` (76 subtitles)
- **Trados project:** 88 segments (Trados splits some subtitles into sentences); 87 after segments 6 and 7 were merged
- **Final subtitle file:** `TOS-el.srt` (85 subtitles: 76 dialogue + 9 forced narratives), edited in Subtitle Edit after export from Trados
- **Limits:** max 42 characters per line, max 2 lines, max 17 cps (Netflix Greek Timed Text Style Guide)

Numbers in the *Seg* columns refer to the Trados segments (original numbering). Subtitle numbers in sections 4, 6 and 7 refer to the final `TOS-el.srt`.

---

## 1. Names

| Source | Greek | Reason |
|---|---|---|
| Thom | Τομ | Transliterated by pronunciation (the *h* is silent), as with Thomas → Τόμας. Same naming rule as Mission 1. |
| Celia | Σίλια | Transliterated by the English pronunciation. |
| Barley | Μπάρλεϊ | Established Greek convention for *-ley* names (Στάνλεϊ, Ρίντλεϊ, Μπράντλεϊ). «Μπάρλει» rejected: «ει» is read as one sound, so the form matches neither the spelling nor the convention. |

## 2. Register and tone

Characters address each other with εσύ throughout (style guide, section 2).

| Seg | Source | Greek | Decision and reason |
|---|---|---|---|
| 16 | I heard you guys talking last night. | Άκουσα να μιλάτε χθες το βράδυ. | *You guys* is carried by the plural verb (μιλάτε); no separate pronoun needed. |
| 62 | Cut! | Στοπ! | The word used on Greek film sets. |

## 3. Profanity and insults

| Seg | Source | Greek | Decision and reason |
|---|---|---|---|
| 1, 44 | You're a jerk, Thom. | Είσαι απαράδεκτος, Τομ! | *Jerk* criticises behaviour, not intelligence. «Κόπανος» rejected: harsher than the original and it means *stupid*, which changes what Celia criticises. «Απαράδεκτος» keeps the meaning (behaviour) and the strength (angry, not vulgar) and sounds natural in a Greek argument. Segment 44 repeats the line and reuses this translation for consistency. |
| 57 | …and a dick. | …και κόπανος. | *Dick* is harsher than *jerk*. «Κόπανος», too harsh for *jerk* in segment 1, matches the strength of *dick* here. |
| 27 | Move your asses! | Κουνηθείτε! | «Κουνηθείτε!» is already rude in Greek, so the strength is kept. The literal «Κουνήστε τους κώλους σας!» would add a comic effect that the scene does not have. |

## 4. Condensing (over the limits)

Reading-speed policy: style guide, section 7.

| Seg | Source | Greek | What was cut and why |
|---|---|---|---|
| 2 | Look Celia, we have to follow our passions; | Σίλια, πρέπει να κυνηγάμε<br>ό,τι μας παθιάζει· | «Σίλια» kept: first mention of the character's name, so it introduces her to the viewer. Line break added (CPL). In-time moved from 00:00:25,000 to 00:00:24,600 to match the start of speech (checked by ear against the waveform); out-time kept at 00:00:26,917. Reading speed 18.6 cps, above the tolerance because of the name (style guide, section 7); without «Σίλια» the line would be 15.5 cps. |
| 6–7 | …alright! / Fine! | Το παραδέχομαι! | The 83 ms gap took this 1-second subtitle above the limit. The two segments were merged in Trados into one. «Το παραδέχομαι!» answers Celia's «Γιατί δεν παραδέχεσαι…;» (segment 4) with her own verb, and leads into «Φρίκαρα!». Thom abandons the sentence begun in segment 5 («είναι…»); *alright* is dropped. |
| 8–10 | I'm freaked out! / I have nightmares that I'm being chased… / …by these giant robotic claws of death… | Φρίκαρα!<br>Έχω εφιάλτες ότι με κυνηγάει / μεταλλικός θάνατος! | Segment 10 is a 1-second subtitle. *These*, *giant* and *robotic claws* condensed into «μεταλλικός θάνατος»: keeps the robot threat and the over-the-top horror tone of *claws of death*. Ellipses removed between the two subtitles: the sentence continues with no pause (style guide, section 7). |
| 17 | It's not my fault, you know. | Δεν είναι δικό μου το φταίξιμο. | *You know* dropped (filler). |
| 19 | Of course you're ready, you're a rockstar. | Φυσικά είσαι έτοιμος, ροκ σταρ. | Second «είσαι» dropped; the vocative keeps the compliment. |
| 38 | Be tender to her. | Φέρσου τρυφερά. | *To her* dropped: Celia is on screen, and the lines before (Να τη! / Την αγαπάς.) make clear who is meant. |
| 43, 80, 85 | Memory overwrite in progress! / Memory overwrite, 90%. / Memory overwrite complete! | Αντικατάσταση μνήμης! / Αντικατάσταση, 90% / Μνήμη έτοιμη! | On-screen system messages in 1–1.5-second subtitles. «Αντικατάσταση» (13 characters) leaves almost no room. «Επεγγραφή» rejected: too technical and formal for the register of a sci-fi comedy. 43: *in progress* dropped. 80: «μνήμης» dropped (clear from 43). 85: modulation, process → result («Μνήμη έτοιμη!»). |
| 49–50 | You have your robotics… / …and I just want to be awesome in space. | Εσύ τη ρομποτική… / …εγώ το να είμαι<br>υπέροχος στο διάστημα. | Verbs left out on both sides of the contrast (εσύ… / εγώ…). |
| 56 | Listen Celia, I was young… | Σίλια, ήμουν μικρός… | Correction: «όταν» had been added by mistake. It turned the statement into an unfinished clause (*when I was young…*); the English is a statement, completed in segment 57: *I was young… and a dick.* |
| 70 | I should just crush you. | Πρέπει απλά να σε συνθλίψω. | Correction: «Έπρεπε» (*I should have*) was a tense error; the English is present (*I should*). Corrected in Subtitle Edit and Trados. |
| 58 | But that's no reason to destroy the world. | Μην καταστρέψεις τον κόσμο γι’ αυτό. | Restructured as an imperative; «γι’ αυτό» keeps the link to Thom's excuse in segments 56–57. |
| 59 | Why does he do this? | Τι κάνει; | Shorter question with the same function (1-second subtitle). |
| 73 | Good ad-lib. | Ευφάνταστο! | Compliment kept in one word; «Ωραίος αυτοσχεδιασμός» too long for a 1-second subtitle. |
| 77 | We're out of time! | Τέλος χρόνου! | Short, shouted form, as a film crew would say it. |
| 87 | There's a lesson to be learned from this. | Πήραμε ένα μάθημα<br>μέσα από όλο αυτό. | Impersonal structure replaced with a shorter personal one. |
| 88 | Could'a gone worse. | Γλιτώσαμε. | The literal «Θα μπορούσε να είχε πάει χειρότερα» is 35 characters in a 1-second subtitle. «Γλιτώσαμε» keeps the relieved, ironic tone in one idiomatic word. |

### Timing changes (Subtitle Edit)

Subtitle numbers refer to the final `TOS-el.srt`.

| Subtitle | Change | Reason |
|---|---|---|
| 5, 9, 10, 54, 59, 63, 65, 66, 77 | Out-time shortened by 83 ms | Minimum gap of 2 frames between subtitles (Netflix). The source timings had no gap at these 9 points. |
| 5 | In-time 00:00:25,000 → 00:00:24,600 | Start of speech («Look…»), checked by ear against the waveform. |
| 27 | Out-time 00:03:26,500 → 00:03:26,860 | Reading speed; no shot change, next subtitle starts at 00:03:28,000. |
| 45 | Out-time 00:05:20,000 → 00:05:20,200 | Reading speed; replay of subtitle 5, wording kept identical. |
| 51 | Out-time 00:05:50,000 → 00:05:50,300 | Reading speed; replay of subtitle 7, wording kept identical. |
| 55 | Out-time 00:06:03,000 → 00:06:03,200 | Reading speed. |

### Reading-speed tolerance applied

Accepted under the 2-character tolerance (style guide, section 7): subtitles 7, 11, 24, 27, 49, 78, 79, 84.
Above the tolerance: subtitle 5 only (name kept at first mention; see the table above).

## 5. Humour and wordplay

| Seg | Source | Greek | Decision and reason |
|---|---|---|---|
| 54 | Vivacissimo! | Γεμάτο ζωή! | A single Italian word (a musical term) in the original. Looked up and translated for its meaning in this context, so that Greek viewers understand it. A longer passage in a foreign language would have been left as it is. |
| 71–72 | I'm- / I'm sorry. | Συγ- / Συγγνώμη. | The cut-off word anticipates «Συγγνώμη» in the next subtitle, as *I'm-* does in English. Hyphen kept: the speaker stops in the middle of a word, not in the middle of a sentence; the ellipsis rule (style guide, section 7) applies to sentences. |
| 63–64, 79 | Whoaaa! / RAAAAAAAAH! | ΑΑΑΑΑ! / ΑΑΑΑΑΑΑ! | Screams rendered as Greek letters. |

## 6. Source errors and queries

Problems found in the English source file, as they would be reported to the client.

| Seg | Source | Issue | How it was handled |
|---|---|---|---|
| 11 | "Fourty years later" | Spelling error: *Fourty* → *Forty*. | Reported to the client. |
| 11 | "Fourty years later" | On-screen caption included in the dialogue file, in the same subtitle as Celia's line. | Removed from the dialogue subtitle (now subtitle 12, dialogue only). Added as forced narrative 13, at the top of the screen, because it appears while subtitle 12 is on screen. |
| – | – | The source file contains dialogue only. Other plot-relevant on-screen text (locations, captions) is not included. | Query to the client. Forced narratives created in Subtitle Edit after export (list below). They are not in the translation memory, because they were created outside Trados. |

### On-screen text (forced narratives)

Style: capitals, no accents, no italics; bottom of the screen, or top when a dialogue subtitle is on screen at the same time (style guide, section 7).

| Sub | In → out | English on screen | Greek | Notes |
|---|---|---|---|---|
| 1 | 00:00:01,663 → 00:00:03,984 | Blender Foundation Presents | Η BLENDER FOUNDATION ΠΑΡΟΥΣΙΑΖΕΙ | Opening credit, not plot-relevant; included for completeness, as the first text the viewer sees. Organisation name kept in Latin letters (Netflix Greek guide: international entities are not transliterated). |
| 2 | 00:00:05,152 → 00:00:07,963 | the Mango Open Movie project | ΤΟ ΠΡΟΤΖΕΚΤ MANGO OPEN MOVIE | Credit; included for completeness. Project name kept in Latin letters. |
| 3 | 00:00:19,210 → 00:00:22,083 | This film is supported by / the Netherlands Film Fund | ΜΕ ΤΗΝ ΥΠΟΣΤΗΡΙΞΗ<br>ΤΟΥ NETHERLANDS FILM FUND | Credit; included for completeness. *The* dropped: the fund's name is *Netherlands Film Fund*; the Greek article ΤΟΥ does the same job. |
| 13 | 00:00:42,625 → 00:00:44,668 | 40 YEARS LATER | 40 ΧΡΟΝΙΑ ΜΕΤΑ | Plot-relevant: shows the time jump. Top of the screen (`{\an8}`): overlaps dialogue subtitle 12. |
| 15 | 00:00:54,970 → 00:00:56,970 | SIMULATION READY... | ΠΡΟΣΟΜΟΙΩΣΗ ΕΤΟΙΜΗ | Plot-relevant: on-screen system message. |
| 17 | 00:01:06,083 → 00:01:08,083 | TEARS OF STEEL | ΔΑΚΡΥΑ ΑΠΟ ΑΤΣΑΛΙ | Main title. No official Greek title was found, so the title is translated. |
| 18 | 00:01:19,967 → 00:01:22,106 | ROBOTICIST CREATES KILLER ROBOTS | ΡΟΜΠΟΤΙΣΤΗΣ ΔΗΜΙΟΥΡΓΕΙ ΦΟΝΙΚΑ ΡΟΜΠΟΤ | Newspaper headline, plot-relevant. «Ρομποτιστής» is more general and accurate; «μηχανικός ρομποτικής» or «ειδικός ρομποτικής» would be too specific and possibly inaccurate. The newspaper's name (Dutch) is not translated. |
| 52 | 00:05:53,813 → 00:05:55,917 | CELIA, I LOVE YOUR ROBOT HAND | ΣΙΛΙΑ, ΑΓΑΠΩ ΤΟ ΡΟΜΠΟΤΙΚΟ ΣΟΥ ΧΕΡΙ | Letters in the sky, plot-relevant. Bottom of the screen: the letters are at the top of the picture and no dialogue is on screen. |
| 61 | 00:06:18,572 → 00:06:20,217 | ERROR!!! | ΣΦΑΛΜΑ | Plot-relevant: on-screen system message. Top of the screen (`{\an8}`): overlaps dialogue subtitle 62. |

The two overlaps (13/12 and 61/62) are intentional: narrative at the top, dialogue at the bottom. Subtitle Edit reports them as overlapping; this is expected. After the narratives were added, the file was sorted by start time and renumbered.

## 7. QA results

### Trados Studio: Verify Files

- **Result:** 0 errors, 0 warnings (21 December 2026, 20:26). Report: `verify-files-report.html`.
- **Verifiers run:** QA Checker 3.0, Tag Verifier, Terminology Verifier.
- **Not run: Studio Subtitling (5.0.3.0, RWS AppStore).** Its live checks work in the Editor, but in batch verification it crashes Trados Studio 2026 (19.0.0.3043) with a `NullReferenceException` in `VerifyCPS`, the step that reports a reading-speed problem. The task fails, and the report it leaves is empty, not clean. The verifier was disabled for the batch task, and the subtitle limits are checked in Subtitle Edit instead.

### Translation memory

- **Update Main Translation Memories** (22 December 2026): 88 segments, 41 updated, 47 unchanged, 0 errors.
- Text changes made later in Subtitle Edit (segments 6–7 and 56) were made in Trados too and confirmed, so the TM was updated. All 87 segments match the TM (checked 22 December 2026).
- The TM still holds the earlier separate entries for *…alright!* and *Fine!*; they are valid translations and were kept.
- Forced narratives are created outside Trados, so they are not in the TM.

### Subtitle limits (Subtitle Edit)

- **Rules set:** max 42 characters per line, max 2 lines, max 17 cps, min duration 833 ms, max duration 7,000 ms, min gap 83 ms, dialogue dash without space, all characters counted.
- **Before** (`TOS-el-errors.txt`, 22 December 2026): 31 errors in 24 subtitles (13 reading speed, 18 gap too short).
- **After** (`TOS-el-errors-after.txt`, 22 December 2026): 9 errors in 9 subtitles, all reading speed. Eight are within the tolerance; subtitle 2 (now 5) is the documented exception. No other errors.
- **Final, with forced narratives** (`TOS-el-errors-final.txt`, 22 December 2026): 13 errors in 13 of 85 subtitles: 9 reading speed (8 within the tolerance, subtitle 5 the documented exception) and 4 overlap entries for the 2 intentional overlaps (13/12 and 61/62). No other errors.
