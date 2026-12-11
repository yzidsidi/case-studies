# Case studies

Data-quality and automation tools I designed and built as a Research Analyst at SwapsMonitor (London, 2025–2026), working on market infrastructure reference data. Both were built with Claude as my AI coding partner: I designed the rules, tested on live data and drove adoption.

These are descriptions only. The tools, their code and their data belong to SwapsMonitor and are not shared here.

## 1. XC Update Checker

A browser tool that checks the day's ECB and Federal Reserve public-appearance updates before release.

- **Problem:** around 5 updates a day were copied by hand from a team chat and emails into the appearance file, and small slips got through: a lost "--" separator, a missing clock code, a mistyped time, a surname left off.
- **What it does:** cross-checks every update across three sources (chat post, email, system diffs), including time-zone conversions; flags copying slips on the row in plain English while leaving the reviewer's wording choices alone; produces paste-ready rows for 37 ECB and Fed centres and drafts the team chat reply.
- **Testing:** 23 logic tests and 14 browser checks built from real update emails; no false flags on 68 real appearance rows.
- **Rollout:** trialled on live updates from November 2026, presented to colleagues, handed over with a guide and source pack.
- **Built with:** HTML/JavaScript (single file, no installation, nothing leaves the page), Claude.

[Read the one-page case study (PDF)](xc-update-checker.pdf)

## 2. Automated daily check of stock exchange and central bank closures

An AI agent that runs the team's daily market-closures check every weekday at 4 PM London time.

- **Problem:** every weekday the team opened around 50 stock exchange and central bank websites one by one to confirm whether each market traded that day. Each site needs its own reading, and a short-notice closure is easy to miss.
- **What it does:** opens each website in a browser, reads it using the team's note for that market and marks it open, closed or pre-open; adds each run's table to a running archive, newest first; lists every page that failed to load, moved or no longer shows the expected date.
- **How it was built:** an n8n prototype covering 20 priority exchanges (February 2026) showed where simple page fetches fall short on JavaScript-heavy pages and PDFs; the check then moved to Claude running as a scheduled task with browser control.
- **Rule:** "open" means the market traded that day, not that it is trading at the moment of the check.
- **Built with:** Claude (scheduled AI agent with browser automation), n8n for the prototype.

[Read the summary (PDF)](daily-closures-check.pdf)

## Related

- [central-bank-tracker](https://github.com/yzidsidi/central-bank-tracker): tracking and forecasting central bank decisions with Python
- [LinkedIn](https://www.linkedin.com/in/yassine-zouhair-idsidi-626571180/)
