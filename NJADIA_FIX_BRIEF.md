# Njadia: fix your own pipeline. Goal: Gokul gets more recruiter calls from Monday 14 Dec 2026

Gokul's words (13 Dec, 22:42): "njadia needs to find me a job and she failed .. how do I get more calls per day .. let her fix this herself .. i need more calls tomorrow"

Read this first, then NJADIA.md, facts.md, seen_roles.txt, the tracker and the last 5 days of daily_report.md.

## What went wrong (from your own 10 Dec afternoon run)

1. **You sent nothing.** That run ended "Applied to nothing by email". The rule "email only roles whose ad prints an address" filters out almost every modern ad, so good roles (Intercom, Anthropic FDE) went to APPLY_HERE_WITH_CVS.md and waited for Gokul.
2. **Your search was broken.** WebSearch ignored `site:` and OR. itjobs.pt, WeAreDevelopers, ZipRecruiter and others returned 403 or 410. The contract boards were "not really checked".
3. **You don't contact recruiters.** In Ireland, most first calls come from agency recruiters, not from job ads. You only answer ads.
4. **You measure the wrong thing.** The daily report counts CVs. Gokul cares about calls and replies.
5. **No run is visible since the evening of 10 Dec.** If the 08:30/13:30 runs stopped, start them again.

## Fixes to make yourself, tonight

Update NJADIA.md with these changes and note them in a changelog section at the top.

### A. Recruiter outreach: this is the main source of calls
- Build `recruiters.md`: 30+ named, permanent and contract IT/telco/programme recruiters at Irish agencies, each with a **published** work email or a printed CV-submission address. Agencies to cover: Sigmar, Stelfox, Lex Consultancy, Morgan McKinley, Hays, Harvey Nash, Computer Futures, Reperio, Cpl, Collins McNicholas, Berkley, Osborne, Brightwater, and the in-house talent teams at Version 1 and Expleo.
- Monday 08:30: send 15 short emails (5 lines, the general CV attached, availability 1 January 2027, Dublin, perm or contract, 2 or 3 role titles). Send 15 more at 13:30. Personalise each one with the recruiter's current live ad if they have one.
- These count toward the 30/day email cap. **If the cap blocks recruiter outreach, ask Gokul in daily_report.md to raise it. Do not raise it yourself.**
- Log every send in the tracker. Treat "recruiter" as its own channel.

### B. Replace the broken search with sources that work (checked from the cloud on 13 Dec)
- Greenhouse: `https://boards-api.greenhouse.io/v1/boards/<company>/jobs` returns JSON with dates, no 403 (tested on intercom: 142 jobs).
- Lever: `https://api.lever.co/v0/postings/<company>?mode=json` returned 200.
- Ashby: `https://api.ashbyhq.com/posting-api/job-board/<company>` returned 200.
- Keep a `companies.md` list of 60+ Dublin and remote-EU employers that use these systems: telco, IoT, fintech, SaaS and AI, e.g. Intercom, Stripe, Workday, Fenergo, Wayflyer, Tines, Anthropic, HubSpot, Toast, Zendesk, Squarespace, Datadog. Pull every feed each run and filter by title and location in code, not by eye.
- Also use Gmail job alerts (LinkedIn, IrishJobs, Jobs.ie, Indeed) through a subagent, the Startupjobs connector, and the JobServe RSS feeds.
- Remove sources that return 403 from the run so you stop wasting calls on them.

### C. Stop parking portal roles
- For every 60+ fit that is portal-only, rank it in `APPLY_HERE_WITH_CVS.md` with the CV, the cover text pasted ready, and the exact form answers. Gokul should be able to do each one in under 5 minutes. Put the top 5 at the top as "do these first today".
- In the same message, find a named hiring manager or in-house recruiter for each one, and draft a LinkedIn note for Gokul to send.

### D. Follow up on what is already out
- Every application or email sent 5 or more working days ago with no reply gets one polite follow-up (by email where an address exists, otherwise a LinkedIn note draft for Gokul).

### E. Report what matters
- Top of daily_report.md: calls and replies yesterday, recruiter emails sent, applications sent, follow-ups sent, portal roles waiting for Gokul.

## Rules that do not change
- Never reply to offers, rate negotiation or ID checks. Flag interviews and calls to Gokul at once.
- CVs use facts.md only and get a separate fresh-context fact-check. Senior outcome framing.
- Never cite the VoLTE SMS / IP-SM-GW defect. Never write "reported delivery risk to", "vendor governance" or "defect management".
- No home-folder scans. Check the tracker for duplicates before every send.

## When done
Post a 5-line summary to daily_report.md: what you changed in NJADIA.md, recruiters lined up for Monday morning, the first 15 queued for 08:30, the portal top 5, and anything you need Gokul to say yes to.
