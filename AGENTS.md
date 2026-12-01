# Instructions for AI coding agents

Read this before making any change to this repository.

## This repository is PUBLIC

`github.com/vocareway/vocare-web` is a public GitHub repository. Every file and every commit, including deleted files that remain in history, is readable by anyone on the internet and may be copied or indexed by search engines and AI crawlers. A mistake here cannot be fully undone.

The repo is public on purpose. It contains only Vocaré's public website (vocareway.com), which is already public. Nothing in it is proprietary or secret, and it must stay that way.

## Scope: the public website and nothing else

This repo exists for exactly one thing: the static site served at vocareway.com.

**In scope:**
- `index.html`: page copy, styles, inline SVG, small inline scripts
- `favicon.svg` and other public web assets the page itself displays or links to (images, fonts, `robots.txt`, `sitemap.xml`, social share images)
- `netlify.toml` or `_headers`/`_redirects`: hosting configuration
- `README.md`, `AGENTS.md`, `CLAUDE.md`, `.gitignore`: documentation and housekeeping for this repo

**Out of scope. Never add these, even temporarily, even on a branch:**
- Member, prospect, donor, or alumni information of any kind (names beyond what the live site already shows publicly, emails, phone numbers, notes, lists, spreadsheets)
- Curriculum, facilitator guides, retreat materials, reading packets, the Vocaré Library, or book manuscripts
- Internal documents: board materials, financials, budgets, contracts, legal or tax documents, meeting notes, emails
- Credentials of any kind: API keys, tokens, passwords, `.env` files, private keys, Netlify or GitHub tokens, DNS or registrar logins
- Exports of the DNS zone (they belong with the ops team, not here)
- Drafts, review notes, or placeholders not meant for the live site
- Other projects: tools, scripts, automations, CRM or email integrations, member portals, backends, or anything that is not the public page itself

If a task asks for any of the above, or something like it, **stop and tell the human** that it belongs in a private location (Vocaré's Google Drive or a separate private repo), rather than adding it here. Do not work around this by base64-encoding, obfuscating, or "temporarily" committing content.

## Before every commit

1. Run `git status` and `git diff --staged` and read the full diff.
2. Check every new or changed file against the scope list above. Ask: "Would we be comfortable with this on a billboard?" If not, don't commit it.
3. Make sure no secrets appear anywhere in the diff, including in comments, URLs, or config.
4. Keep the site a single static page with no build step unless a human explicitly decides otherwise. If that changes, update `netlify.toml` and `README.md` together.

## Deploys

Every push to `main` goes live on vocareway.com within about a minute (Netlify auto-deploy). Treat a push to `main` as publishing. For anything beyond a small copy fix, use a branch and pull request so a human can review the Netlify deploy preview first.

## If something sensitive gets committed

Deleting it in a later commit does not remove it from public history. Stop, tell the human right away, and recommend rotating any exposed credential before anything else.
