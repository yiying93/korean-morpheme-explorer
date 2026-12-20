---
name: korean-sentences-generator
description: "Generate 5 natural Korean example sentences for a given target word, particle, grammar pattern, or conjugation ending using varied who/what/when/where/how slot mixes and realistic argument omission. Use when practicing Korean vocabulary or grammar in varied contexts before or without morpheme-level analysis."
---

# Korean Sentences Generator

## Summary

Generate 5 natural Korean example sentences for a target vocabulary item, particle, pattern, or conjugation, each using a different mix of who, what, when, where, and how with realistic argument dropping.

## When to Use

* Practicing a Korean vocabulary word (noun, verb, or adjective) across varied everyday situations
* Seeing how a particle, grammar pattern, or conjugation ending behaves in different clauses
* Exploring natural Korean argument ellipsis (omitting subjects, objects, times, or places)

## Steps

1. **Identify the target:** Determine whether the input is a noun, verb, adjective, particle, pattern, or conjugation ending. Note its dictionary form (`기본형`) if applicable.
2. **Output the target header:** Before listing the sentences, include:
   * Dictionary form (`기본형`)
   * Type (e.g., noun, verb, adjective, particle, pattern, conjugation, ending)
   * Irregular stem shift or contraction (or note if regular / none)
3. **Generate sentences from the dictionary form.** If the target is different from its dictionary form, use the dictionary form to generate sentences, so that the learner can see how it can be used in different forms.
4. **Assign 5 distinct slot mixes:** Give each of the 5 sentences a different combination of who, what, when, where, and how so the target does not repeat the same sentence frame.
5. **Drop arguments naturally:** Omit unstated subjects, objects, times, or places in several sentences when natural in conversational Korean.
6. **Write each target sentence:** For each of the 5 sentences, include:
   * Register (e.g., polite-informal)
   * Tense (e.g., present, past)
   * Sentence in Hangul with natural word spacing
   * Natural English translation
   * Natural Simplified Chinese translation

## Gotchas

* Avoid repeating the exact same word-order template or filling all five who/what/when/where/how slots in every sentence.
* Keep the output focused on sentence generation and translation rather than full morpheme-by-morpheme breakdowns.
* Preserve standard Korean spacing in every sentence.
* Do not omit any of the required target metadata fields or per-sentence fields.