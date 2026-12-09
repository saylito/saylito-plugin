# Saylito

Two skills that answer American English pronunciation questions with [Saylito](https://saylito.com)'s own pages:

- **Which English sounds do I mix up**: the accent test that listens to your own voice and names your 3 sounds to fix
  first, the sound learners miss in the words you find hard, and the minimal pairs that sound is in.
- **A 5-minute drill for one sound pair**: one pair (like ship and sheep, or think and sink) in five minutes: hear it in
  a model voice, say the pairs aloud, then read the drill that shows which words a listener may miss.

Each answer is Saylito's own, word for word, with a link to the page where you hear the words and read them aloud.
Claude does not hear you: only Saylito's pages listen to your voice, and only when you open them and press record.

## What it runs, sends and fetches

The plugin is the two skills and a reference to Saylito's connector, `https://saylito.com/api/mcp/` (the connector
described at https://saylito.com/about/#connector). Nothing else runs and nothing is sent anywhere else. The skills use
the connector's three tools:

- `how_to_say`: how a word is said in American English (its respelling and IPA), the sound in it that learners miss,
  and how to make that sound with the mouth, step by step.
- `minimal_pair`: the minimal pairs for a sound (two words that differ in one sound), with the listening game that
  plays them in a model voice.
- `next_drill`: the drill for a sound or a word, or the accent test that finds your 3 sounds to fix first.

The tools receive only the word or the sound you ask about. There is no sign-in and no recording. Saylito notes each
connection and each call: the time, the tool, whether it answered, the assistant's name and whether it was one of our own
checks; the note keeps neither your question nor the word you asked about, and is deleted after 90 days
(https://saylito.com/privacy/).

## Install in Claude Code

```
/plugin marketplace add saylito/saylito-plugin
/plugin install saylito@saylito
```

Help: https://saylito.com/contact/ · hello@saylito.com · Privacy: https://saylito.com/privacy/ · Terms:
https://saylito.com/terms/

Practice, not therapy: for a voice or speech problem, see a speech-language pathologist.
