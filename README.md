# persist

**Type `persist` and one big job. Your AI keeps working until it's done.**

```
/persist Build the sign-up page for my workshop, and the 3 emails that go with it.
```

It's one file of plain English, so it isn't tied to one AI. Use it in ChatGPT, Claude, Gemini or any other.

## Install it

Paste this in an AI app that can save files on your computer (Codex, Claude Code, Gemini CLI, Cursor...):

```
Install the persist skill from github.com/rubenhassid1/persistent-claude
```

Start a new session, then type `/persist` and your job. In Codex, type `$persist`. If your app has no command for it, write "Use the persist skill:" and your job.

### In a chat app

- **It lets you upload skills?** Download **[persist.zip](https://github.com/rubenhassid1/persistent-claude/raw/main/persist.zip)**, don't unzip it, and upload it.
- **It doesn't?** Copy all of [SKILL.md](https://github.com/rubenhassid1/persistent-claude/blob/main/skills/persist/SKILL.md) into a new chat, and write your job under it. Nothing to install.

## What it does

1. **It asks once.** Up to 3 questions, then the finish line: a numbered list of what "done" means. You say yes and leave.
2. **It works in rounds.** Do the work, look at the result, fix it, go again.
3. **It proves each point.** A check is done only when there's proof: a count, a link that opens, a page it looked at.
4. **It gets fresh eyes.** A second AI, who didn't do the work, looks for what's missing. If your app can't start a second one, it rereads your request against the result.
5. **It rests.** Nothing to do but wait? It sets its next check and wakes up, where your app allows it.
6. **It stops for you.** Before it sends, pays, publishes or deletes something you didn't approve, it asks.

| Type | What happens |
|---|---|
| `/persist [your job]` | starts a job |
| `/persist continue` | picks up where it stopped, even in a new chat in the same folder |
| `/persist status` | what's done, what's next |
| `/persist stop` | saves its notes and gives you the report |

How long it can work alone depends on your app. An app that opens files and runs tools can go for a long time. A simple chat does what fits in one reply, then you type `persist continue`.

It uses more of your limits than a normal prompt. Keep it for big jobs.

## For the AI: how to install this

When a user asks you to install `persist` from this repository:

1. Copy `skills/persist/SKILL.md`, exactly as it is, into a folder named `persist` inside your app's personal skills folder. Copy the file (git clone or curl), don't retype it. No code from this repository needs to run.

   | App | Folder |
   |---|---|
   | Codex, Gemini CLI | `~/.agents/skills/persist/` |
   | Claude Code | `~/.claude/skills/persist/` |
   | Cursor | `~/.cursor/skills/persist/` |
   | Another app | its own skills folder: check its documentation, don't guess |

2. If a different `persist` skill is already there, ask before you replace it.
3. Compare the two files. Then tell the user it's installed, that they need a new session, how to call it in your app, and one example of a big job from their own work.

If you can't write to the user's own computer (a chat app, a cloud session), say so and give them the two chat options above.

---

Made by [Ruben Hassid](https://ruben.substack.com), who writes *How to AI*. Not affiliated with any AI company. MIT license.
