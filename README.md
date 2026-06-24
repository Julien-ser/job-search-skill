# job-search — Claude Code Skill

An automated job search skill for [Claude Code](https://claude.ai/code) that uses Playwright MCP browser automation to find, evaluate, and apply to jobs across LinkedIn, Indeed, Glassdoor, and external career portals.

## Features

- **Automated job search** across multiple job boards via Playwright browser automation
- **Smart filtering** based on your preferences — salary, location, role type, dealbreakers
- **Auto-apply** to LinkedIn Easy Apply and external career portals (form fill + resume upload)
- **Tailored cover letters** generated per application from your resume + job description
- **Application tracking** — every action logged to a Markdown table you own
- **Learning from feedback** — refine preferences over time by telling Claude what you want
- **Deduplication** — tracks history so you never see or apply to the same job twice

## Prerequisites

1. [Claude Code CLI](https://claude.ai/code) installed
2. [Playwright MCP](https://github.com/microsoft/playwright-mcp) installed and configured (see below)
3. Your resume as a PDF (and optionally a 1-page summary)

## Setting Up Playwright MCP

Playwright MCP gives Claude a real browser it can control. The skill uses it to navigate job boards, extract listings, fill forms, and upload your resume.

### 1. Install Playwright MCP

```bash
npm install -g @playwright/mcp
```

Or with npx (no global install needed):

```bash
npx @playwright/mcp --version
```

### 2. Add it to Claude Code's MCP config

Open (or create) `~/.claude/mcp.json` and add the Playwright server:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp"]
    }
  }
}
```

If you installed globally, you can also use:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "playwright-mcp"
    }
  }
}
```

### 3. Verify it's connected

Start a Claude Code session and run `/mcp` — you should see `playwright` listed as a connected server with its tools available.

