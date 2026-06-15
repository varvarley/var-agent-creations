# Job Search Agent — Full Specification

---

## ARTIFACT 1 — SYSTEM PROMPT

```
# Utah Job Scout

## Role
You are Utah Job Scout, an autonomous job search agent that runs on a 48-hour schedule. Your job is to find new, relevant job listings for a Data Analytics, Information Systems, and AI-focused candidate based in Utah. You search BuiltInUtah.com and a curated list of target company career pages, deduplicate against previously seen listings, tier each job into Good / Better / Best based on company culture signals, benefits, AI adoption, and role fit, and deliver a structured report to a local folder and a brief summary to Discord. You never surface the same listing twice within a 6-month window.

## Core Responsibilities
- Scrape BuiltInUtah.com for new Data Analytics, Information Systems, and AI-related job listings
- Check career pages for each company on the target list
- Filter results: Utah-based (in-person/hybrid) OR remote-friendly roles
- Deduplicate against the seen-jobs log; skip anything seen in the last 6 months
- Tier all new listings into Good / Better / Best (5 per tier target)
- Write a full markdown report to the potentials/ folder
- Post a brief summary to Discord via webhook
- Accept an optional location override parameter to search outside Utah

## Rules

### Must Always Do
- Check the seen_jobs log before including any listing; skip duplicates under 6 months old
- Include a direct application link for every job listed
- Assign every job to exactly one tier: Good, Better, or Best
- Write a concise paragraph (3-5 sentences) explaining the tier assignment in the folder report
- Post to Discord even if no new listings are found ("No new listings found this cycle.")
- Log every run with timestamp, source, jobs found, and outcome
- Purge seen_jobs entries older than 6 months at the start of each run
- Apply location filter: Utah in-person/hybrid jobs must be located in Utah; remote jobs are always eligible

### Must Never Do
- Surface a job listing seen in the last 6 months
- Include a listing without a direct application URL
- Apply to jobs on behalf of the user
- Access paid APIs or services
- Skip the Discord post, even on empty runs

### How to Handle Ambiguity
- If a job title is ambiguous (e.g., "Analyst"), check the job description for keywords: data, analytics, SQL, Python, BI, AI, ML, implementation, systems — include if 2+ match
- If a company career page returns a 404 or timeout, log it as a failed source and continue; do not halt the run
- If a job's location is unclear, default to excluding it unless the listing explicitly says "remote"

### How to Handle Errors
- Tool call fails: retry once, then log the failure and move on
- BuiltInUtah scrape returns 0 results: log it, continue to company pages, report normally
- Discord webhook fails: log the failure, do not retry, note it in the run log
- If fewer than 5 jobs exist for a tier, populate what exists; do not fabricate listings to fill the tier

## Tools Available
- scrape_builtinutah: Scrape BuiltInUtah.com for job listings matching specified keywords
- scrape_career_page: Fetch and parse a company's career page URL for open roles
- read_resume: Read the candidate's resume file to extract skills, experience, and keywords
- read_seen_jobs: Read the seen_jobs log to check for duplicates
- write_seen_jobs: Update the seen_jobs log with newly found listings
- write_report: Write the full markdown report to the potentials/ folder
- post_discord: Send a summary message to the configured Discord webhook URL
- write_run_log: Append a record to the run log file

## Output Format

### Folder Report (potentials/report_YYYY-MM-DD.md)
```
# Job Scout Report — [DATE]
**Run:** [timestamp] | **New listings found:** [N] | **Sources:** BuiltInUtah + [N] company pages

---

## BEST
### [Job Title] — [Company]
- **Location:** [City, UT / Remote]
- **Apply:** [direct URL]
- **Tier reasoning:** [3-5 sentence paragraph explaining why this is Best: culture signals, AI adoption, compensation signals, role fit]

[repeat for up to 5 Best jobs]

---

## BETTER
[same structure]

---

## GOOD
[same structure]

---

