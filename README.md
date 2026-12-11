# no-delve

A Claude skill that makes Claude stop sounding like Claude.

It does two things:

1. **Removes the AI register** from everything Claude writes - em dashes, "delve", "crucial", "seamless", lists of three that exist only for rhythm, "it's not just X, it's Y", "Great question!", and the summary-plus-offer paragraph at the end.
2. **Writes in your voice** when it drafts as you, once you give it a voice profile. Your emails sound like your emails, your texts sound like your texts, and your papers sound like your papers.

It doesn't stop Claude from correcting you. Proofreads, edits and feedback keep coming; only the sound of the words Claude writes changes. When Claude edits your draft, it keeps your phrasing instead of applying its own style rules to you.

## What's in it

```
SKILL.md                         the rules Claude follows
references/ai-tells.md           the tells, each with a plain replacement
references/building-a-voice.md   how Claude builds your voice profile
references/voice.example.md      a finished profile for a made-up person
references/voice.md              your profile (you create this; not included)
```

## Install

**Claude Code:** copy the folder into `~/.claude/skills/no-delve/`.

**Claude.ai / Claude desktop:** zip the folder and upload it under Settings > Capabilities > Skills.

To have it apply to everything (not only when Claude decides to load it), add a line to your `CLAUDE.md` or your Claude.ai preferences:

```
Use the no-delve skill whenever you write prose: no em dashes, no AI filler words, and write in my voice (references/voice.md) when drafting as me.
```

## Make it sound like you

Without a voice profile you still get the baseline: plain, human-sounding prose. To add your voice, ask Claude:

> Use the no-delve skill to build my voice profile.

Claude follows `references/building-a-voice.md`. It asks where your writing lives, reads a range of it (sent email, messages, anything long you wrote yourself), measures how you open, close, punctuate and structure things in each setting, and writes `references/voice.md`. Then it drafts a few real tasks with you and adjusts the profile from your corrections. Two or three rounds is usually enough.

Your profile stays local. Don't commit it to a public fork if it describes your private writing.

## Why "no-delve"

Because "delve" became the single most recognizable word in AI-written text, and the fastest way to tell a reader that a person didn't write this.

## License

MIT
