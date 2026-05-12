# incident-postmortems

Sanitized writeups of real production incidents on the platform I run at [GYNERGY](https://gynergy.com).

Most companies don't publish their postmortems. The reasons make sense — embarrassment, legal exposure, fear of looking unprofessional. I publish a subset of mine because the opposite signal matters more: an operating culture that learns out loud is one I'd want my future hires, partners, and investors to know about.

Each incident here follows the same structure:

- **Summary** — what broke, who it affected, how long
- **Root cause** — what actually went wrong, technically
- **Why it survived** — what detection existed and why detection didn't translate into action
- **Fix** — what shipped to stop the bleeding
- **Guardrail** — the machine-enforced rule that makes this class of bug impossible to reintroduce

The last section is the point. A postmortem that ends in "the team will be more careful" is a postmortem that ships the same bug again next quarter. A postmortem that ends in a hook, a CI check, or a typed contract is a postmortem that turns a bad day into permanent uplift.

## Incidents

| # | Date | Title | Severity |
|---|------|-------|----------|
| 1 | 2026-05-06 | [Orphan userIds + the 159-FK migration trap](./incidents/2026-05-06-orphan-userids.md) | P0 |
| 2 | 2026-05-06 | [Dev/prod Clerk key mix-up — six hours of phantom debugging](./incidents/2026-05-06-clerk-env-mixup.md) | P1 |
| 3 | 2026-05-08 | [Codemod sweep coverage gaps — discovery from filesystem, not narrative](./incidents/2026-05-08-codemod-coverage.md) | P2 |

## Related

- [agent-patterns](https://github.com/Garinheslop/agent-patterns) — the patterns my operating doctrine was rebuilt around after several of these incidents
- [claude-code-starter](https://github.com/Garinheslop/claude-code-starter) — the hooks and slash commands that enforce some of the lessons

## License

MIT. Reuse the format. Steal the lessons.
