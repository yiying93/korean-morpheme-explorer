---
name: korean-morpheme-analyzer
description: "Break down a Korean sentence into granular morpheme segments (stem, particle, pattern, conjugation, ending) with meaning, stem-shift and contraction notes, and historical/etymological Chinese source characters (zh) for Sino-Korean vocabulary. Use when inspecting how a Korean sentence is constructed or analyzing stem irregularities."
---

# Korean Morpheme Analyzer

## Summary

Analyze a given Korean sentence into granular functional morpheme segments, explaining each unit's role, meaning, stem changes, and historical Chinese etymology (`zh`) for Sino-Korean words.

## When to Use

* Inspecting a Korean sentence token by token to recover dictionary forms (`기본형`)
* Identifying irregular stem shifts, contractions, or particles in context
* Checking historical/etymological Chinese roots (`zh`) for Sino-Korean vocabulary

## Steps

1. **Segment into granular morphemes:** Split the sentence into functional units (stems, particles, patterns, conjugations, endings) rather than arbitrary syllable splits.
2. **Format each morpheme segment:** For every segment, output:
   * **Surface:** How the morpheme appears in the sentence.
   * **Base form:** The dictionary form (`기본형`).
   * **Functional role:** One of `stem`, `particle/maker`, `patterns`, `conjugations`, or `endings`.
   * **Meaning:** Concise gloss or grammatical function.
   * **Historical/etymological Chinese characters (`zh`):** Include only for Sino-Korean items; omit or leave null for native Korean items and non-Sino-Korean grammatical units.
   * **Grammatical role and effect on the stem:** Include only for non-stem items, explaining how the unit attaches to or alters the stem (including irregularities, contractions, or harmony).


## Gotchas

* Do not merge tense markers and sentence endings when granular inspection is needed.
* Do not output `zh` for non-Sino-Korean items or guess unverified Chinese characters.
* Do not output the non-stem grammatical role/stem-effect field for stem items.