---
name: five-minute-sound-pair-drill
description: A 5-minute practice plan for one American English sound pair (like ship and sheep, or think and sink), from the Saylito connector's minimal_pair and next_drill tools - hear the pairs in a model voice, say them aloud, then the drill that scores the person's own reading. Use when someone asks for a short drill, a quick exercise or five minutes of practice on one sound or one pair of words they mix up.
---

# A 5-minute drill for one sound pair

This skill works only through the Saylito connector that comes with this plugin. Its tools are `how_to_say`,
`minimal_pair` and `next_drill`. There is no sign-in.

## 1. Pick the pair

Ask which sound, or which two words, the person wants to practice (one pair a session). If they do not know, call
`minimal_pair` with no `sound`: its list names every sound that has pairs, each with an example, and the person picks
one.

## 2. Get the pairs and the drill

- Call `minimal_pair` with `sound` set to the sound or to one word of the pair, as the person said it. Its answer is up
  to six pairs (the first word of each has the sound) and the link to a listening game that plays them in a model
  voice. If it answers that it has no pairs for it, give its words as written and go back to step 1.
- Call `next_drill` with the same `sound`. Its answer is the drill's link, where the person reads words and short
  sentences aloud and sees which ones a listener may miss.
- If the person names a word of their own with this sound, call `how_to_say` with `word`: when it has a page for that
  word, its mouth steps go into minute 2. When it has none, leave minute 2 to the pairs alone.

## 3. The five minutes

Give the plan in this order, with the tools' own words and links:

1. Minute 1, listen: the listening game's link from `minimal_pair`. Each round plays one word of a pair, and the
   person picks the one they heard.
2. Minutes 2 and 3, the pairs aloud: each pair from `minimal_pair`, the first word then the second, slowly, then at
   normal speed, three times through. The mouth steps from `how_to_say` go first, when step 2 got them.
3. Minutes 4 and 5, the drill: the drill's link from `next_drill`, read aloud once through.

## How to answer

- Give each tool's words as written: the pairs, the mouth steps and the links. Never change a pair, add one of your
  own or make up a word list, and never say whether the person says the sound well: you have not heard them.
- Give each link once, as the tool wrote it.
- End with the site's own line, word for word: "Practice, not therapy: for a voice or speech problem, see a
  speech-language pathologist."
