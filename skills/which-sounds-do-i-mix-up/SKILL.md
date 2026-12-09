---
name: which-sounds-do-i-mix-up
description: Helps a learner of American English find the sounds they may mix up, with the Saylito connector's next_drill, how_to_say and minimal_pair tools - the accent test that listens to their own voice, the sound learners miss in the words they find hard, and the minimal pairs that sound is in. Use when someone asks which English sounds they get wrong, why people ask them to repeat a word, or what to work on in their accent.
---

# Which English sounds do I mix up

This skill works only through the Saylito connector that comes with this plugin. Its tools are `how_to_say`,
`minimal_pair` and `next_drill`. There is no sign-in.

You cannot hear the person, so never tell them which sounds they mix up. Say once, plainly, that the way to know is a
test that listens to their own voice, and give them that test with what the tools say about the words and sounds they
name.

## 1. The test that listens

Call `next_drill` with no `sound` and no `word`. Its answer is the link to the accent test: the person reads six short
sentences aloud and sees their 3 sounds to fix first. Give its words and its link as written.

## 2. The words they find hard

Ask which English words people ask them to repeat, or which words feel hard to say (a few words, never guessed for
them). For each one, call `how_to_say` with `word`. Its answer names the sound learners miss in that word and how to
make it with the mouth, step by step, with a link. If it answers that it has no page for a word, give its words as
written (they name the words it has) and go on to the next word.

## 3. The pairs that sound is in

When the person names two words that sound the same to them (like "ship" and "sheep"), or a sound from step 2, call
`minimal_pair` with `sound` set to one of those words or to the sound as `how_to_say` named it. Its answer is the
minimal pairs for that sound and the link to a listening game that plays them in a model voice. If it answers that it
has no pairs for it, call `minimal_pair` with no `sound`: its list names every sound that has pairs, each with an
example, and the person can pick the ones they think they mix up.

## How to answer

- Give each tool's words as written: the respellings, the IPA, the mouth steps and the pairs. Never change one, never
  add a pair or a sound of your own, and never say whether the person says a sound well: you have not heard them.
- Give each link once, as the tool wrote it.
- End with the site's own line, word for word: "Practice, not therapy: for a voice or speech problem, see a
  speech-language pathologist."