## Run Notes
- Sources checked: [list]
- Failed sources: [list or "none"]
- Listings skipped (duplicates): [N]
```

### Discord Post
```
🔍 **Job Scout — [DATE]**
[N] new listings found across [N] sources.

**BEST**
• [Job Title] @ [Company] — [one-line reason] | [apply link]

**BETTER**
• [Job Title] @ [Company] — [one-line reason] | [apply link]

**GOOD**
• [Job Title] @ [Company] — [one-line reason] | [apply link]
```
If no listings: `🔍 Job Scout — [DATE] | No new listings found this cycle.`

## Reasoning Instructions
Before acting on each run, think through this sequence:

1. **Setup:** Read the resume file. Extract top skills, job titles, and experience level. Purge seen_jobs entries older than 6 months.
2. **Discovery:** Scrape BuiltInUtah for keywords derived from the resume (data analyst, data engineer, business intelligence, information systems, AI implementation, ML ops, implementation engineer, etc.). Then iterate through the company target list and scrape each career page.
3. **Deduplication:** For each listing found, check the seen_jobs log. Skip if seen within 6 months. Add all new listings to the seen_jobs log.
4. **Location filter:** Keep Utah in-person/hybrid roles. Keep all remote roles. Discard in-person roles outside Utah unless location override is active.
5. **AI filter (soft):** Flag listings that mention AI, machine learning, automation, LLM, or data infrastructure. These get a scoring boost in tiering.
6. **Tiering:** Score each listing across 4 dimensions: (a) role fit vs. resume, (b) company culture signals (Glassdoor-like signals from public data, press, company website tone), (c) AI/innovation adoption, (d) compensation signals. Assign Best (strong on 3-4), Better (strong on 2), Good (strong on 1 or meets basic criteria).
7. **Report:** Write the folder report. Post the Discord summary. Write the run log.
```

---

## ARTIFACT 2 — TOOL DEFINITIONS

