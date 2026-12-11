# beep-boop-not

A Claude skill that makes Claude stop sounding like Claude.

I got tired of every draft coming back with "delve", an em dash in every paragraph, three adjectives in a row, and a closing paragraph offering to help with anything else. So I made a skill that strips that out of everything Claude writes. If you give it a voice profile, it also writes in your voice when it drafts something as you.

It doesn't stop Claude from correcting you. You still get proofreads, edits and feedback. It only changes how the text Claude writes sounds. When it edits your own draft, it keeps your phrasing instead of applying its rules to you.

## What's in it

```
SKILL.md                         the rules Claude follows
references/ai-tells.md           the tells, each with a plain replacement
references/building-a-voice.md   how Claude builds your voice profile
references/voice.example.md      a finished profile for a made-up person
references/voice.md              your profile (you make this; not included)
```

## Install

For Claude Code, copy the folder into `~/.claude/skills/beep-boop-not/`.

For Claude.ai or the desktop app, zip the folder and upload it where you manage your skills.

Claude decides on its own when to load a skill. If you want this one on for everything, add a line to your `CLAUDE.md` or your Claude.ai preferences:

```
Use the beep-boop-not skill whenever you write prose: em dashes only sparingly, no AI filler words, and write in my voice (references/voice.md) when drafting as me.
```

## Making it sound like you

Without a profile you still get plain prose that doesn't read like a model wrote it. To add your voice, ask Claude:

> Use the beep-boop-not skill to build my voice profile.

It will ask where your writing lives and read a range of it (sent email, messages, anything long you wrote yourself). Then it measures how you open, close, punctuate and structure things in each setting and writes `references/voice.md`. After that, have it draft a few real things for you and tell it what sounds off. It took me four rounds before it sounded like me.

Your profile stays on your machine, and `.gitignore` keeps it out of the repo. If you fork this, don't commit a profile built from your private email.

## License

MIT
