# Greek style guide – Nebula Stream (EN → EL)

How Greek text is written for Nebula Stream, across subtitles, the app and marketing texts.
The **termbase** decides *which term* to use; this guide decides *how the text around it is written*.

Points marked **[to confirm]** are open decisions. Points marked **[Mission 2]** or **[Mission 3]** are completed when that mission starts.

---

## 1. Terminology

- Use the approved term from the termbase (`termbase/Nebula_Stream_EN-EL.sdltb`) every time.
- Never use a term marked **Forbidden** (e.g. «διαστημική σαπουνόπερα» for *space opera*).
- Names follow the naming rules in `README.md`: characters, robots and ships are transliterated; common words inside names are translated; real astronomical names keep their Greek form.
- A new term that is not in the termbase is added as **Pending** and reviewed before use.

## 2. Register and tone

- **Formal "you" (εσείς)** in every text that addresses the user: «Συνεχίστε», «Συνδεθείτε», «Βαθμολογήστε».
- Tone: friendly, light and a little playful, like the series. Humour is welcome, but clarity comes first in the UI.
- **Subtitles:** characters speak as the scene requires; they may address each other with εσύ. The εσείς rule applies to the platform, not to dialogue between characters. **[to confirm]**

## 3. Interface (UI) text

- **Sentence case**: only the first letter is capitalised («Νέες αφίξεις», «Παράλειψη εισαγωγής»).
- **Buttons** use the noun form («Σύνδεση», «Παράλειψη εισαγωγής»).
- **Section titles and prompts** follow established platform usage and may use the imperative («Συνεχίστε να βλέπετε», «Βαθμολογήστε το»).
- **All-caps text** (e.g. labels, tags) drops the accents: «ΕΥΘΡΑΥΣΤΟ», not «ΕΎΘΡΑΥΣΤΟ». The diaeresis stays where needed («ΠΡΟΪΟΝ»).
- No full stop at the end of buttons, menu items or short labels.

## 4. Punctuation

- **Quotation marks:** Greek guillemets «…». For a quotation inside a quotation, use “…” inside «…». **[to confirm]**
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

## 7. Subtitles **[Mission 2]**

To be set when the subtitling mission starts, checked against a published Greek subtitling guide:
- maximum characters per line;
- maximum lines per subtitle;
- reading speed (characters per second);
- how to handle songs, on-screen text and speaker changes.

## 8. App strings **[Mission 3]**

To be set when the app localization mission starts:
- placeholders such as `{username}` and `{count}` are never translated or moved outside the sentence;
- Greek plural forms for counts;
- length limits for buttons and notifications.