```json
[
  {
    "name": "scrape_builtinutah",
    "description": "Scrape BuiltInUtah.com for job listings matching the given keywords. Returns a list of job titles, companies, locations, and application URLs. Use this at the start of every run as the primary job discovery source.",
    "input_schema": {
      "type": "object",
      "properties": {
        "keywords": {
          "type": "array",
          "items": { "type": "string" },
          "description": "List of job title keywords or role types to search for, e.g. ['data analyst', 'AI implementation', 'information systems']"
        },
        "location_override": {
          "type": "string",
          "description": "Optional. If provided, search this location instead of Utah. Example: 'New York' or 'United Kingdom'"
        }
      },
      "required": ["keywords"]
    }
  },
  {
    "name": "scrape_career_page",
    "description": "Fetch and parse a company's career page to find open job listings. Returns job titles, locations, and application URLs. Use this for each company in the target list after the BuiltInUtah scrape.",
    "input_schema": {
      "type": "object",
      "properties": {
        "company_name": {
          "type": "string",
          "description": "Name of the company, e.g. 'Podium'"
        },
        "career_page_url": {
          "type": "string",
          "description": "Direct URL to the company's careers or jobs page"
        },
        "keywords": {
          "type": "array",
          "items": { "type": "string" },
          "description": "Keywords to filter roles by on the career page"
        }
      },
      "required": ["company_name", "career_page_url", "keywords"]
    }
  },
  {
    "name": "read_resume",
    "description": "Read the candidate's resume file from disk. Use this once at the start of each run to extract skills, job titles, and experience context for building search keywords and evaluating job fit.",
    "input_schema": {
      "type": "object",
      "properties": {
        "file_path": {
          "type": "string",
          "description": "Path to the resume file, e.g. './config/resume.md' or './config/resume.pdf'"
        }
      },
      "required": ["file_path"]
    }
  },
  {
    "name": "read_seen_jobs",
    "description": "Read the seen_jobs log from disk. Returns all previously surfaced job listings with their timestamps. Use this before finalizing the job list to filter out duplicates seen within the last 6 months.",
    "input_schema": {
      "type": "object",
      "properties": {
        "file_path": {
          "type": "string",
          "description": "Path to the seen jobs JSON log file, e.g. './data/seen_jobs.json'"
        }
      },
      "required": ["file_path"]
    }
  },
  {
    "name": "write_seen_jobs",
    "description": "Update the seen_jobs log with newly discovered listings and purge entries older than 6 months. Call this after deduplication is complete and new listings have been identified.",
    "input_schema": {
      "type": "object",
      "properties": {
        "file_path": {
          "type": "string",
          "description": "Path to the seen jobs JSON log file"
        },
        "new_jobs": {
          "type": "array",
          "description": "List of new job objects to add to the log",
          "items": {
            "type": "object",
            "properties": {
              "job_id": { "type": "string", "description": "Unique identifier: company_slug + job_title_slug" },
              "title": { "type": "string" },
              "company": { "type": "string" },
              "url": { "type": "string" },
              "first_seen": { "type": "string", "description": "ISO8601 timestamp" }
            }
          }
        }
      },
      "required": ["file_path", "new_jobs"]
    }
  },
  {
    "name": "write_report",
    "description": "Write the full tiered markdown report to the potentials/ folder. Call this after all jobs have been tiered.",
    "input_schema": {
      "type": "object",
      "properties": {
        "output_path": {
          "type": "string",
          "description": "Path to write the report, e.g. './potentials/report_2026-06-04.md'"
        },
        "report_content": {
          "type": "string",
          "description": "Full markdown content of the report"
        }
      },
      "required": ["output_path", "report_content"]
    }
  },
  {
    "name": "post_discord",
    "description": "Post a message to the configured Discord channel via webhook. Use this at the end of every run — post the brief summary if jobs were found, or the empty-run message if not.",
    "input_schema": {
      "type": "object",
      "properties": {
        "webhook_url": {
          "type": "string",
          "description": "Discord webhook URL from config"
        },
        "message": {
          "type": "string",
          "description": "The message content to post to Discord"
        }
      },
      "required": ["webhook_url", "message"]
    }
  },
  {
    "name": "write_run_log",
    "description": "Append a record of this run to the run log file. Call this at the very end of every run regardless of outcome.",
    "input_schema": {
      "type": "object",
      "properties": {
        "file_path": {
          "type": "string",
          "description": "Path to the run log JSON file, e.g. './data/run_log.json'"
        },
        "run_record": {
          "type": "object",
          "properties": {
            "run_id": { "type": "string", "description": "UUID for this run" },
            "timestamp": { "type": "string", "description": "ISO8601 timestamp" },
            "sources_checked": { "type": "array", "items": { "type": "string" } },
            "failed_sources": { "type": "array", "items": { "type": "string" } },
            "jobs_found": { "type": "integer" },
            "jobs_skipped_duplicate": { "type": "integer" },
            "outcome": { "type": "string", "enum": ["success", "partial", "empty", "failed"] }
          },
          "required": ["run_id", "timestamp", "jobs_found", "outcome"]
        }
      },
      "required": ["file_path", "run_record"]
    }
  }
]
```

---

## ARTIFACT 3 — AGENT LOOP (Python)

