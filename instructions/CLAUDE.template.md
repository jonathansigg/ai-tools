# Instructions

Each instruction has its own folder in `instructions/`, next to this file:

- `INSTRUCTIONS.md`: the text, with a header naming and describing it
- `config.json`: the default value of every option, and what each option allows

The index lists them all:

@instructions/INDEX.md

## Configuration

Before applying an instruction, work out its config from these files, each overriding the one before:

1. `defaults` in the instruction's `config.json`
2. `.claude/instructions.json` in the project root, if it exists
3. `.claude/instructions.local.json` in the project root, if it exists

A project file holds only what differs:

```json
{
  "instructions": {
    "project-workflow": { "active": true, "taskStore": "file" }
  }
}
```

- Keys are the names in the index. Option names and values are those in the instruction's `config.json`.
- Nested options merge entry by entry.
- `"active": false` means the instruction does not apply in this project, even where its text is loaded below.
- Where a config value differs from the instruction's text, the config value wins.
- If a project file is not valid JSON or names an unknown instruction, option or value, tell me.
- If my message asks for something else, my message wins.

## Project workflow

Unless deactivated, for every task that creates or changes something, read and follow this file:

@instructions/project-workflow/INSTRUCTIONS.md
