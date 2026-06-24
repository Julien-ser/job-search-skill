# Job Search Skill

> Uses **Playwright MCP** for browser automation and job application workflow.

Automated job search using Playwright MCP browser automation with auto-apply capabilities.

## Quick Start

- `/job-search` - Run daily search with default terms from matching rules
- `/job-search AI infrastructure` - Search with specific keywords

## File Structure

```
scripts/
  evaluate-jobs.md           # Subagent for parallel job evaluation
assets/
  templates/                 # Format templates (committed)
data/
  resume/
    resume.pdf               # Full resume (Claude reads this)
    resume-summary.pdf       # Quick reference (used for form auto-fill)
  job-applications.md        # Tracking sheet - Claude UPDATES this after each action
```

## Required Resource Files

Claude references these files before running:

- **resume.pdf** - Your full resume (Claude reads to understand qualifications)
- **resume-summary.md or .pdf** - Brief summary of key qualifications (used for quick matching and form auto-fill)
- **job-applications.md** - Application tracking sheet (Claude UPDATES THIS after each application or skip action)

Paths to these files are determined at runtime from `preferences.md` (see Step 0).

---

## Workflow

### Step 0: Check Prerequisites & Resolve File Paths

**Always read `preferences.md` first.** If paths are already saved there, use them immediately — do NOT ask the user to confirm or re-enter them.

**Only ask the user if `preferences.md` does not exist or is missing a required path.**

Store the resolved paths in memory for this session:
- `RESUME_PDF` = path to resume PDF
- `RESUME_SUMMARY` = path to resume summary (MD or PDF)
- `JOB_APPS_TRACKER` = path to job-applications tracking file

Save any new paths to `preferences.md` under a `[Paths]` section for future sessions.

**Advisor:** If any application asks for a co-op/university advisor or coordinator name, use the `Advisor` field from the `[Identity]` section of `preferences.md` (if set).

### Step 1: Load Context

Read these files using the resolved paths from Step 0:
- `$RESUME_PDF` - Full candidate resume
- `$RESUME_SUMMARY` - Quick reference of key qualifications
- `$JOB_APPS_TRACKER` - Existing applications to avoid duplicates
- `preferences.md` (if exists, for search preferences and dealbreakers)
- `job-history.md` (if exists)

Extract search terms from:
1. `<args>` if provided
2. Target roles from preferences or resume

### Step 2: Browser Search & Auto-Apply with Playwright MCP

**Using Playwright MCP** for browser automation:

1. **Job Board Navigation**: Launch Chrome via Playwright MCP, navigate to job boards (LinkedIn, Indeed, Glassdoor, etc.)

2. **Login Handling**: 
   - **Open ALL portals requiring login simultaneously** before doing anything else — use `browser_navigate` to open each portal that needs authentication in its own tab, then prompt the user to fill in credentials manually across all tabs at once.
   - Do NOT proceed with any application until the user confirms they've logged in.
   - Prompt: "I've opened all portals that need login. Please sign in to each tab, then let me know when you're done."
   - **USER LOGS IN MANUALLY** — Claude does NOT attempt to store or use login credentials
   - Once user completes login, Claude uses the authenticated sessions to navigate and apply to jobs

3. **Tab-Based Application Workflow** (preferred for external portals):
   - **Open ALL high-fit job application URLs simultaneously** — one tab per job, before filling any of them.
   - Work through each tab sequentially filling fields. **If you get stuck on any tab** (CAPTCHA wall, broken form, login required mid-flow, or any unresolvable blocker), immediately note the issue, mark that tab as "Stuck – needs manual", and **move on to the next tab**. Never halt the entire run for one stuck tab.
   - Keep going until every tab is either fully filled or explicitly stuck. At the end, report: (a) tabs ready for submit, (b) tabs stuck and why.
   - Fill ALL form fields on each tab (name, email, phone, resume upload, cover letter, screening questions) using `browser_run_code_unsafe` with `page.setInputFiles()` for file uploads — do NOT rely on the file chooser event queue.
   - For Recruitee forms specifically: use `page.evaluate(() => document.querySelector('.byHflx').click())` to check the privacy checkbox (the overlay blocks normal clicks).
   - For phone fields on Recruitee: type your phone number with the full country code prefix (e.g., `+1XXXXXXXXXX`) using `pressSequentially({delay:80})` — the explicit country code prevents libphonenumber from misdetecting your country.
   - Cover letter fields: if the form has a "Write it here instead" toggle, use the textarea (fill via `getByRole('textbox', {name:'Cover letter'})`). Raw `.txt` files are rejected; use the text field.
   - Once ALL fillable tabs are done, tell the user exactly: "X tabs are ready — go to each tab, click Send/Submit, and solve any captcha. Y tabs are stuck: [list with reason]." Do NOT attempt to submit or click Send yourself.
   - **Never** accumulate stale file chooser events. If the MCP file chooser queue gets stuck, close the browser tab (`browser_close`) to clear it — the queue lives in the MCP process but closing the page while on `about:blank` clears it.