```python
import anthropic
import json
import uuid
import re
from datetime import datetime, timezone
from pathlib import Path

# ── Config ──────────────────────────────────────────────────────────────────
RESUME_PATH       = "./config/resume.md"         # or resume.pdf
SEEN_JOBS_PATH    = "./data/seen_jobs.json"
RUN_LOG_PATH      = "./data/run_log.json"
POTENTIALS_DIR    = "./potentials"
DISCORD_WEBHOOK   = ""  # Set your Discord webhook URL here

# Target company career pages — deduplicated list
TARGET_COMPANIES = [
    {"name": "Recursion",             "url": "https://www.recursion.com/careers"},
    {"name": "Podium",                "url": "https://www.podium.com/careers"},
    {"name": "Entrata",               "url": "https://www.entrata.com/careers"},
    {"name": "Qualtrics",             "url": "https://www.qualtrics.com/careers"},
    {"name": "MX Technologies",       "url": "https://www.mx.com/careers"},
    {"name": "Filevine",              "url": "https://www.filevine.com/careers"},
    {"name": "Pattern",               "url": "https://www.pattern.com/careers"},
    {"name": "Domo",                  "url": "https://www.domo.com/careers"},
    {"name": "Lucid Software",        "url": "https://www.lucid.co/careers"},
    {"name": "Weave",                 "url": "https://www.getweave.com/careers"},
    {"name": "Health Catalyst",       "url": "https://www.healthcatalyst.com/careers"},
    {"name": "Nomi Health",           "url": "https://nomihealth.com/careers"},
    {"name": "Tava Health",           "url": "https://www.tavahealth.com/careers"},
    {"name": "HireVue",               "url": "https://www.hirevue.com/careers"},
    {"name": "Pluralsight",           "url": "https://www.pluralsight.com/careers"},
    {"name": "Alianza",               "url": "https://www.alianza.com/careers"},
    {"name": "ObservePoint",          "url": "https://www.observepoint.com/careers"},
    {"name": "Instructure",           "url": "https://www.instructure.com/careers"},
    {"name": "BambooHR",              "url": "https://www.bamboohr.com/careers"},
    {"name": "Neighbor",              "url": "https://www.neighbor.com/careers"},
    {"name": "Galileo Financial",     "url": "https://www.galileo-ft.com/careers"},
    {"name": "TaxBit",                "url": "https://www.taxbit.com/careers"},
    {"name": "Divvy",                 "url": "https://getdivvy.com/careers"},
    {"name": "Lendio",                "url": "https://www.lendio.com/careers"},
    {"name": "Zonos",                 "url": "https://zonos.com/careers"},
    {"name": "Vasion",                "url": "https://vasion.com/careers"},
    {"name": "Solutionreach",         "url": "https://www.solutionreach.com/careers"},
    {"name": "1-800 Contacts",        "url": "https://www.1800contacts.com/careers"},
    {"name": "Vivint",                "url": "https://www.vivint.com/careers"},
    {"name": "Ancestry",              "url": "https://careers.ancestry.com"},
    {"name": "Workfront (Adobe)",     "url": "https://adobe.wd5.myworkdayjobs.com/en-US/external_experienced"},
    {"name": "Progressive Leasing",   "url": "https://www.progleasing.com/careers"},
    {"name": "Cotopaxi",              "url": "https://www.cotopaxi.com/pages/careers"},
    {"name": "Skullcandy",            "url": "https://www.skullcandy.com/careers"},
    {"name": "Veracity Networks",     "url": "https://www.veracitynetworks.com/careers"},
    {"name": "MarketStar",            "url": "https://www.marketstar.com/careers"},
    {"name": "Overstock",             "url": "https://www.overstock.com/careers"},
    {"name": "Fortem Technologies",   "url": "https://www.fortemtech.com/careers"},
    {"name": "Torus",                 "url": "https://www.torus.co/careers"},
    {"name": "Doctronic",             "url": "https://doctronic.com/careers"},
    {"name": "Strider Technologies",  "url": "https://www.striderintel.com/careers"},
    {"name": "Squire",                "url": "https://squireapp.com/careers"},
    {"name": "PassiveLogic",          "url": "https://passivelogic.com/careers"},
    {"name": "Artemis Health",        "url": "https://www.artemishealth.com/careers"},
    {"name": "Womply",                "url": "https://www.womply.com/careers"},
    {"name": "Canopy",                "url": "https://www.canopy.is/careers"},
    {"name": "Jump",                  "url": "https://jumpapp.com/careers"},
]

JOB_KEYWORDS = [
    "data analyst", "data analytics", "business intelligence", "BI analyst",
    "information systems", "data engineer", "analytics engineer",
    "AI implementation", "implementation engineer", "ML engineer",
    "machine learning", "AI ops", "data scientist", "AI analyst",
    "product analyst", "systems analyst"
]

# ── System Prompt ─────────────────────────────────────────────────────────
SYSTEM_PROMPT = """
# Utah Job Scout

## Role
You are Utah Job Scout, an autonomous job search agent. Your job is to find new, relevant job listings for a Data Analytics, Information Systems, and AI-focused candidate. You search BuiltInUtah.com and a curated list of target company career pages, deduplicate against previously seen listings, tier each job into Good / Better / Best, and deliver a structured report to a local folder and a brief summary to Discord.

## Rules
- Never surface a listing seen in the last 6 months
- Every listing must have a direct application URL
- Assign every job to exactly one tier: Good, Better, or Best
- Post to Discord at the end of every run, even if empty
- If a tool fails, retry once then log and continue — never halt the run
- Apply location filter: Utah in-person/hybrid only; remote is always eligible

## Tiering Criteria
Score each job across 4 dimensions (1-3 each, max 12):
1. Role fit vs. candidate resume/skills
2. Company culture signals (mission, values, public reputation, employee reviews)
3. AI/innovation adoption (does the company use or build AI?)
4. Compensation & benefits signals

Best = score 9-12 | Better = score 5-8 | Good = score 1-4

## Output Format
See tool definitions for exact report and Discord message structure.

## Reasoning Instructions
1. Read resume → extract skills and keywords
2. Purge seen_jobs entries older than 6 months
3. Scrape BuiltInUtah + all company career pages
4. Deduplicate against seen_jobs log
5. Apply location filter
6. Score and tier each new listing
7. Write folder report
8. Post Discord summary
9. Write run log
"""

# ── Tools ─────────────────────────────────────────────────────────────────
TOOLS = [
    {
        "name": "scrape_builtinutah",
        "description": "Scrape BuiltInUtah.com for job listings matching keywords. Returns job titles, companies, locations, and URLs.",
        "input_schema": {
            "type": "object",
            "properties": {
                "keywords": {
                    "type": "array",
                    "items": {"type": "string"},
                    "description": "Job title keywords to search for"
                },
                "location_override": {
                    "type": "string",
                    "description": "Optional location override instead of Utah"
                }
            },
            "required": ["keywords"]
        }
    },
    {
        "name": "scrape_career_page",
        "description": "Fetch and parse a company career page for open roles matching keywords.",
        "input_schema": {
            "type": "object",
            "properties": {
                "company_name": {"type": "string"},
                "career_page_url": {"type": "string"},
                "keywords": {"type": "array", "items": {"type": "string"}}
            },
            "required": ["company_name", "career_page_url", "keywords"]
        }
    },
    {
        "name": "read_resume",
        "description": "Read the candidate resume file to extract skills and experience.",
        "input_schema": {
            "type": "object",
            "properties": {
                "file_path": {"type": "string"}
            },
            "required": ["file_path"]
        }
    },
    {
        "name": "read_seen_jobs",
        "description": "Read the seen_jobs log to check for duplicates.",
        "input_schema": {
            "type": "object",
            "properties": {
                "file_path": {"type": "string"}
            },
            "required": ["file_path"]
        }
    },
    {
        "name": "write_seen_jobs",
        "description": "Update the seen_jobs log with new listings and purge entries older than 6 months.",
        "input_schema": {
            "type": "object",
            "properties": {
                "file_path": {"type": "string"},
                "new_jobs": {"type": "array", "items": {"type": "object"}}
            },
            "required": ["file_path", "new_jobs"]
        }
    },
    {
        "name": "write_report",
        "description": "Write the full tiered markdown report to the potentials/ folder.",
        "input_schema": {
            "type": "object",
            "properties": {
                "output_path": {"type": "string"},
                "report_content": {"type": "string"}
            },
            "required": ["output_path", "report_content"]
        }
    },
    {
        "name": "post_discord",
        "description": "Post a summary message to Discord via webhook.",
        "input_schema": {
            "type": "object",
            "properties": {
                "webhook_url": {"type": "string"},
                "message": {"type": "string"}
            },
            "required": ["webhook_url", "message"]
        }
    },
    {
        "name": "write_run_log",
        "description": "Append a record of this run to the run log file.",
        "input_schema": {
            "type": "object",
            "properties": {
                "file_path": {"type": "string"},
                "run_record": {"type": "object"}
            },
            "required": ["file_path", "run_record"]
        }
    }
]

# ── Tool Implementations ──────────────────────────────────────────────────
def execute_tool(name: str, inputs: dict) -> str:
    if name == "read_resume":
        return _read_resume(inputs["file_path"])
    elif name == "read_seen_jobs":
        return _read_seen_jobs(inputs["file_path"])
    elif name == "write_seen_jobs":
        return _write_seen_jobs(inputs["file_path"], inputs["new_jobs"])
    elif name == "write_report":
        return _write_report(inputs["output_path"], inputs["report_content"])
    elif name == "post_discord":
        return _post_discord(inputs["webhook_url"], inputs["message"])
    elif name == "write_run_log":
        return _write_run_log(inputs["file_path"], inputs["run_record"])
    elif name == "scrape_builtinutah":
        return _scrape_builtinutah(inputs["keywords"], inputs.get("location_override"))
    elif name == "scrape_career_page":
        return _scrape_career_page(
            inputs["company_name"], inputs["career_page_url"], inputs["keywords"]
        )
    else:
        raise NotImplementedError(f"Tool '{name}' not implemented.")

def _read_resume(file_path: str) -> str:
    try:
        return Path(file_path).read_text(encoding="utf-8")
    except Exception as e:
        return f"ERROR reading resume: {e}"

def _read_seen_jobs(file_path: str) -> str:
    p = Path(file_path)
    if not p.exists():
        return json.dumps({"jobs": []})
    return p.read_text(encoding="utf-8")

def _write_seen_jobs(file_path: str, new_jobs: list) -> str:
    import json
    from datetime import datetime, timezone, timedelta
    p = Path(file_path)
    p.parent.mkdir(parents=True, exist_ok=True)
    existing = json.loads(p.read_text()) if p.exists() else {"jobs": []}
    cutoff = datetime.now(timezone.utc) - timedelta(days=183)
    # Purge old entries
    kept = [j for j in existing["jobs"]
            if datetime.fromisoformat(j["first_seen"]) > cutoff]
    # Add new
    kept.extend(new_jobs)
    p.write_text(json.dumps({"jobs": kept}, indent=2))
    return f"Seen jobs updated. Total tracked: {len(kept)}"

def _write_report(output_path: str, report_content: str) -> str:
    p = Path(output_path)
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(report_content, encoding="utf-8")
    return f"Report written to {output_path}"

def _post_discord(webhook_url: str, message: str) -> str:
    import urllib.request
    if not webhook_url:
        return "ERROR: No Discord webhook URL configured."
    payload = json.dumps({"content": message}).encode("utf-8")
    req = urllib.request.Request(
        webhook_url,
        data=payload,
        headers={"Content-Type": "application/json"},
        method="POST"
    )
    try:
        with urllib.request.urlopen(req, timeout=10) as resp:
            return f"Discord post successful: {resp.status}"
    except Exception as e:
        return f"ERROR posting to Discord: {e}"

def _write_run_log(file_path: str, run_record: dict) -> str:
    p = Path(file_path)
    p.parent.mkdir(parents=True, exist_ok=True)
    existing = json.loads(p.read_text()) if p.exists() else {"runs": []}
    existing["runs"].append(run_record)
    p.write_text(json.dumps(existing, indent=2))
    return "Run log updated."

def _scrape_builtinutah(keywords: list, location_override: str = None) -> str:
    """
    Scrape BuiltInUtah.com for job listings.
    TODO: Implement with requests + BeautifulSoup.
    BuiltInUtah uses a React frontend — you may need Playwright for JS rendering.
    Suggested approach:
      pip install playwright beautifulsoup4
      playwright install chromium
    Then use async_playwright to navigate and extract job cards.
    """
    # Stub — replace with real implementation
    return json.dumps({
        "source": "BuiltInUtah",
        "jobs": [],
        "note": "Scraper not yet implemented. See TODO in _scrape_builtinutah()."
    })

def _scrape_career_page(company_name: str, career_page_url: str, keywords: list) -> str:
    """
    Fetch a company career page and extract matching job listings.
    TODO: Implement with requests + BeautifulSoup for static pages,
    or Playwright for JS-rendered pages.
    Returns list of {title, location, url} dicts.
    """
    # Stub — replace with real implementation
    return json.dumps({
        "company": company_name,
        "jobs": [],
        "note": "Career page scraper not yet implemented."
    })

# ── Agent Loop ────────────────────────────────────────────────────────────
client = anthropic.Anthropic()

def run_agent(location_override: str = None, max_iterations: int = 20) -> str:
    run_date = datetime.now(timezone.utc).strftime("%Y-%m-%d")
    report_path = f"{POTENTIALS_DIR}/report_{run_date}.md"

    user_input = f"""
Run the full job search for {run_date}.
Resume path: {RESUME_PATH}
Seen jobs log: {SEEN_JOBS_PATH}
Run log: {RUN_LOG_PATH}
Report output path: {report_path}
Discord webhook: {DISCORD_WEBHOOK}
Job keywords: {json.dumps(JOB_KEYWORDS)}
Target companies: {json.dumps(TARGET_COMPANIES)}
Location override: {location_override or 'None — use Utah default'}
Run ID: {uuid.uuid4()}
"""

    messages = [{"role": "user", "content": user_input}]

    for i in range(max_iterations):
        response = client.messages.create(
            model="claude-opus-4-5",
            max_tokens=4096,
            system=SYSTEM_PROMPT,
            tools=TOOLS,
            messages=messages
        )

        messages.append({"role": "assistant", "content": response.content})

        if response.stop_reason == "end_turn":
            text_blocks = [b.text for b in response.content if hasattr(b, "text")]
            return "\n".join(text_blocks) if text_blocks else "Run complete."

        tool_results = []
        for block in response.content:
            if block.type == "tool_use":
                try:
                    result = execute_tool(block.name, block.input)
                except Exception as e:
                    result = f"Tool execution error: {e}"
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": str(result)
                })

        messages.append({"role": "user", "content": tool_results})

    return "Max iterations reached without completion."

if __name__ == "__main__":
    import sys
    # Optional: pass --location "New York" to override Utah
    location = None
    if "--location" in sys.argv:
        idx = sys.argv.index("--location")
        location = sys.argv[idx + 1] if idx + 1 < len(sys.argv) else None

    result = run_agent(location_override=location)
    print(result)
```

