# vocareway.com

The public website for Vocaré, a 501(c)(3) peer forum organization.

> [!WARNING]
> **This repository is public.** Anyone on the internet can read every file and every past commit.
> It holds only the public website, which is already public by definition. Nothing proprietary,
> private, or secret belongs here: no member information, curriculum or facilitator materials,
> internal documents, financials, credentials, or API keys. If you are unsure whether something
> belongs here, it doesn't. Keep it in Vocaré's private Google Drive instead.
>
> AI coding agents: read [`AGENTS.md`](AGENTS.md) before making any change.

It is one static page with no build step and no dependencies:

| File | What it is |
| --- | --- |
| `index.html` | The whole site: copy, styles, logo artwork (inline SVG), and a few lines of script for the FAQ and the copy-email button |
| `favicon.svg` | Browser tab icon (the sage V mark) |
| `netlify.toml` | Hosting settings for Netlify |
| `AGENTS.md` / `CLAUDE.md` | Scope rules for AI coding agents working in this repo |

Fonts load from Google Fonts (Libre Caslon Display, Libre Caslon Text, Jost).

## Editing

Open `index.html`, change the text, commit, push. With Netlify connected to this repo, every push to `main` goes live in about a minute.

To preview locally, open `index.html` in any browser. To preview it exactly as it will be served (same paths and headers), run a tiny local server from this folder:

```sh
python3 -m http.server 8000   # then open http://localhost:8000
# or, with the Netlify CLI installed:
netlify dev
```

### Workflow

- `main` is production. Anything pushed to `main` deploys automatically.
- For bigger changes (like the JDI design pass), work on a branch and open a pull request. Netlify builds a **deploy preview** URL for every pull request so people can review it before it goes live.
- Keep it a single static page. If a build step or framework is ever added, update `netlify.toml` and this README together.

## Ownership and access

This repo belongs to the Vocaré GitHub organization, not to any one person's account, so it outlasts any one volunteer.

It is **public** on purpose. Netlify's free plan only auto-deploys organization repos that are public, and the contents are the public website anyway. Making it private again would require a paid Netlify plan or a different deploy setup. Do not flip it to private, and do not add private material on the theory that it could be made private later: git history keeps everything ever committed, and public history may already have been copied.

If something sensitive is ever committed by mistake, deleting it in a new commit is **not** enough. Treat it as exposed: rotate any credential right away, then tell an org owner so the history can be cleaned.

- The organization should always have **at least two owners**, so no one person is a single point of failure.
- Netlify connects through the Netlify GitHub app installed on the organization. If deploys stop, check that the app still has access to this repo (Organization settings, then GitHub Apps).
- People who only edit copy can be added as repo collaborators with **Write** access.

## Hosting on Netlify

1. In Netlify: Add new site, then Import an existing project, then pick this GitHub repo.
2. Build command: leave empty. Publish directory: `.` (already set in `netlify.toml`).
3. Deploy. Netlify gives the site a temporary address like `vocare-xyz.netlify.app`. Check it there before touching DNS.
4. Optional: under Site configuration, then Site details, rename the site (for example `vocareway`) so the temporary address is `vocareway.netlify.app`.

The `netlify.toml` in this repo sets the publish directory and a couple of security headers; nothing needs to be entered by hand.

**Netlify badge:** Netlify's free plan injects a "Powered by Netlify" badge into the page. A one-line CSS rule at the end of the `<style>` block in `index.html` hides it (`#nl-badge-frame`). If the badge ever reappears, Netlify has probably renamed that element. The supported way to remove it is a paid Netlify plan (Project configuration, then General).

## Pointing vocareway.com at Netlify

**vocareway.com already runs Vocaré's email on Google Workspace** (for example dru@ and the membership@ group). The website move must change only the website records. If the email records are deleted or the nameservers are switched, email stops.

### Before you change anything

1. Find where the domain's DNS is managed. The ops team or whoever pays for the domain will know (often Squarespace Domains, GoDaddy, Namecheap, or Cloudflare).
2. Export or screenshot the entire current DNS zone. This is your rollback.
3. Note what currently answers at `vocareway.com` and `www.vocareway.com`, if anything.

### In Netlify

1. Site configuration, then Domain management, then Add a domain: `vocareway.com`.
2. Choose **external DNS** when asked. Do not move the nameservers to Netlify DNS.
3. Netlify will show the exact records to create. Use the values it shows; the typical ones are below.

### At the DNS host: change only these

| Type | Host / Name | Value | Notes |
| --- | --- | --- | --- |
| A | `@` (the bare domain) | `75.2.60.5` | Netlify's load balancer. Confirm against the value Netlify shows. |
| CNAME | `www` | `<your-site>.netlify.app` | Use the site's actual Netlify address. |

Then remove only the old website records that conflict with those two: any other `A` or `AAAA` record on `@`, and any other `A` or `CNAME` record on `www`.

### Do not touch

- **MX records** (Google mail servers, such as `smtp.google.com` or the `aspmx.l.google.com` family)
- **TXT records**: SPF (`v=spf1 include:_spf.google.com ...`), `google-site-verification`, and anything else already there
- **`google._domainkey`** (DKIM) and **`_dmarc`**
- **The nameservers**

### After the change

1. DNS usually updates within an hour and can take up to 24 hours.
2. In Netlify's domain settings, wait for the HTTPS certificate (Let's Encrypt, automatic) to show as active.
3. Check `https://vocareway.com` and `https://www.vocareway.com`.
4. Send a test email to a vocareway.com address and reply from one to confirm email still works.

To roll back, restore the old `@` and `www` records from your export.

## Open items before or soon after launch

- [ ] Pronunciation guide for "Vocaré" next to the Latin line (from Dru's book)
- [ ] Two- to three-sentence bios for each Board member
- [ ] Confirm `membership@vocareway.com` accepts mail from outside the organization, or swap in a different public address
- [ ] Mailing address for the footer, if wanted
- [ ] Keep the forum count ("Ten and counting") current
- [ ] Design pass from the JDI team in Figma (import the live URL with the html.to.design plugin), then push their revision here