4. **Job Search**: Enter search terms and apply filters (date posted, location, salary, etc.) via Playwright automation

   **LinkedIn only — recency filter**: When navigating to a LinkedIn Jobs search URL, append `&f_TPR=r3600` to the URL (or include it in the query string). This filters for jobs posted within the **last hour** (3600 seconds), ensuring you're seeing the freshest postings and applying before the flood of other applicants.
   
   Example LinkedIn search URL pattern:
   ```
   https://www.linkedin.com/jobs/search/?keywords=<TERMS>&location=<LOC>&f_TPR=r3600
   ```
   
   Do **not** apply this parameter on Indeed, Glassdoor, or other boards — it is LinkedIn-specific.

5. **Application Submission**: Use Playwright to fill application forms with data extracted from `$RESUME_SUMMARY` and auto-submit

**Extracting Results**: Use Playwright's `locator` and `query_selector_all` to extract structured job data without bloating context:

```javascript
// Extract visible job listing data
Array.from(document.querySelectorAll('[class*="job"], [class*="listing"], [class*="card"], tr, [role="listitem"]'))
  .slice(0, 50)
  .map(el => ({
    title: el.querySelector('h2, h3, [class*="title"]')?.textContent?.trim(),
    company: el.querySelector('[class*="company"]')?.textContent?.trim(),
    location: el.querySelector('[class*="location"]')?.textContent?.trim(),
    salary: el.querySelector('[class*="salary"]')?.textContent?.trim(),
    url: el.querySelector('a')?.href
  }))
  .filter(j => j.title)
```

**Note**: Do NOT use `get_page_text` on large job listing pages — use Playwright's `page.evaluate()` to extract only structured job data.

### Step 3: Evaluate Jobs

Score each job against the candidate's resume and preferences using the criteria in `scripts/evaluate-jobs.md`.

### Step 4: Save History & Update Applications Tracker

**Update `$JOB_APPS_TRACKER`** with all actions taken:

For each job evaluated:
1. Add row to tracking table with:
   - Job title, company, location, salary
   - Link to posting
   - **Application status**: Applied / Skipped / Saved
   - Date applied / reviewed
   - Notes (fit score, dealbreaker reason, etc.)

2. If **applied**: Use Playwright MCP to fill forms with data extracted from `$RESUME_SUMMARY` and auto-submit
3. If **skipped**: Document reason (dealbreaker, low fit, etc.)
4. If **saved for later**: Mark for manual review

**Claude UPDATES `$JOB_APPS_TRACKER`** after each application or decision.

**Format example:**

```markdown
| Date | Company | Title | Salary | Link | Status | Fit | Notes |
|------|---------|-------|--------|------|--------|-----|-------|
| 2025-01-15 | Acme Corp | Senior Engineer | 160k+ | [url] | Applied | High | Remote, strong match |
| 2025-01-15 | BadCorp | ML Engineer | 140k | [url] | Skipped | Low | Crypto - dealbreaker |
```
- ✅ Mark status as "Applied"
- ✅ Capture application URL/confirmation
- ✅ Log timestamp
- ✅ Save job posting to `data/jobs/` if high-fit

### Step 5: Apply to Top Postings (Easy Apply AND External)

Apply to **both** LinkedIn Easy Apply jobs and jobs with external career portals. Do not skip a job just because it redirects off LinkedIn.

For each **High-fit** job found:

**If LinkedIn Easy Apply:**
1. Click the Easy Apply button on the LinkedIn job page
2. Fill all form fields using data from `$RESUME_SUMMARY`
3. Upload `$RESUME_PDF` when prompted for a resume file
4. Submit and capture confirmation