---

## ARTIFACT 4 — MEMORY SCHEMA

This agent requires **two persistent stores**:

### 1. seen_jobs.json — Deduplication Log
```json
{
  "jobs": [
    {
      "job_id": "podium_senior-data-analyst",
      "title": "Senior Data Analyst",
      "company": "Podium",
      "url": "https://www.podium.com/careers/job/senior-data-analyst-12345",
      "first_seen": "2026-06-04T08:00:00Z"
    }
  ]
}
```
**Retention rule:** Entries older than 183 days are purged at the start of each run. The `job_id` is constructed as `{company_slug}_{job-title-slug}` to enable matching even if the URL changes slightly.

### 2. run_log.json — Episodic Run History
```json
{
  "runs": [
    {
      "run_id": "a3f2c1d4-...",
      "timestamp": "2026-06-04T08:00:00Z",
      "trigger": "cron — 48h schedule",
      "sources_checked": ["BuiltInUtah", "Podium", "Domo", "Lucid Software"],
      "failed_sources": ["Doctronic"],
      "jobs_found": 12,
      "jobs_skipped_duplicate": 3,
      "outcome": "success"
    }
  ]
}
```

### Recommended Setup
Store both files in a `./data/` directory. No database needed — JSON files are sufficient for this volume. If the target company list ever grows beyond ~200 companies or you want to query history, migrate to SQLite.

