# Vibe2A for Claude Code

Type `/vibe2a example.com` in [Claude Code](https://claude.com/product/claude-code)
to grade any live website for SEO, security, performance, structure and **AI
readiness**, then let Claude fix the issues in your code.

```
/vibe2a example.com
```

```
B (84/100) · report: https://vibe2a.com/report/...

| SEO | Security | AI readiness | Structure | Performance |
|-----|----------|--------------|-----------|-------------|
| 92  | 70       | 85           | 88        | 90          |

Top fixes
1. Missing Content-Security-Policy header ...
2. No llms.txt ...
```

## Install

```
/plugin marketplace add Trifused/vibe2a-claude
/plugin install vibe2a@trifused
```

That's all: the plugin connects to the Vibe2A MCP server, and the free tier
needs no API key.

## Commands

| Command | What it does |
|---|---|
| `/vibe2a example.com` | Grade a site and list the top fixes |
| `/vibe2a` | Grade this project's live site (found from its config) |
| `/vibe2a fix [url]` | Grade, then fix the issues in this project's code |
| `/vibe2a compare a.com b.com` | Compare two sites category by category |
| `/vibe2a ai [url]` | AI readiness only: AI crawlers, llms.txt, structured data, MCP |

After you deploy fixes, run `/vibe2a` again to see the new score.

## What it checks

| Category | Weight | What it looks at |
|---|---|---|
| AI readiness | 25% | Readable content, structured data, AI crawler access, llms.txt, MCP |
| SEO | 20% | Title, description, main heading, canonical URL |
| Security | 20% | HTTPS and security headers |
| Structure | 20% | Headings, semantic HTML, image alt text |
| Performance | 15% | HTML size, inline code, render-blocking scripts |

Every rule and point value is public in the
[Vibe2A grading standard](https://github.com/Trifused/vibe2a-grading-standard).
A grade is a quick automated check of one page. It isn't a WCAG conformance
claim, a security audit, a speed test or legal advice.

## Other ways to use Vibe2A

- **Web:** [vibe2a.com](https://vibe2a.com)
- **CLI and CI:** `npx vibe2a grade example.com --fail-under 80`
- **Any MCP client** (Claude Desktop, Cursor and others): `https://vibe2a.com/api/mcp`

## Privacy and data

- **What's sent:** only the website URL you ask to grade goes to vibe2a.com.
  Vibe2A fetches that public page the way a search engine would. Your code stays
  on your machine: fixes are made locally by Claude Code.
- **Where it goes:** the Vibe2A MCP server at `https://vibe2a.com/api/mcp`. If
  that server is unavailable, the skill falls back to the Vibe2A CLI
  (`npx -y vibe2a`), which downloads the `vibe2a` package from npm and calls the
  same Vibe2A API at `https://vibe2a.com/api/v1/grade`.
- **Personal data:** grading sends no personal data. The MCP server also has a
  `book_consultation` tool that sends a name, email address and message to
  TriFused, but only when you ask to book a consultation. The plugin's
  commands never use it.
- **Retention:** scan results (the URL, scores and findings) are saved so the
  report link keeps working. Consultation requests are kept for follow-up.
- Only public URLs can be graded. Full policy: https://vibe2a.com/privacy

## License

MIT. Made by [TriFused](https://vibe2a.com).
