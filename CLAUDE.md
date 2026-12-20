# MAIN: campa-main

Rules for this app only. The shared rules are in `../CLAUDE.md`.

- Product: **MAIN**, the full clickable prototype and the plan for the real app. Sample data only, no Supabase, no real payments.
- Live: https://main.campasport.com.au, served by GitHub Pages from `main` (root, CNAME file in the repo). Kept out of search engines by `robots.txt`, `.nojekyll` and a noindex meta tag: keep all three.
- Sandbox (test site): https://campa-main-dev.pages.dev shows the `dev` branch.
- Google Maps key is limited to campasport.com.au addresses, so local previews show the picture map.
- Nothing goes into MAIN without Joseph's OK, even small extras.
- Release notes: `CHANGELOG.md`. Build tags: `main-bNN`.

## Working from a phone (online sessions, Mac off)

Use this section when `../CLAUDE.md` isn't there. On the Mac, follow the shared rules instead. Agreed with Joseph, 20 Dec 2026.

Start:
- Run `git fetch origin`, then work from the latest `dev`. Online sessions open on `main`, which is the live version.
- Commit as `campasport <hello@campasport.com.au>`. No other names, and no session links, in commits, code or page text.
- Only build what Joseph asked for. If a design choice isn't clear, ask. Say MAIN in replies and commit messages.
- Plain language, Australian English, no em dashes. Keep replies short, with one next step.

What Joseph's words mean:
- "Release to sandbox": merge the finished change into `dev` and push `dev`. It shows on https://campa-main-dev.pages.dev a minute or two later. Nothing goes live.
- "Make it go live", "release it to the live site" or "release it to the live app": put it live, with the steps below.
- The sandbox is optional for MAIN.

Checking: keep it light. One quick look at what changed at 390x844 in Chrome, with the console checked for errors. Say Safari wasn't checked.

Going live:
1. Check what else on `dev` isn't live yet. If Joseph hasn't mentioned it, tell him and ask first.
2. In `CHANGELOG.md`, move "Unreleased" under the next build number (one higher than the newest `main-bNN` there), with the date and one plain line per change. Commit on `dev`.
3. Merge `dev` into `main`, never with force, and push both. Don't try to send a tag: the Mac adds it later.
4. Check https://main.campasport.com.au shows the change. It can take a few minutes.
5. Tell Joseph the build number and that it's live.

If GitHub refuses a push, push a `claude/` branch instead, open a pull request, and tell Joseph to tap Merge. Never say something is live until it shows on the live address.
