# v1.1.1 — Workspace Skills Suite

This patch makes the agent open its final report with anything still unresolved. Scripts, options, stored policies and schemas are unchanged, and v1.1.0 remains available at its own tag.

## What changed

- **Gaps first.** `manage-workspace-memory` adds a short section that applies to every report in a session using it. Missing or unreadable inputs, skipped or failed checks, assumptions made in place of the user's input and decisions only the user can make come first, each with what it affects and what would close it. A gap left only in a status file, a log or the middle of a long report counts as unreported.
- Session closure puts pending decisions at the start of the closing message, and `git-workspace-closeout` opens its report with remaining paths and any declined, blocked or failed step.
- The [installation guide](INSTALL.md#optional-a-reporting-rule-for-every-task) shows how to add the same reporting rule to your agent's user-level instructions, so tasks that load no Skill follow it too.
- Fixed-tag links, the product tag and asset names now refer to v1.1.1.

## Install or update

```sh
npx skills@1.7.4 add https://github.com/Ynzuses/workspace-skills-suite/tree/v1.1.1 --skill "*" --agent codex
npx skills@1.7.4 add https://github.com/Ynzuses/workspace-skills-suite/tree/v1.1.1 --skill "*" --agent claude-code
```

Requires Node.js 22.20.0+ and npm/npx for this installer, plus Git for repository downloads. Project scope is the default; add `--global` for user scope or `--copy` where links are unavailable. Review existing copies before replacing them. See [INSTALL.md](INSTALL.md) for both members, exact paths, runtime dependencies, the consent/permission matrix and removal.

## Compatibility and verification

Members, command options, stored policy schemas and repository boundaries are unchanged; only instructions, one reference and documentation changed. The regression suite and official Skill validation were re-run on the source and on an independent candidate copy. No behavioral evaluation was run for this patch. See [VALIDATION.md](VALIDATION.md).

## Downloads, license and feedback

Assets: `workspace-skills-suite-1.1.1.zip` and `workspace-skills-suite-1.1.1.zip.sha256`. Compare the ZIP's SHA-256 with its companion file before extraction. The custom ZIP contains `SHA256SUMS` and `RELEASE_MANIFEST.json`; GitHub's automatic Source code archives have their own packaging bytes.

Copyright 2026 Ynzuses. [Apache-2.0](LICENSE); retained terms in [NOTICE](NOTICE). Use [CONTRIBUTING.md](CONTRIBUTING.md) and GitHub Issues for synthetic, reproducible reports without private data.
