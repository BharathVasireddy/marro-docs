## Shared checkout and daily releases

- All agents must develop, review and test in the existing shared checkout. Use `~/Documents/marro-app` on `master`, and `~/Documents/marro-site` and `~/Documents/marro-docs` on `main`. Never create or switch to a separate Git branch, worktree or clone for a task, including parallel work and testing.
- How to work (checking, scope, reviews, updates to Bharat): follow "How to work" in marro-app's `AGENTS.md` (`~/Documents/marro-app/AGENTS.md`).
- Check the branch and working tree before editing. Run relevant checks against the combined changes as you work so compatibility issues surface early. Coordinate on the Marro board, preserve other sessions' edits and commit only your own changes.
- Commit completed work locally. Batch routine changes across all sessions into at most one coordinated release per calendar day (Asia/Kolkata), with one push per changed repository. Leave later commits for the next day. Skip empty releases.
- An additional push is allowed only for a completed new feature or when Bharat explicitly requests a push or release. Keep the release lock, authorisation and validation requirements for every push. Report local commits and anything awaiting release.

## Connected repositories

Marro is three repositories that describe one product. Keep them consistent: a change to a name, a feature, a
claim, the legal entity, pricing or positioning in one repository is made in the others in the same piece of work.

| Repository | What it is | GitHub | Local |
| --- | --- | --- | --- |
| marro-app | The CRM (app.marro.si), its API and the mobile app (`mobile/`) | https://github.com/BharathVasireddy/marro-app | `~/Documents/marro-app` |
| marro-site | The marketing site (marro.si) | https://github.com/BharathVasireddy/marro-site | `~/Documents/marro-site` |
| marro-docs | The documentation (docs.marro.si, Mintlify) | https://github.com/BharathVasireddy/marro-docs | `~/Documents/marro-docs` |

- Before renaming anything users see (a module, a page, a feature), search all three for the old name and change
  every mention, including the CRM's assistant wording and the mobile app.
- The API reference and `snippets/generated/` come from marro-app's OpenAPI document (`lib/api/openapi.ts` there):
  change it in marro-app and run `npm run update` here, never edit the generated files (see README.md).
- Every feature built or changed in marro-app also updates marro-docs in the same piece of work: the hand-written
  guide that covers it (or a new one), and `npm run update` there when the API changed. Docs that lag the product are a bug.
- Commit separately in each affected repository and include it in the coordinated release.
- All Codex/Claude sessions share this checkout on `main`. Before changing files, check and post your job on the `marro` board: `docs/agent-board.md` in marro-app (run its commands from there).
