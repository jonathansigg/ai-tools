---
name: conventional-commits
description: "When writing a git commit message. When task completes and changes need committing. When project uses semantic-release, commitizen, git-cliff. When choosing between feat/fix/chore/docs types. When indicating breaking changes. When generating changelogs from commit history."
disable-model-invocation: true
---

# Conventional Commits

Compose git commit messages that follow Conventional Commits 1.0.0. The result is a structured history that tools can turn into a changelog and a SemVer bump.

Follow these rules whenever you write a commit message, finish a task that needs a commit, choose among `feat` / `fix` / `chore` / `docs`, mark a breaking change, or generate a changelog from commit history.

## When to use

Use this skill when:

- Creating a git commit message
- A task is complete and the changes need committing
- Validating a commit message against the specification
- Choosing between `feat`, `fix`, `chore`, `docs`, and the other types below
- Indicating a breaking change
- Reviewing commit messages for specification compliance
- Generating or configuring a changelog from commit history
- The project uses semantic-release, commitizen, or git-cliff

## Message structure

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

| Part | Required | Meaning |
| --- | --- | --- |
| `type` | yes | Commit category, for example `feat`, `fix`, `docs` |
| `scope` | no | Codebase section in parentheses, for example `(auth)`, `(parser)` |
| `description` | yes | Short summary after the colon and space |
| `body` | no | Longer explanation, after one blank line |
| `footer` | no | Breaking changes and issue references, for example `BREAKING CHANGE:` or `Refs: #123` |

Minimal valid header:

```
feat: add user authentication
```

## Commit types

Required types, with a SemVer effect:

| Type | Use when | SemVer |
| --- | --- | --- |
| `feat` | The commit adds a new feature for users | MINOR |
| `fix` | The commit fixes a bug for users | PATCH |

Recommended types (Angular / `@commitlint/config-conventional`). They have no implicit SemVer effect unless the commit is breaking:

| Type | Use when |
| --- | --- |
| `build` | Build system or external dependency changes |
| `ci` | CI configuration changes |
| `docs` | Documentation only |
| `perf` | Performance improvement |
| `refactor` | Code change that is neither a bug fix nor a feature |
| `style` | Whitespace, formatting, missing semicolons |
| `test` | Adding or correcting tests |

Additional common types:

| Type | Use when |
| --- | --- |
| `chore` | Changes that do not modify `src` or test files |
| `revert` | Reverts a previous commit; put the reverted SHAs in a `Refs:` footer |

Teams MAY define custom types beyond `feat` and `fix`. Custom types have no implicit SemVer effect unless the commit includes a breaking change. The Angular types are widely supported.

How to choose:

- User-facing new capability → `feat`
- User-facing bug fix → `fix`
- Docs only → `docs`
- Tests only → `test`
- Internal restructure, same behavior → `refactor`
- Speed or memory → `perf`
- Formatting only → `style`
- Dependencies or bundler → `build`
- Pipeline config → `ci`
- Tooling, ignore files, chores outside `src` and tests → `chore`
- Undo of an earlier commit → `revert`
- Anything else → a custom type the project already uses, otherwise `chore`

If a change mixes a feature and a fix, prefer the type that describes the user-visible intent. Split unrelated work into separate commits when the project history is expected to stay readable.

## Specification rules

From Conventional Commits 1.0.0. MUST, MUST NOT, MAY, and SHALL have the RFC 2119 meanings.

Type and scope:

1. Commits MUST be prefixed with a type (noun), followed by an OPTIONAL scope, OPTIONAL `!`, and a REQUIRED terminal colon and space.
2. Type `feat` MUST be used when a commit adds a new feature.
3. Type `fix` MUST be used when a commit represents a bug fix.
4. A scope MAY be provided after a type. A scope MUST be a noun describing a codebase section, enclosed in parentheses, for example `fix(parser):`.
5. A description MUST immediately follow the colon and space.

Body:

6. A longer body MAY be provided after the description. The body MUST begin one blank line after the description.
7. The body is free-form and MAY consist of any number of newline-separated paragraphs.

Footer:

8. One or more footers MAY be provided one blank line after the body. Each footer MUST consist of a word token, followed by either `": "` or `" #"`, followed by a string value (git trailer convention).
9. A footer token MUST use `-` in place of whitespace, for example `Acked-by`. Exception: `BREAKING CHANGE` MAY also be used as a token.
10. A footer value MAY contain spaces and newlines. Parsing MUST terminate at the next valid footer token/separator pair.

Breaking changes:

11. Breaking changes MUST be indicated in the type/scope prefix, or as a footer entry.
12. If indicated as a footer, the breaking change MUST consist of the uppercase text `BREAKING CHANGE`, followed by a colon, a space, and a description.
13. If indicated in the type/scope prefix, a breaking change MUST be indicated by a `!` immediately before the `:`. If `!` is used, `BREAKING CHANGE:` MAY be omitted from the footer, and the commit description SHALL describe the breaking change.

Additional:

14. Types other than `feat` and `fix` MAY be used.
15. The units of information that make up Conventional Commits MUST NOT be treated as case sensitive by implementors, with the exception of `BREAKING CHANGE`, which MUST be uppercase.
16. `BREAKING-CHANGE` MUST be synonymous with `BREAKING CHANGE` when used as a footer token.

## Description and body style

Apply the Angular commit-message guidelines:

- Imperative, present tense: `change`, not `changed` or `changes`
- Do not capitalize the first letter of the description
- No period at the end of the description
- Keep the entire header under 72 characters

Good:

```
feat: add validation for email input
fix: handle null pointer in user service
docs: update installation instructions
refactor: simplify authentication flow
```

Bad:

```
feat: Added validation for email input
fix: Handles null pointer in user service
docs: Update installation instructions.
FEAT: add validation
```

Body guidelines:

- Imperative present tense
- Explain the motivation
- Compare previous and new behavior when that helps
- The body MUST begin with one blank line after the description
- When a body is present, aim for at least 20 characters

## Breaking changes

A breaking change MUST correlate to a MAJOR version. Mark it in one of these equivalent ways.

Footer:

```
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files
```

`!` in the prefix:

```
feat!: remove support for Node 6
```

Scope plus `!`:

```
feat(api)!: send an email to the customer when a product is shipped
```

`BREAKING CHANGE` MUST be uppercase. `BREAKING-CHANGE` is synonymous as a footer token. If you use `!`, the description itself must explain the breaking change. You MAY still add a `BREAKING CHANGE:` footer.

## SemVer mapping

Apply this order when a changelog or release tool needs a version bump:

1. Any `BREAKING CHANGE` footer, or a `!` in the header → MAJOR
2. Else any `feat` → MINOR
3. Else any `fix` → PATCH
4. Else → no version change

Other types (`docs`, `chore`, `refactor`, `perf`, `test`, `build`, `ci`, `style`, `revert`, custom types) have no implicit SemVer effect unless they include a breaking change.

## How to write a commit

1. Inspect the diff and decide the user-visible intent.
2. Pick the type. Use `feat` for a new feature and `fix` for a bug fix.
3. Add an optional scope when one codebase area is the clear subject.
4. Write an imperative description. Keep the header under 72 characters.
5. If the change is breaking, add `!` before the colon, a `BREAKING CHANGE:` footer, or both.
6. Add a body only when the motivation or the behavior change is not obvious from the header. Separate it with one blank line.
7. Add footers for issue references (`Refs: #123`), reviewers, or revert SHAs. Separate them with one blank line after the body, or after the description when there is no body.
8. Validate the header with the regex below before committing.

Do not invent a second header line. Do not put the type in the body. Do not use a past-tense description.

## Validation

Header regex from the type list in this skill:

```
^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\(.+\))?!?: .+
```

That pattern accepts the listed types, an optional parenthesized scope, an optional `!`, a colon and space, and a non-empty description. It checks the header only. Body and footer rules still apply when those parts are present.

Custom types are valid under the specification even when they are outside this regex. If the project defines extra types, extend the type group instead of rejecting the commit.