**If External Apply (redirects to company careers site):**
1. Click the Apply button and follow the redirect to the employer's careers portal
2. Navigate through the application form using Playwright
3. Auto-fill fields using identity data from the `[Identity]` section of `preferences.md`:
   - Name, Email, Phone, Address — pull directly from preferences
   - For portals that require a secondary email (e.g., school/university portals), use `Email (secondary)` from preferences.md if set
   - Education, work history — pull from `$RESUME_SUMMARY`
4. Upload `$RESUME_PDF` for the resume file field
5. Answer screening questions using resume context (years of experience, skills, work authorization, etc.)
6. Submit and log confirmation URL/ID
7. **Update `$JOB_APPS_TRACKER`** with "Applied" status, external portal name, and any jobId found

**Cover Letters:** If the application form has a cover letter field (even optional), always generate and attach one. Do not skip it.
- Generate a tailored cover letter for each specific role using the job description and the candidate's resume.
- Format: 3 short paragraphs — (1) why this role/company excites you and what you bring, (2) one specific accomplishment from the resume most relevant to the JD, (3) brief close with availability and enthusiasm.
- Tone: confident, specific, no filler phrases ("I am writing to apply…", "I would be a great fit…").
- Save the cover letter as a temporary `.txt` or `.pdf` file in `data/temp/`, then upload it to the form field.
- File name: `cover-letter-[company-slug]-[req-id].txt`

**For both apply types:** If a required field is ambiguous or the form has a question that can't be answered from the resume, pause and ask the user before submitting.

For **Medium-fit** jobs:
- Still attempt to apply (both Easy Apply and external) unless there's a clear dealbreaker
- Log as "Applied" in the tracker with a medium-fit note

If can't resolve direct link:
- Note company name in `$JOB_APPS_TRACKER` → "Needs manual review"
- User can follow up manually

### Step 6: Present Results

Show only NEW High/Medium fits not in previous history.

If LinkedIn contacts were loaded, cross-reference each result's company name against the "Company" column in the CSV. Use fuzzy matching (e.g. "Google" matches "Google LLC", "Alphabet/Google"). If there's a match, include the contact's name and title.

```markdown
## Top Matches for [DATE]

### 1. [Title] at [Company]
- **Fit**: High
- **Salary**: $XXXk
- **Location**: Remote
- **Why**: [reason]
- **Network**: You know [First Last] ([Position]) at [Company]
- **Apply**: [direct employer URL]
```

Omit the "Network" line if there are no contacts at that company.

### Step 7: Next Steps

After presenting results, tell the user which jobs were applied to, which were skipped and why, and ask if they want to continue with any saved/medium-fit jobs.

### Step 8: Learn from Feedback

If user provides feedback, update `preferences.md`:
- "No agencies" → add to dealbreakers
- "Prefer AI companies" → add to nice-to-haves
- "Minimum $350k" → update salary threshold

---

## Response Format

Structure user-facing output with these sections:

1. **Top Matches** — table or list of High/Medium fits with company, role, fit rating, salary, location, network contacts, and direct URL
2. **Next Steps** — list of jobs ready to apply, stuck tabs, and any that need manual review

---

## Permissions Required

Add to `~/.claude/settings.json`:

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

## Playwright MCP & Authentication

This skill uses **Playwright MCP** for browser automation and job applications.

### Login Workflow

When logging into job boards (LinkedIn, Indeed, Glassdoor, etc.):

1. **Prompt user**: Claude will ask user to fill in their credentials
   > "I'm opening a Playwright browser window. Please log in to [job board] manually."

2. **User action**: You enter username/password directly in the Playwright browser (NOT via CLI)
   - This keeps credentials secure and never stored in CLI history
   - Playwright captures the authenticated session

3. **Auto-fill applications**: Once authenticated, Playwright auto-fills forms using data from:
   - `$RESUME_SUMMARY` (quick facts + identity from preferences.md)
   - `$RESUME_PDF` (full details if needed)

4. **Track applications**: Each application is logged to `$JOB_APPS_TRACKER` with timestamp and confirmation

### Resource Files Used

- **`data/resume/resume.pdf`** — Full resume text extracted by Claude for form filling
- **`data/resume/resume-summary.pdf`** or **`resume-summary.md`** — Key qualifications for quick auto-fill
- **`data/job-applications.md`** — Updated in real-time with:
  - Applied jobs
  - Application timestamps
  - Confirmation links/statuses
  - Skipped reasons
- **`preferences.md`** — Identity info (name, email, phone), search preferences, dealbreakers
