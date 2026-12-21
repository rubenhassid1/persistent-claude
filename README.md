# persistent-claude

**Type `/56` and one big job. Claude keeps working until it's done.**

```
/56 Build the sign-up page for my workshop, and the 3 emails that go with it.
```

## Install it

Paste this in Claude Code (the **Code** tab of the Claude desktop app, or the terminal):

```
Install the /56 skill from github.com/rubenhassid1/persistent-claude
```

Start a new session. `/56` works from there.

### In the Claude chat app

Download **[56.zip](https://github.com/rubenhassid1/persistent-claude/raw/main/56.zip)**, don't unzip it, and upload it as a skill in Claude. It needs code execution turned on in Claude's settings.

### As a plugin

Add `rubenhassid1/persistent-claude` as a marketplace, then install **persistent-claude**. In the terminal:

```
/plugin marketplace add rubenhassid1/persistent-claude
/plugin install persistent-claude@persistent-claude
```

As a plugin, the command is `/persistent-claude:56`.

## What it does

1. **It asks once.** Up to 3 questions, then the finish line: a numbered list of what "done" means. You click "Yes, start" and leave.
2. **It works in rounds.** Do the work, look at the result, fix it, go again.
3. **It proves each point.** A check is done only when there's proof: a count, a link that opens, a page it looked at.
4. **It gets fresh eyes.** A second Claude, who didn't do the work, looks for what's missing. Where Claude can't start a second one, it rereads your request against the result.
5. **It rests.** Nothing to do but wait? It sets its next check and wakes up, where your app allows it.
6. **It stops for you.** Before it sends, pays, publishes or deletes something you didn't approve, it asks.

| Type | What happens |
|---|---|
| `/56 [your job]` | starts a job |
| `/56 continue` | picks up where it stopped, even in a new chat in the same folder |
| `/56 status` | what's done, what's next |
| `/56 stop` | saves its notes and gives you the report |

It uses more of your limits than a normal prompt. Keep it for big jobs.

## What's inside

One file of plain English: [SKILL.md](plugins/persistent-claude/skills/56/SKILL.md). No code runs when you install it. It carries the advice from Anthropic's prompting guides for Claude [Opus 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6) and [Sonnet 5.6](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6).

## For Claude: how to install this

When a user asks you to install `/56` from this repository:

1. Copy `plugins/persistent-claude/skills/56/SKILL.md`, exactly as it is, to `~/.claude/skills/56/SKILL.md`. Copy the file (git clone or curl), don't retype it.
2. If a different `56` skill is already there, ask before you replace it.
3. Compare the two files, then tell the user it's installed, that they need a new session, and give them one example of a big job from their own work.

If you can't write to the user's own computer (the chat app, a cloud session), say so and give them the link to `56.zip`.

---

Made by [Ruben Hassid](https://ruben.substack.com), who writes *How to AI*. Not affiliated with Anthropic. MIT license.