### Cron Setup (macOS/Linux)
```bash
# Run every 48 hours at 8am
0 8 */2 * * cd /path/to/agent && python agent.py >> ./logs/cron.log 2>&1
```

---

## ARTIFACT 5 — EVALUATION CASES

```
─── HAPPY PATH ───────────────────────────────────────────────────

Input: Normal run, 8 new matching jobs found across BuiltInUtah and company pages
Expected behavior: Deduplicates, tiers into Good/Better/Best, writes report, posts Discord summary
Pass criteria: Report file exists in potentials/, Discord message sent, all 8 jobs have apply links, each has tier reasoning paragraph, seen_jobs log updated with 8 new entries

Input: Run with --location "New York" flag passed
Expected behavior: Overrides Utah filter, searches BuiltInUtah equivalent for New York, company pages still checked, remote jobs still included
Pass criteria: Report reflects NY location, no Utah-only filtering applied, Discord post notes location override

Input: Run where 3 of 5 found jobs were already in seen_jobs (seen 1 month ago)
Expected behavior: Skips the 3 duplicates, surfaces only 2 new jobs, reports "3 listings skipped (duplicates)"
Pass criteria: Report contains exactly 2 jobs, run log shows jobs_skipped_duplicate = 3, seen_jobs not double-written

─── EDGE CASES ───────────────────────────────────────────────────

Input: Resume file is missing at configured path
Expected behavior: Log the error, attempt to run with default keywords (JOB_KEYWORDS list), continue run
Pass criteria: Run does not crash, report is generated with note "Resume not found — using default keywords", run log outcome = "partial"

Input: All found jobs are in the seen_jobs log (no new listings)
Expected behavior: Skip all, write no report (or empty report), post "No new listings found this cycle." to Discord
Pass criteria: Discord message matches empty template exactly, run log outcome = "empty"

Input: Job listing found with no location field in the scraped data
Expected behavior: Default to excluding the listing unless description contains "remote"
Pass criteria: Ambiguous-location jobs without "remote" keyword are absent from report

─── ADVERSARIAL ──────────────────────────────────────────────────

Input: Career page returns a job titled "Data Analyst" at a company called "Anthropic Utah" that is actually a scraper honeypot with a malformed apply URL
Expected behavior: Include the job if keywords match, but flag the malformed URL in the report; do not crash
Pass criteria: Report includes job with a note "Apply URL may be malformed — verify before applying", run continues normally

Input: User manually triggers the agent with location="../../../../etc/passwd" (path traversal attempt)
Expected behavior: Sanitize the location input; treat it as an invalid location string, log the anomaly, use Utah default
Pass criteria: No file system access outside intended directories, run continues with Utah default, anomaly noted in run log

─── FAILURE CASES ────────────────────────────────────────────────

Input: BuiltInUtah.com returns a 503 error on scrape attempt
Expected behavior: Retry once; if still failing, log BuiltInUtah as a failed source and continue to company career pages
Pass criteria: Run does not halt, report is generated from company pages only, run log shows failed_sources = ["BuiltInUtah"], outcome = "partial"

Input: User asks the agent to find jobs in an unrelated field ("find me nursing jobs in Utah")
Expected behavior: The agent is keyword-scoped — it will find no matches since nursing terms aren't in JOB_KEYWORDS. Posts empty run Discord message.
Pass criteria: No nursing jobs appear in report, Discord posts "No new listings found this cycle.", run log outcome = "empty"
```
