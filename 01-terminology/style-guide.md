# Greek style guide – Nebula Stream (EN → EL)

How Greek text is written for Nebula Stream, across subtitles, the app and marketing texts.
The **termbase** decides *which term* to use; this guide decides *how the text around it is written*.

Points marked **[to confirm]** are open decisions. Points marked **[Mission 2]** or **[Mission 3]** are completed when that mission starts.

---

## 1. Terminology

- Use the approved term from the termbase every time. It exists in two formats with the same content: `termbase/Nebula_Stream_EN-EL.ttb` (used in Trados Studio 2026) and `termbase/Nebula_Stream_EN-EL.sdltb` (MultiTerm and earlier Trados versions).
- Never use a term marked **Forbidden** (e.g. «διαστημική σαπουνόπερα» for *space opera*).
- Names follow the naming rules in `README.md`: characters, robots and ships are transliterated; common words inside names are translated; real astronomical names keep their Greek form.
- A new term that is not in the termbase is added as **Pending** and reviewed before use.

## 2. Register and tone

- **Formal "you" (εσείς)** in every text that addresses the user: «Συνεχίστε», «Συνδεθείτε», «Βαθμολογήστε».
- Tone: friendly, light and a little playful, like the series. Humour is welcome, but clarity comes first in the UI.
- **Subtitles:** characters speak as the scene requires and may address each other with εσύ. The εσείς rule applies to the platform addressing the user, not to dialogue between characters.

## 3. Interface (UI) text

- **Sentence case**: only the first letter is capitalised («Νέες αφίξεις», «Παράλειψη εισαγωγής»).
- **Buttons** use the noun form («Σύνδεση», «Παράλειψη εισαγωγής»).
- **Section titles and prompts** follow established platform usage and may use the imperative («Συνεχίστε να βλέπετε», «Βαθμολογήστε το»).
- **All-caps text** (e.g. labels, tags) drops the accents: «ΕΥΘΡΑΥΣΤΟ», not «ΕΎΘΡΑΥΣΤΟ». The diaeresis stays where needed («ΠΡΟΪΟΝ»).
- No full stop at the end of buttons, menu items or short labels.

## 4. Punctuation

- **Quotation marks:** Greek guillemets «…». For a quotation inside a quotation, use “…” inside «…». **[to confirm]** Subtitles follow their own rule (section 7).
- **Question mark:** the Greek question mark **;** never the English **?**
- **Ano teleia (·):** use where Greek grammar calls for it; do not replace it with a semicolon.
- **Ellipsis:** one character … (not three full stops).
- **Dashes:** an en dash with spaces – for a pause or aside.

## 5. Numbers, dates, time and currency

| Item | Format | Example |
|---|---|---|
| Thousands separator | full stop | 1.000 |
| Decimal separator | comma | 4,5 |
| Date (short) | DD/MM/YYYY | 15/12/2026 |
| Date (long) | day + month in the genitive + year | 15 Δεκεμβρίου 2026 |
| Time | 24-hour clock | 20:30 |
| Currency | amount, space, symbol | 9,99 € |
| Percentage | number + % **[to confirm: with or without a space]** | 15% |

- Episode and season labels follow the termbase: «Κύκλος 2, Επεισόδιο 4».

## 6. Inclusive language

- Prefer neutral forms when addressing the user: «Καλώς ήρθατε» rather than a gendered greeting.
- Avoid the default masculine where a neutral wording exists, e.g. «όσοι παρακολουθούν» → «το κοινό». **[to confirm the preferred approach]**
- Character genders follow the series.

## 7. Subtitles

Limits and conventions follow the [Netflix Greek Timed Text Style Guide](https://partnerhelp.netflixstudios.com/hc/en-us/articles/235511047-Greek-Timed-Text-Style-Guide), the industry reference for Greek streaming subtitles. General principles (synchrony, readability, line breaks) follow the [ESIST Code of Good Subtitling Practice](https://www.esist.org/code-of-good-subtitling-practice/). No official body sets subtitle norms, so each client's style guide applies.

| Rule | Value |
|---|---|
| Characters per line | max 42 |
| Lines per subtitle | max 2; one line when the text fits |
| Reading speed | max 17 characters per second (spaces and punctuation included) |
| Line breaks | by syntactic unit; bottom subtitles shaped as a pyramid (line 2 longer) where the syntax allows |

- **Two speakers in one subtitle:** a hyphen with no space before each line, one speaker per line:
  ```
  -Θα μας λείψετε.
  -Γεια.
  ```
- **Ellipsis:** the single character … ; used for a pause of 2 seconds or more, a hesitation, or an interruption, not when a sentence simply continues into the next subtitle without a pause.
- **Quotation marks (exception to section 4):** double quotes " " with no inner spaces; single quotes ' ' inside them.
- **Numbers (exception to section 5):** one to ten spelled out, 11 and above as numerals; times in dialogue spelled out (*στις τρεις*).
- **Register:** characters use εσύ or εσείς as the scene requires (section 2).
- **Profanity:** never censored. Swearing and insults keep the same strength and intent as the original: not softer, not harsher. Avoid literal translations that change the intensity (Netflix Greek guide, Special Instructions). Censoring or softening only when the client asks for it (e.g. a family version or an auto-playing trailer).
- **Condensing:** when the text is over the limits, cut repetitions, fillers and names of people already on screen, and simplify the syntax; the meaning stays. Exception: a character's name is kept at its first mention, because it introduces the character to the viewer, even if this takes the subtitle above the reading-speed tolerance. Such cases are listed in the decision log.
- **Forced narratives (on-screen text):** subtitle plot-relevant text in the picture (captions, headlines, screens) and the main title; opening credits are also subtitled, for completeness. Capitals, without accents; the diaeresis is kept (ΠΡΩΤΕΪΝΗ). No italics and no quotation marks. Names of international organisations and projects stay in Latin letters. Bottom of the screen by default; top (`{\an8}`) when a dialogue subtitle is on screen at the same time. Never cover the text being translated. Timed to the on-screen text, not to the dialogue.
- **Reading-speed tolerance:** a subtitle may be up to 2 characters longer than its 17 cps limit (limit = duration in seconds × 17; e.g. 1 s → 17 + 2 = 19 characters) where further condensing would harm meaning, tone or naturalness. Anything beyond that is condensed or retimed. Each accepted case is listed in the decision log.

## 8. App strings **[Mission 3]**

To be set when the app localization mission starts:
- placeholders such as `{username}` and `{count}` are never translated or moved outside the sentence;
- Greek plural forms for counts;
- length limits for buttons and notifications.
