# github-token-utilities: rules for agents

Command-line tools and agent skills that create, audit, rotate, store and revoke GitHub personal access tokens.
They work with real credentials, so the safety rules come first.

## Safety

- **Never show a token value.** Not in chat, output, logs, commits, tests or docs. Do not open, print or copy
  `*.ght` files or a shell secrets file. Do not ask anyone to paste a token into a conversation.
- **Never touch a real token or secret without a yes.** Creating, storing, rotating or revoking one needs the
  owner's yes for that exact action. Revoking cannot be undone.
- **Use the tests to try things out.** `npm test` uses a fake `gh` and never touches GitHub. Do not test a change by
  running the tools against a real account.
- **Do not weaken `docs/SECURITY-MODEL.md`.** Tokens are never passed as arguments, `gh` never runs through a shell,
  and token files are readable by their owner only. A change to any of these updates that file and its tests.
- Example tokens in tests and docs are obviously fake.

## Where things are

- `generator.mjs`, `audit.mjs`, `rotate.mjs`, `store.mjs`, `revoke.mjs`, `setup.mjs`: one file per command
- `gh-token-lib.mjs`: shared code
- `skills/core/` and `skills/hosts.json`: the skill source. `skills/dist/` is generated, so never edit it by hand.
- `docs/`: one guide per command. File names are uppercase. `docs/PROJECT-STRUCTURE.md` has the full map.

## Working here

- Node.js built-ins only. Do not add dependencies. The code must run on Node 22 and later, on macOS, Linux and Windows.
- A bug fix or new behaviour comes with a test.
- If a flag or command changes, update its guide, the README and the skill source in the same change.
- After a skill change, run `npm run build:skills` and commit the new `skills/dist/`.
- Before you commit, run `npm test` and `npm run check:skills`. Both must pass.
- Stage the files you changed by name. Do not use `git add -A`.
- Commit, push, open a pull request, merge, tag or release only when the owner asks. Pushing a version tag publishes
  a release (see `docs/DEVELOPMENT.md`).