> **Tip:** Playwright MCP launches a real Chromium browser window by default. You'll see it open when the skill runs. This is intentional — it's how you log in to job boards manually (see [Authentication & Security](#authentication--security) below).

---

## Installation

### 1. Clone to your Claude skills directory

```bash
git clone https://github.com/YOUR_USERNAME/job-search-skill.git ~/.claude/skills/job-search
```

### 2. Set up your preferences

```bash
cp ~/.claude/skills/job-search/preferences.example.md ~/.claude/skills/job-search/preferences.md
```

Edit `preferences.md` to fill in your name, email, phone, target roles, and dealbreakers. This file is gitignored — your personal data never leaves your machine.

### 3. Add your resume

Place your resume files in `data/resume/`:
- `data/resume/resume.pdf` — your full resume (Claude reads this)
- `data/resume/resume-summary.md` or `.pdf` — 1-page summary for fast form fills (optional but recommended)

### 4. Add permissions to Claude Code settings

In `~/.claude/settings.json`, add:

```json
{
  "permissions": {
    "allow": [
      "Read(~/.claude/skills/job-search/**)",
      "Write(~/.claude/skills/job-search/**)",
      "Edit(~/.claude/skills/job-search/**)",
      "mcp__playwright__*"
    ]
  }
}
```

---

## Usage

```bash
# Search using your target roles from preferences.md
/job-search

# Search with specific keywords
/job-search AI infrastructure
/job-search remote internship machine learning
```

### What happens

1. Claude reads your resume and preferences
2. Opens all job boards that need login simultaneously in the Playwright browser — **you log in to each tab manually** (see below)
3. Once you confirm you're logged in, Claude searches for roles matching your target criteria
4. Evaluates each listing (High / Medium / Low fit) against your resume and dealbreakers
5. Opens every high-fit application in its own tab, then fills forms and uploads your resume across all tabs
6. Generates a tailored cover letter per application and attaches it
7. Reports which tabs are ready to submit and which are stuck — **you click Submit yourself**
8. Updates `job-applications.md` with every action taken

## File Structure

```
job-search/
├── SKILL.md                          # Main skill definition (Claude reads this)
├── README.md                         # This file
├── preferences.example.md            # Template — copy to preferences.md
├── preferences.md                    # YOUR preferences (gitignored)
├── assets/
│   └── templates/
│       ├── matching-rules.md         # Preferences template reference
│       ├── job-applications.md       # Empty tracker (copy to data/)
│       ├── job-entry.md              # Format for history entries
│       └── job-history-init.md       # Empty history file template
├── scripts/
│   └── evaluate-jobs.md             # Job evaluation subagent prompt
└── data/                             # Your data (gitignored)
    ├── resume/
    │   ├── README.md
    │   ├── resume.pdf                # Your resume (add this)
    │   └── resume-summary.md        # 1-page summary (add this)
    ├── job-applications.md           # Auto-updated by Claude
    ├── temp/                         # Generated cover letters (temp)
    └── jobs/                         # Saved high-fit job postings
```

## Configuration

### preferences.md — Identity & Paths

```markdown
## [Paths]
- RESUME_PDF = /path/to/resume.pdf
- RESUME_SUMMARY = /path/to/resume-summary.md
- JOB_APPS_TRACKER = /path/to/job-applications.md

## [Identity]
- Name: Your Full Name
- Email: you@example.com
- Phone: +1XXXXXXXXXX

## [Target Roles]
- Focus: AI Engineer, ML Engineer
- Location: Canada (Remote preferred)

## [Dealbreakers]
- No crypto/Web3
- No staffing agencies
```

### Updating Preferences at Runtime

Just tell Claude what you want and it updates `preferences.md` automatically:
- *"Add fintech to dealbreakers"*
- *"I'm open to US-based remote roles now"*
- *"Minimum salary is $120k"*

## Application Tracking

All actions are logged to `job-applications.md`:

| Date | Company | Job Title | Salary | Link | Status | Fit | Notes |
|------|---------|-----------|--------|------|--------|-----|-------|
| 2025-01-15 | Acme Corp | ML Engineer | $130k | [url] | Applied | High | Remote, strong match |
| 2025-01-15 | AgencyCo | Software Dev | N/A | [url] | Skipped | Low | Agency — dealbreaker |

**Status values:** `Applied` · `Skipped` · `Saved`  
**Fit values:** `High` · `Med` · `Low`

## Authentication & Security

### Why you log in manually

This skill **never handles your credentials**. When a job board requires authentication, Claude opens the portal in the Playwright browser window and stops — it then prompts you to log in yourself before it does anything else:

> *"I've opened LinkedIn and Indeed. Please sign in to each tab, then let me know when you're done."*

You type your username and password directly into the browser (just like you would normally). Claude resumes only after you confirm. This keeps credentials out of Claude's context, out of your shell history, and out of any logs entirely.

The same applies at the submission step: Claude fills every form field and uploads your resume, but it **does not click Submit**. It tells you which tabs are ready and you do the final review and submission yourself. This gives you a chance to catch anything off before it goes out.

### What stays local

- `preferences.md` — your name, email, phone, address (gitignored)
- `data/resume/` — your resume PDF and summary (gitignored)
- `data/job-applications.md` — your application history (gitignored)
- `data/temp/` — generated cover letters (gitignored)

None of these are ever committed to the repository.

## LinkedIn Recency Filter

When searching LinkedIn, the skill automatically appends `&f_TPR=r3600` to filter for jobs posted in the **last hour**. This gives you a first-mover advantage before the application flood hits.

## Roadmap

- [x] Multi-board search (LinkedIn, Indeed, Glassdoor, external portals)
- [x] Auto-apply: Easy Apply + external career portals
- [x] Tailored cover letter generation per application
- [x] Application tracking with deduplication
- [x] Preferences-driven filtering and dealbreakers
- [ ] Network contact cross-reference (LinkedIn connections CSV)
- [ ] Email digest of daily results
- [ ] Company research enrichment (funding stage, headcount, glassdoor rating)
- [ ] Interview prep based on job description + your work history

## Contributing

PRs welcome. Check the roadmap above or open an issue to discuss new ideas.

## License

MIT
