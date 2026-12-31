# CTO

Claude decides with you what to build next, checks what was built, and gets it released. It works for an app with users and for a script on your home server, because it first learns how your project works.

## Install

```
/plugin marketplace add Limekana/claude-skills
/plugin install cto@limekana
```

## Use

Say it in your own words, in the folder of your project:

- "What's next for this project?"
- "Is pull request 12 ready?"
- "Someone asked for a dark mode. Is that worth building?"
- "Get version 1.4 ready to release."

Or type `/cto:cto`.

## What it does

- **Plans** on one page: what goes in, what stays out and why, and the riskiest part. It checks old tasks against the code first, because some are already fixed.
- **Reviews** the change itself, not its description, and gives a verdict: merge, fix first, or drop.
- **Hands you a numbered list** of things to try before a release.
- **Releases** by your checklist, and waits for your word before anything others will see.

It goes well with [lead-builder](../lead-builder), which does the building.

## Your own rules

The skill follows, in this order: what you say, your project's files such as `CLAUDE.md`, and then `~/.claude/working-rules.md`, if you make one. That file is for rules you want in all your projects:

```markdown
# My working rules
- My ideas and to-dos are in ~/notes/projects.md.
- Ask me once per batch before merging. I want to be there for a release.
- New designs start as pictures. Write code after I say yes.
- This laptop has 8 GB of memory, so run one build at a time.
```

It stays on your computer. When it's about what needs your OK, the stricter rule holds.

## Good to know

- **These are instructions, not a lock.** Your permission settings decide what Claude can really do.
- **A project can have its own version.** If it has a more specific planning skill, Claude uses that one.
- **Privacy:** the skill is a text file. It collects nothing and has no server.
