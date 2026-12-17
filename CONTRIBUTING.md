# Contributing to Lamel

Lamel is an open language. New words, examples, translations and tools are welcome.
This file says what is accepted, how to coin a word, and on what terms your work is taken in.

## What is welcome

- New roots and new words built by the rules.
- Example phrases, especially ones that show a rule not yet illustrated.
- Translations of the rules, of the dictionaries and of this repository.
- Tools: parsers, generators, dictionaries in other formats, keyboards, fonts.
- Corrections of typos and inconsistencies.

## What is not allowed

- Changing the core. The core is the twelve points of section 20, article 1 of the rules
  (graphics and phonetics; the closed dh- list; slots and formants; formant groups and
  rule 30; one root — one field; no cases; no copula in the present, vil for tense;
  plural -en and collective -or; registers and rule 19; the markers -in and -al; the
  phrase-length rule; the stop-list of morphemes). A change to the core is a new version
  of the language, not an extension. Do not do it in a pull request.
- Rule exceptions and word exceptions. The language has none.
- Breaking the stop-list of morphemes. The check runs by morpheme, not by substring:
  kath, lath, malth are not a violation.
- Putting two formants of one group on one root (rule 30).
- Giving one field two roots (rule 28).
- Starting a word with b, d, g; using dh outside dhul and dhuron.
- Exceeding the synonym limits (two per name; four for verbs of speech, being and
  fighting; three for other verbs) or the length limit of three formants per root.

## Coining a new word — nine steps

1. Field: which root the word belongs to by meaning.
2. Category: thing, small thing, abstract, place, state, person.
3. Formant: take it from the formant table (rules, part 2, section 11.2).
4. Cell: check that the formant is not already taken on this root (section 12).
5. Clusters: check the seam of two roots (section 2).
6. Stop-list: check for a forbidden root or formant (section 17).
7. Say it aloud and search for it. The word must not be one sound away from a word of
   the hot hundred (section 14, check 3).
8. Mark: give the word a stylistic mark (section 25).
9. Enter it into the dictionary and into the reverse dictionary.

A new root is created only when the formant way gives a homonym. That is the only
lawful ground for a new root (rule 29).

## The eight checks

| No. | Check | What "no" means |
| --- | --- | --- |
| 1 | Field | the root is already taken by another field |
| 2 | Group | a formant of the same group already stands on this root (rule 30) |
| 3 | Sound | the word is one sound away from a word of the hot hundred |
| 4 | Cluster | a forbidden combination at the seam of two roots |
| 5 | Stop-list | a root or formant from the stop-list (Tolkien trace) |
| 6 | Length | more than three formants on the root |
| 7 | Said aloud | the word is hard to pronounce |
| 8 | Mark | the word has no stylistic mark |

Note on check 3: it compares a new word with the hot hundred, not with every existing
root. Earlier the check ran against all roots and blocked the creation of new roots
almost entirely; the wording was corrected, and rule 29 works again.

## Where to enter a word

| What | Where |
| --- | --- |
| noun | the noun dictionary (alphabetically) and the reverse dictionary, in the line of its root |
| verb | verbs, part 1 |
| adjective, adverb | verbs, part 1 (the adjective and adverb lists) |
| service word, particle, conjunction, pronoun, preposition | only by adding to the end of the closed list (rule 90) |
| borrowing | the table of section 24; if the substitution gives an existing word, take the next variant: gas → gath, not kath |
| ethnonym | borrowing + -en (rule 97) |
| rank | the closed list (section 34), added at the end only |
| a new rule | rules, part 2, number after 108, stating which text exposed the gap |

## Borrowing

Only what is worldwide and generally applicable is borrowed: instruments, mechanisms,
terms, measures, globally known realities. Everything particular — an animal, a plant,
a household trifle, a narrow reality, a creature of one culture — gets a word of its own:
a root by rule 29 or a formant (rule 108).

## Versions and the changelog

The version number changes only when the core is rebuilt. Small clarifications are
"an addition inside V 1.0" and do not change it. Any pull request that touches the rules
must also add a line to the chronology (rules, part 2, section 21).

## One pull request — one topic

Keep changes reviewable: one word family, one translation, one fix. Say what and why.

## Contribution license

By contributing you agree that your contribution is licensed under the
**Lamel Open Language License 1.0** (file LICENSE) — the same terms the project itself
uses. Please add a `Signed-off-by: Your Name <you@example.com>` line to your commit
message (DCO sign-off): it confirms you have the right to submit the work.

## Authors

Add yourself to AUTHORS under the version your contribution went into. It is a right,
not an obligation.

## Language

Issues and pull requests are welcome in Russian or English.