Python sketch. `validate_header` returns whether the header matches. `parse_header` returns `None` or the named fields `type`, `scope`, `breaking`, and `description`:

```python
import re

HEADER_RE = re.compile(
    r"^(?P<type>feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)"
    r"(?P<scope>\(.+\))?"
    r"(?P<breaking>!)?"
    r": "
    r"(?P<description>.+)$"
)


def validate_header(header: str) -> bool:
    return bool(HEADER_RE.match(header))


def parse_header(header: str):
    match = HEADER_RE.match(header)
    if not match:
        return None
    return {
        "type": match.group("type"),
        "scope": match.group("scope"),
        "breaking": match.group("breaking") == "!",
        "description": match.group("description"),
    }
```

Also reject a header that uses past tense, a capital first letter, a trailing period, or a missing space after the colon. Those cases can still match the regex; they fail the description style rules.

If the project already runs commitlint, pipe the header through it as an optional extra check:

```
echo 'feat(api): add new endpoint' | npx commitlint
```

Typical local setup, only when the project already wants that tooling:

```
npm install --save-dev @commitlint/cli @commitlint/config-conventional
```

```js
// commitlint.config.js
export default { extends: ['@commitlint/config-conventional'] };
```

## Complete examples

```
feat: add user authentication
fix: prevent crash on empty input
docs: correct spelling of CHANGELOG
feat(lang): add Polish language
feat(parser): add ability to parse arrays
fix(auth): handle token expiration correctly
feat!: send an email to the customer when a product is shipped
feat(api)!: send an email to the customer when a product is shipped
perf: reduce memory allocation in parser by 40%
refactor: extract authentication logic into separate module
ci: add Node 18 to test matrix
test: add unit tests for user validation
style: format code according to prettier config
chore: update .gitignore to exclude IDE files
```

Breaking change with a footer:

```
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files
```

Breaking chore with both markers:

```
chore!: drop support for Node 6

BREAKING CHANGE: use JavaScript features not available in Node 6.
```

Body and footers:

```
fix: prevent racing of requests

Introduce a request id and a reference to latest request. Dismiss
incoming responses other than from latest request.

Reviewed-by: Z
Refs: #123
```

Revert:

```
revert: let us never again speak of the noodle incident

Refs: 676104e, a215868
```

Performance with a body:

```
perf: reduce memory allocation in parser by 40%

Avoid allocating a temporary buffer for each token. The parser now
reuses the input slice.

Refs: #456
```

Build change:

```
build: upgrade webpack from v4 to v5

Refs: #789
```

## Changelog generation

A changelog generator groups commits by type and uses the SemVer mapping above.

- `feat` entries become features
- `fix` entries become bug fixes
- Breaking changes become the notes for a MAJOR release
- Merge commits are typically ignored
- A commit with the wrong type is often omitted or filed under the wrong heading

Optional project tooling, when it is already in use:

- semantic-release with `commit-analyzer` and `release-notes-generator`
- git-cliff with `conventional_commits = true` in `cliff.toml`
- commitizen for interactive message prompts

Do not install or reconfigure those tools unless the user asked for changelog or release automation.

## FAQ

- Custom types: allowed. No implicit SemVer bump unless the commit is breaking. Common extras include `wip`, `deps`, and `security`.
- Case: implementations decide, except `BREAKING CHANGE`, which MUST be uppercase. Stay consistent; prefer lowercase types.
- Wrong type before merge: rewrite the message with `git rebase -i` if the user asked to fix history and the commits have not been published. After a release, follow the project's process. The usual cost is that changelog tools miss or misfile the commit.
- Not every contributor must type the format by hand when a squash workflow rewrites the final message to Conventional Commits.
- Revert: use type `revert` and a `Refs:` footer with the reverted SHAs.

## References

- https://www.conventionalcommits.org/en/v1.0.0/
- https://github.com/conventional-commits/conventionalcommits.org
- https://www.ietf.org/rfc/rfc2119.txt
- https://semver.org/
- https://github.com/angular/angular/blob/main/contributing-docs/commit-message-guidelines.md
- https://git-scm.com/docs/git-interpret-trailers
