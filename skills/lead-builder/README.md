# Lead builder

You name a bug, a list of issues or an approved plan. Claude turns it into changes that are tested and ready to merge.

## Install

```
/plugin marketplace add Limekana/claude-skills
/plugin install lead-builder@limekana
```

## Use

Say it in your own words, in the folder of your project:

- "Fix issue 9."
- "The settings page looks cluttered, redesign it."
- "Work through these five issues."
- "Pause the builders." and later "Make the builders continue."

Or type `/lead-builder:lead-builder`.

## What it does

- **Bugs:** makes the bug fail first, fixes the cause, and adds a test that fails without the fix.
- **Designs:** shows you pictures and waits for your yes before it writes code.
- **Bigger work:** gives each part of the project its own session with a full brief, and checks the results itself.
- **Handing over:** one list for the whole batch, with what wasn't tested and how to try it. It asks once before merging.

It goes well with [cto](../cto), which plans and reviews.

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
- **A project can have its own version.** If it has a more specific builder skill, Claude uses that one.
- **Privacy:** the skill is a text file. It collects nothing and has no server.
