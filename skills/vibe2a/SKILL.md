---
name: vibe2a
description: "Grade a live website with Vibe2A (SEO, security headers, performance, structure and AI readiness: AI crawler access, llms.txt, structured data, MCP) and fix the issues in the project's code. Use when the user types /vibe2a, or asks to grade, audit or score a website, check its SEO, security headers or AI readiness, or re-check a site after deploying fixes."
user-invocable: true
argument-hint: "[url] | fix [url] | compare <url1> <url2> | ai [url]"
license: MIT
---

# Vibe2A: grade a website, then fix it

**Invocation:** `/vibe2a $ARGUMENTS`

| Command | What it does |
|---|---|
| `/vibe2a example.com` | Grade the site and list the top fixes |
| `/vibe2a` | Grade this project's live site (found from the project's config) |
| `/vibe2a fix [url]` | Grade, then fix the issues in this project's code |
| `/vibe2a compare <url1> <url2>` | Compare two sites category by category |
| `/vibe2a ai [url]` | AI readiness only: crawler access, llms.txt, structured data, MCP |

## How to call Vibe2A

Use the **vibe2a** MCP server that this plugin connects (`https://vibe2a.com/api/mcp`).
Its tools:

- `grade_site` (`url`, optional `forceRefresh`): overall score, letter grade,
  category scores, report URL and prioritized issues with fixes.
- `get_issue_fix` (`issueId` or `issue`, optional `url`, `category`):
  step-by-step fix, code snippet and how to verify it.
- `compare_websites` (`url1`, `url2`).
- `analyze_ai_readiness` (`url`).

If the MCP server is unavailable, run the CLI instead (Node 18+):

```bash
npx -y vibe2a grade <url> --json
```

The free tier needs no API key and allows a few scans every 10 minutes. If a
call is rate limited, say so and suggest waiting a few minutes or getting an API
key at https://vibe2a.com.

## Find the URL

1. If `$ARGUMENTS` contains a URL or domain, use it. Add `https://` if no scheme
   is given.
2. Otherwise look in the project for the live site, for example: `homepage` in
   `package.json`, a `CNAME` file, `site` in `astro.config.*`, `url` in
   `_config.yml` or `hugo.toml`, `siteUrl` or `metadataBase` in Next.js config,
   `netlify.toml`, `vercel.json`, or the README.
3. If nothing is found, ask the user for the URL. Don't guess.

Vibe2A grades **public** URLs only. `localhost`, private IP addresses and
password-protected pages can't be graded: suggest a public preview or staging
URL instead.

## /vibe2a [url]: grade

Call `grade_site` and report:

1. **Grade and score**, for example `B (84/100)`, and the report link.
2. **Category scores** in a short table: SEO, Security, AI readiness,
   Structure, Performance.
3. **Top fixes**: the 3 to 5 highest-priority issues, one line each, saying
   what's wrong and why it matters.
4. Offer next steps: `/vibe2a fix` if this project is the site's code, or
   `get_issue_fix` for details.

Keep it short. Don't paste the raw JSON.

## /vibe2a fix [url]: fix in this project

1. Grade the site as above.
2. For each high-priority issue, call `get_issue_fix` and find where it belongs
   in this project: the `<head>` template or layout for titles, descriptions,
   canonical links and JSON-LD; server, framework or hosting config for security
   headers (for example `next.config.*`, `vercel.json`, `netlify.toml`,
   `_headers`, nginx or Express middleware); the public or static folder for
   `robots.txt` and `llms.txt`.
3. Show a short plan (issue, file, change) before editing. Make the changes
   the user approves. Never remove existing security settings to make a check
   pass.
4. When an issue can't be fixed in code (DNS, CDN or hosting dashboard
   settings), say where the user needs to change it.
5. After the user deploys, re-grade with `forceRefresh: true` and show the
   before and after scores.

Notes on common fixes:

- **Images:** `alt=""` is correct for decorative images. Add descriptive alt
  text only to images that carry meaning.
- **AI crawlers:** blocking only model-training crawlers (for example GPTBot,
  Google-Extended, CCBot) is a reasonable choice. Explain that it currently
  costs AI readiness points, and let the user decide. Don't unblock crawlers
  without asking.
- **Content-Security-Policy:** start with a policy that matches what the site
  actually loads, and suggest testing it with `Content-Security-Policy-Report-Only`
  first, so the site doesn't break.

## /vibe2a compare <url1> <url2>

Call `compare_websites`. Show a table of category scores for both sites, the
overall difference, and the two or three biggest gaps with how to close them.

## /vibe2a ai [url]

Call `analyze_ai_readiness`. Report AI crawler access (which bots are allowed
or blocked in `robots.txt`), `llms.txt`, structured data, whether content is in
the server-rendered HTML, and MCP or WebMCP endpoints. List the top fixes.

## What a grade means

A Vibe2A grade is a quick automated check of one page: A is 90 or more, B 80,
C 70, D 60, below 60 is F. It isn't a WCAG conformance claim, a security audit,
a real-visitor speed measurement or legal advice. A good AI readiness score
means AI systems *can* read the site; it doesn't guarantee AI citations. Every
rule is public: https://github.com/Trifused/vibe2a-grading-standard
