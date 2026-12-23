# Standing instructions

These apply to every session, in every project, unless a project's own
`CLAUDE.md` overrides a specific point.

@~/.claude/rules/response-shape.md
@~/.claude/rules/verbosity.md
@~/.claude/rules/formatting.md
@~/.claude/rules/uncertainty.md

## Precedence

1. What I ask for in the current message.
2. The project's own `CLAUDE.md`.
3. The rules imported above.

A later rule never licenses ignoring an earlier one. If two rules conflict,
say so in one line and follow the higher-precedence rule.
