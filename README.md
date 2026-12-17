# Lamel — an elvish language (conlang)

**Lamel is an open constructed language, elvish in sound and type.** Its rules and
dictionaries live in this repository and are open to edits: anyone may use the language
and develop it further.

[Русская версия](README.ru.md)

## What it is

Lamel is an invented language for fiction, games and role-playing. Its main feature is
three registers: high (ritual, titles, oaths, formal writing), low (quarrels, everyday
speech, profanity) and common (neutral ground). The register is chosen per sentence and
changes both the vocabulary and the form of words.

By type the language is elvish: soft sonorants, flowing words, the digraphs th and dh,
stress on the first syllable, words ending in a vowel or a sonorant. It is not derived
from any other elvish language and contains none of their roots.

## Quick start

- Letters: p t k kh · m n ng · l r · v · th dh; vowels a e i o u; diphthongs ai au.
- Read as written: one letter, one sound (rules, part 1, section 1).
- Stress always on the first syllable; no diacritics.
- No cases — prepositions carry the role. Verbs do not change for person.
- No copula in the present; `vil` carries tense in a nominal predicate. Action tense:
  `lu` past, `ku` future.
- Plural `-en`, collective `-or`. Adjective `-in`, adverb `-al`.
- `Il ne kir.` — "I have a house." · `Van il ne luv.` — "Give me water." ·
  `Natha kir tain, malth?` — "Where is your house, friend?"

## Files

| File | What it is |
| --- | --- |
| `docs/Lamel-rules-v1.0-part1.md` | rules, part 1: the foundation |
| `docs/Lamel-rules-v1.0-part2.md` | rules, part 2: usage and structure |
| `docs/Lamel-nouns-v1.0-part1.csv` | nouns 1–290 |
| `docs/Lamel-nouns-v1.0-part2.csv` | nouns 291–581 |
| `docs/Lamel-verbs-v1.0-part1.csv` | verbs, adjectives, adverbs |
| `docs/Lamel-verbs-v1.0-part2.csv` | days, months, borrowing, marks, etiquette |
| `docs/Lamel-reverse-dictionary-v1.0.csv` | reverse dictionary (Lamel → Russian) |
| `docs/Lamel-authors-v1.0.md` | sources and open questions |
| `LICENSE` | Lamel Open Language License 1.0 (English) |
| `LICENSE.ru.md` | the same license in Russian |
| `CONTRIBUTING.md` | how to propose changes |
| `AUTHORS` | authors and editors by version |

## Version

Canon is **V 1.0**: 108 rules in two parts, four dictionaries, a reverse dictionary and
a list of authors. The version changes only when the core of the language is rebuilt;
small clarifications are "an addition inside V 1.0" and do not change it. Each version
is a git tag.

## Is it an elvish language?

Yes — by type and by sound. Lamel is an elvish language in the sense conlangers use:
soft sonorants, the digraphs th and dh, flowing words, stress on the first syllable.
It is not related to any other elvish language, and none of its roots, suffixes or words
are borrowed from one.

## License

The language is free. Use it however you like, including in commercial works, without
permission and without attribution.

The only condition: if you publish **your own edition of the rules or of the
dictionaries**, state the original author of the language and the year of first
publication; you may add your own name next to it as an editor or contributor.

The core of the language is immutable: changing it makes your edition a new language
rather than an extension of Lamel.

Full terms: [LICENSE](LICENSE) · [Russian](LICENSE.ru.md).

## Contributing

New words, examples, translations and tools are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).
In short: coin a word by the rules, check it against the eight checks (rules, part 2,
section 14), send the change, add yourself to `AUTHORS`.

## Author

Lamel — Vladislav A. Kolesnikov, 2026. Developed with the help of DeepSeek and Claude
(tools, not authors). See [AUTHORS](AUTHORS).
