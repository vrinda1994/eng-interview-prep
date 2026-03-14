  # Recruitment Pipeline Status Tracker

Scan my Gmail for recruitment-related emails and produce a prioritized pipeline status table.

**Default lookback: 14 days.** If an argument is provided (e.g., `30d`), use that instead.
Argument: $ARGUMENTS

## CRITICAL CONSTRAINTS

- **Do NOT use `format: "metadata"`** — it returns empty payloads with the gws CLI. Always use `format: "full"`.
- **Do NOT pipe gws output to python3** — use `jq` for JSON parsing instead.
- **Use subagents for parallel fetching** — dispatch up to 5 background agents to fetch message metadata in parallel batches. Each agent handles a batch of ~25 message IDs.

## Instructions

Execute the following two-pass process. Do NOT skip steps or summarize early.

### Pass 1: Fetch & Filter

1. Run this command to get all candidate message IDs:

```bash
gws gmail users messages list --params '{"userId": "me", "q": "newer_than:{LOOKBACK} (recruiter OR recruiting OR hiring OR \"talent acquisition\" OR \"job application\" OR interview OR \"coding assessment\" OR \"offer letter\" OR \"we regret\" OR \"application status\" OR opportunity OR position OR role OR \"phone screen\" OR \"onsite\" OR \"technical interview\" OR \"take home\" OR \"coding challenge\" OR assessment)", "maxResults": 50}' --page-all --page-limit 10 2>/dev/null
```

Replace `{LOOKBACK}` with the lookback duration (default `14d`, or the user-provided argument).

Extract all message IDs from the NDJSON output. Each line is a JSON page with a `messages` array.

2. **Parallel metadata fetch using subagents:** Split the message IDs into batches of ~25. Dispatch one background Agent per batch. Each agent should run a bash for-loop that fetches metadata using `format: "full"` and extracts From, Subject, Date, and Snippet using jq:

```
For each agent, provide this prompt:

"Fetch Gmail message metadata for these IDs and return the results. Run this single Bash command:

```bash
for id in {BATCH_OF_IDS}; do
  echo "=== $id ==="
  gws gmail users messages get --params "{\"userId\": \"me\", \"id\": \"$id\", \"format\": \"full\"}" 2>/dev/null | jq -r '
    (.payload.headers | map(select(.name == "From" or .name == "Subject" or .name == "Date")) | map(.name + ": " + .value) | join("\n")),
    ("Snippet: " + .snippet[:200])
  '
done
```

Return ALL output exactly as printed — do not summarize or filter."
```

Launch all batch agents in parallel using `run_in_background: true`. Wait for all to complete.

3. Collect results from all agents. From the metadata, identify which emails are **actual recruitment interactions** — direct communication with recruiters, hiring managers, talent acquisition, interview schedulers, or the user's own replies to these.

**EXCLUDE these as noise:**
- LinkedIn Job Alerts (from `jobalerts-noreply@linkedin.com`)
- LinkedIn newsletters (from `newsletters-noreply@linkedin.com`)
- LinkedIn InMail notifications that are clearly mass outreach (use judgment)
- Substack newsletters
- Career coaching / resume services outreach
- Meetup / event invitations (AI Tinkerers, etc.)
- Interview Kickstart or similar course marketing
- LeetCode digests
- Any promotional / marketing email that isn't a direct recruiter-to-candidate interaction
- Otter.ai meeting summaries (but note the meeting happened — check who the meeting was with)
- Google Calendar notifications (but note the scheduled event — check who it's with)

### Pass 2: Deep Read & Classify

4. For each recruitment-flagged message, if the snippet doesn't contain enough detail to classify, fetch the full message body using `format: "full"`.

5. **IMPORTANT: Search for ALL emails from each identified company** — don't rely only on the broad search. For each company found, run a targeted search to catch emails that the broad query may have missed:

```bash
gws gmail users messages list --params '{"userId": "me", "q": "newer_than:{LOOKBACK} from:@company-domain.com", "maxResults": 10}' 2>/dev/null
```

Dispatch these company-specific searches as parallel background agents (one agent per 3-4 companies). This prevents missing critical emails like availability requests or scheduling confirmations.

6. Group messages by company (using sender domain, subject line, and thread context).

7. For each company, determine:
   - **Company name**
   - **Role** (if mentioned, otherwise "Unknown")
   - **Status** — one of:
     - **Applied** — application submitted, no response yet
     - **Screening** — recruiter outreach, phone screen scheduled or completed
     - **Interview** — technical/onsite interviews in progress or being scheduled
     - **Assessment** — take-home or coding challenge pending/submitted
     - **Offer** — offer received
     - **Rejected** — rejection received or the user's response indicates closure ("look forward to future opportunities" = rejected)
     - **Ghosted** — no response in 14+ days after the user's last interaction
   - **Last contact date**
   - **Next action** — specific, actionable (e.g., "Submit availability via ModernLoop", "Prepare for interview on Mar 25")
   - **Urgent** — needs action within 7 days from today

### Output

8. Present the results as:

**First: Urgent items** (action needed within 7 days) as a highlighted list with specific deadlines.

**Then: Full pipeline table** sorted by last contact date (most recent first):

| # | Company | Role | Status | Last Contact | Next Action |
|---|---------|------|--------|-------------|-------------|

**Then: Upcoming scheduled events** (interviews, calls, meetings) with dates and times.

**Finally: Summary** — total active companies, count by status.

## Important

- Be thorough. The user's top priority is ACCURACY. Do not miss emails that require action.
- When in doubt about whether an email is recruitment-related, include it.
- Pay special attention to: availability requests, interview scheduling, assessment invitations, and follow-ups from recruiters.
- Calendar invitations and ModernLoop/GoodTime/Calendly links indicate active scheduling — flag these.
- If you see the user's own reply saying things like "looking forward to future opportunities" or "thanks for letting me know", that typically means rejection.
- Process ALL pages of results. Do not stop after the first 50 messages.
