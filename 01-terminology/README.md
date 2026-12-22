# Mission 1 – Terminology (EN → EL)

Glossary for **Nebula Stream**, a fictional sci-fi streaming platform launching in Greece, and its original series **Iris Interstellar**, an adventure comedy about a space courier company.

**Language pair:** English (source) → Greek (target)

## Files in this folder

| File | What it is |
|---|---|
| `Nebula_Stream_Glossary_EN-EL.xlsx` | The glossary: 39 entries with definitions, context sentences, research notes and status. Its Read me sheet explains the columns. |
| `style-guide.md` | How Greek text is written for the client: register, punctuation, numbers and dates, UI conventions. |
| `review-log.md` | The review of the glossary before approval: criteria, queries, answers and final verdict. |
| `termbase/Nebula_Stream_EN-EL.ttb` | The termbase for Trados Studio 2026, which uses the TTB format and no longer opens .sdltb files. Migrated from the .sdltb with Trados's own migration tool; same content. |
| `termbase/Nebula_Stream_EN-EL.sdltb` | The same termbase in MultiTerm format, for MultiTerm and earlier Trados versions. |
| `termbase/export/` | The termbase in an open format: the entries (`…_export.xml`), the structure and picklists (`…_definition.xdt`) and the export log. |

---

## Naming rules

Applied to every name in the glossary, so the series, subtitles and app use the same forms.

1. **Names of people, robots and ships** are transliterated from the English pronunciation.
   *Examples:* Iris → Άιρις · Parcelot → Πάρσελοτ · Icarus → Ίκαρους
2. **Common words inside names** are translated, unless an established Greek loanword exists.
   *Examples:* Point → Σταθμός · Interstellar (the courier company) → Διαστρικές Μεταφορές · Express → Εξπρές (loanword already in use in Greek)
3. **Real astronomical names** keep their established Greek form.
   *Example:* Andromeda → Ανδρομέδα

### Rationale

No scripts or episode context are available, so jokes, idioms and cultural references inside the names cannot be localised reliably. English wordplay rarely works in Greek, and adapting it without context risks errors. Names are therefore kept close to the original and are **approved for this project**. They should be **reviewed if scripts become available**.

### Name decisions

| English | Greek | Rule |
|---|---|---|
| Iris Interstellar | Διαστρικές Μεταφορές Άιρις | 1 + 2 – name transliterated; common words translated. The Greek also keeps the humour of a courier company in space. |
| The Icarus Express | Ίκαρους Εξπρές | 1 + 2 – name transliterated; «εξπρές» is established in Greek, so viewers face no confusion. |
| Andromeda Point | Σταθμός Ανδρομέδα | 2 + 3 – common word translated; real galaxy keeps its Greek form. |

---

## UI rules

Applied to platform interface strings (labels, buttons, section titles, prompts). Ordinary terms (e.g. προφίλ, υπότιτλοι) stay in lowercase.

1. **Sentence case.** Only the first letter is capitalised, as is normal in Greek.
   *Examples:* Νέες αφίξεις · Δημοφιλείς επιλογές · Παράλειψη εισαγωγής
2. **Buttons use the noun form**, as on Greek streaming platforms (e.g. Netflix).
   *Examples:* Sign In → Σύνδεση · Skip Intro → Παράλειψη εισαγωγής
3. **Section titles and prompts follow platform usage**, which can be the imperative.
   *Examples:* Continue Watching → Συνεχίστε να βλέπετε · Rate this → Βαθμολογήστε το
4. **Formal "you" (εσείς)** in every string that addresses the user.
   *Examples:* Συνεχίστε · Συνδεθείτε · Βαθμολογήστε

---

## Research order

Each term records its search path in the **Note** column.

1. Client materials (this project's own decisions)
2. [IATE](https://iate.europa.eu) – EU terminology database
3. [ELETO TermBank](https://search.eleto.gr) – Hellenic Society for Terminology
4. ΕΔΟ / ΕΛΟΤ TE21 glossaries – evaluated terms. ΕΔΟ ceased operations on 31 December 2023 ([ELETO: Hellenic Network for Terminology](https://eleto.gr/en/cooperations/hellenic-network-for-terminology-edo/)), so its own files are no longer updated and their date is noted. The termbases hosted by ELETO, which ΕΔΟ coordinated and linked to, are still updated.
5. Academic and official sources (e.g. university open courses)
6. Current real usage (e.g. Greek streaming apps and websites)

All sources were checked between 13 and 15 December 2026, unless a different date is given in the Note. Live sources (streaming platforms, courier websites) can change their wording at any time, so they are dated individually: the date shows when the evidence was valid.

---

## Status values

| Status | Meaning |
|---|---|
| Pending | Not yet reviewed – do not treat as final. |
| Approved | Preferred term – use it. |
| Forbidden | Deprecated – must not be used; the approved term is given in the same entry. |
| Do not translate | Keep the English form unchanged. (Transliteration does not count as this.) |
