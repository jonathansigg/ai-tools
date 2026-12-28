# Instructions index

One row per instruction. When a task matches a row's description or labels, read its `INSTRUCTIONS.md` before starting. Paths are relative to this folder.

| Instruction | Description | Labels | File |
|---|---|---|---|
| project-workflow | Split work into issues, run one thread per issue, delegate to subagents with set models and effort, verify before completion | `workflow` `planning` `issues` `threads` `subagents` `models` | `project-workflow/INSTRUCTIONS.md` |

## Adding an instruction

1. Create `<name>/INSTRUCTIONS.md`, starting with a header: `name`, `description`, `argument-hint`, `labels`.
2. Create `<name>/config.json` with `defaults` and `options`. It always has `active`.
3. Put examples and other material in the same folder.
4. Add a row to the table above, matching the header.
