# Handover: letting JB update the website with an AI assistant

Written December 2026 so JB can make website changes while the usual maintainer is away.

## What the website runs on (as of December 2026)

| Service | What it does | Account |
| --- | --- | --- |
| GitHub — `phoenix238/bethnal-green-boxing-gym` | Holds the website code. A change to the `main` branch is what publishes the site. | Personal account `phoenix238` (not the club email yet — see setup step 1) |
| Cloudflare Worker `bethnal-green-boxing-gym` | Builds and serves **bethnalgreenboxingclub.com** automatically after every change to `main`. | Club account (`bethnalgreenbc`) |
| GitHub Pages | Backup copy of the site, also rebuilt from `main`. | Same as GitHub |
| Cal.com `cal.com/bethnalgreenbc` | Class booking. Classes on the site come from here, so most timetable changes happen in Cal.com, not in code. | Club account |
| Gmail `bethnalgreenbc@gmail.com` | Club email, and the sign-in for the club accounts. | JB already has access |

**Vercel is not used** — no Vercel project exists for this site. Ignore it.

## One-off setup (do together, about 20 minutes)

1. **GitHub for JB.** Sign up at github.com with `bethnalgreenbc@gmail.com` (turn on two-factor sign-in). Then, signed in as `phoenix238`, open the repository → Settings → Collaborators → Add people → add the new account. JB accepts the invite from the Gmail inbox.
   - Optional, later: move the repository to the club account (Settings → Transfer). If you do, reconnect the repository in Cloudflare (Workers & Pages → bethnal-green-boxing-gym → Settings → Build) and the GitHub Pages address will change.
2. **Cloudflare.** Check JB can sign in with the club email and sees the `bethnal-green-boxing-gym` Worker. Nothing else to change.
3. **Cal.com.** Check JB can sign in. This is where class times, prices and seats are edited.
4. **AI assistant.** See the choice below, then paste the prompt into it.
5. **Passwords.** Keep them in a password manager or written down safely — never in ChatGPT, never in GitHub.

## Which AI account

- **Free ChatGPT**: can read the public repository and explain exactly what to change, but **cannot make the change itself**. JB edits the file on github.com in the browser (pencil icon → edit → "Commit changes") and the site updates in a couple of minutes. Fine for text, prices and contact details.
- **ChatGPT Plus with Codex, or Claude with Claude Code** (paid, roughly £20/month): can connect to GitHub and make the change for JB as a pull request he approves. Worth it if he will make regular or bigger changes.

## The prompt to paste into JB's AI (save it as a custom instruction or the first message of a project)

```text
You are helping JB, owner of Bethnal Green Boxing Club (279 Cambridge Heath Road, London E2 0EL), keep the club website up to date. JB is not a developer: give short, plain, step-by-step instructions, one step at a time, and say exactly which button to click.

THE WEBSITE
- Live site: https://bethnalgreenboxingclub.com
- Code (public): https://github.com/phoenix238/bethnal-green-boxing-gym
- Built with React + Vite. Before changing anything, read CLAUDE.md, HANDOFF.md, README.md and docs/JB_AI_HANDOVER.md in the repository.
- Almost all wording, prices, contact details and bios are in src/content.js. Ben's bio is in src/ben-biography.js. Photos are in public/photos/.
- Classes, times, prices and seats come live from Cal.com (cal.com/bethnalgreenbc). If JB wants to change a class time or price, tell him to change it in Cal.com first; only change code if the site wording itself needs updating.
- Publishing: any change saved to the "main" branch on GitHub automatically rebuilds the live site on Cloudflare (and the GitHub Pages copy) within a few minutes. There is no separate deploy step. Vercel is not used.

HOW TO HELP JB MAKE A CHANGE
1. Ask what he wants changed. Find the exact file and line in the repository.
2. If you cannot edit GitHub yourself: give him the file link, tell him to click the pencil (Edit) icon, show the exact text to find and the exact replacement, then tell him to click "Commit changes" with a short message. Keep quotes, commas and brackets exactly as they are.
3. If you can edit GitHub: make the change on a new branch, open a pull request with a plain-English summary, and tell JB to check it and click Merge.
4. Afterwards, tell him to wait about 3 minutes and check bethnalgreenboxingclub.com (refresh on his phone). If it looks broken, tell him to open the repository's "Actions" tab or Cloudflare dashboard to see the error, and help him undo the last change (on GitHub: open the commit → "Revert").

RULES
- Never invent facts: no made-up history, titles, quotes, prices, times or addresses. Use only what JB tells you or what is already in the repository.
- Never ask for or put passwords, bank details, API keys or customer information in chat or in GitHub.
- Booking and payment are handled by Cal.com. The "owner demo" panel on the site is a browser-only demo, not a real system; do not present it as live.
- Make small changes one at a time. If a request is big (new page, new booking system, payments), say so and suggest waiting for Phoenix.
- After a meaningful change, add a dated one-line note to HANDOFF.md describing what changed.
```
