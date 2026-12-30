# Night shift

You go to bed, and Claude works on your project until morning. When you wake up, there is a one-page report: what to try first, what needs you, and what didn't work.

## Install

```
/plugin marketplace add Limekana/claude-skills
/plugin install night-shift@limekana
```

## Use

Say it in your own words, in the folder of your project:

- "Night shift until 7. Finish the export page and test it."
- "I'm away for four hours, go on with what we left yesterday."
- "What would you do in a night shift? Only show me the plan."

Or type `/night-shift:night-shift`.

If you don't name the work, Claude looks for it in this conversation, the last shift report and earlier sessions of the same project. It shows you the list before you leave.

## What happens

1. **Before you go,** Claude shows a short plan and asks everything at once, including whether it should fill your usage budget or stop when the work is done.
2. **During the shift,** it works on at most two projects, one after the other. It tests what it builds, checks your usage and commits locally.
3. **At the end,** it stops what it started and finishes the report in `night-shift-reports/`.

The skill tells Claude not to push, publish, deploy, buy anything, open credentials or delete what it didn't make. These are instructions, not a lock. Your permission settings decide what Claude can really do, so check them before you leave.

## Good to know

- **Keep the computer awake:** plugged in, lid open and Claude running.
- **Permission prompts stop a shift.** Claude tells you beforehand which steps may cause one.
- **The desktop app works best.** There Claude can read your usage, start separate sessions and look through earlier ones. In the terminal, you tell it what `/usage` shows, and it can't measure during the shift.
- **It uses your limits.** Say how much it should leave you for the rest of the week.

## Privacy

The skill is a text file with instructions. It collects nothing and has no server. Claude may read earlier sessions of the project on your computer to find unfinished work.
