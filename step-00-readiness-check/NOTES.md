# Step 00 — Readiness check

Draft for 27 December 2026 · [Exercises and study links](README.md)

## Tool versions

- Git 2.56.0.windows.4
- Node.js 24.24.0 in Codex and 26.15.1 in the Windows installation. Verify Node 24 LTS (24.22.1 or newer in that series) in the bootcamp terminal.
- npm 11.21.3 with Windows Node.js
- Cloudflare CLI version pending. The Codex session could not resolve registry.npmjs.org.

## Seven checks

Record the lessons used after each exercise. Write “Skipped” if no reading was needed.

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | completed — fork configured on main | Pending |
| 2. Terminal | completed — environment variable test worked in Codex | Pending |
| 3. Reading TypeScript | completed — explain checkStock for 2.5, await and HTTP 404 | Pending |
| 4. HTTP, JSON and APIs | completed — Codex could not resolve api.github.com | Pending |
| 5. SQL basics | completed — predict customer and total, explain filtering and grouping | Pending |
| 6. Keeping secrets safe | completed — Git ignores .dev.vars and .env | Pending |
| 7. Working with Claude | yes — local skills found, account tests outstanding | Pending |

## Remaining practical work

- Confirm tool versions in PowerShell. Ask Claude to run `npx cf --version`. Explain why STOCKROOM_ENV printed dev in one session and was absent in another.
- Run `curl.exe -i https://api.github.com/repos/panaversity/learn-mcp`. Record status, Content-Type, default_branch and the expected status for a missing repository.
- Identify the local file and production command for NEON_URL and the first action after a key leak. Include no secret values.
- Verify the Claude project folder, fork, permissions, plan approval and no-commit/no-push instructions. Try build-mcp-server without edits and run the work-checker and practice-questions self-tests.
- In GitHub Desktop, review and describe the diff. Commit on main as `step-00: readiness check`, tag `step-00-done` and push to ehsanabdali/learn-mcp.

## Reflection

- What I learned — the compelte steps to start the project
- What was hard and how I got past it — noting was difficult but was not known which i understand
- What I will learn next on my own — creatoing mcp servers
