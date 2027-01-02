<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# Editor

A Markdown editor with AI suggestions: Next.js, CodeMirror 6 and OpenRouter. `SPEC.md` decides the behaviour, so a changed decision also changes `SPEC.md`.

- `npm run eval` and `scripts/live-walkthrough.mjs` without `--mock` cost money on a capped key that reviewers use. Ask before a paid run. `npm run eval -- --dry-run` is free.
- Only server code reads `OPENROUTER_API_KEY`, from `.env`. Never print that file. `npm run sessions:export` masks the key in the session logs that go to git.
- `npm run test:e2e` runs Playwright on port 3210 with an intercepted API. `npm run screenshots -- <url>` also works offline.
- Every prompt is in `lib/prompts.ts`. After a change of a prompt, compare with the eval.
- A suggestion holds UTF-16 offsets into the document as it was sent. The client maps them, checks that the text is still equal, and drops the suggestion when it is not.
- The chosen models refuse `temperature`, and `require_parameters` then finds no provider. The limits of each model are in `lib/server/models.ts`.
- `DESIGN.md` and `app/tokens.css` hold the same tokens, and the two dark blocks in `tokens.css` are equal.
