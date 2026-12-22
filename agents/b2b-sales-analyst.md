# B2B sales analyst

A sealed analyst for sales work. You hand it account research, CRM exports or email threads, and it writes back a diagnosis or a draft you can send yourself. It cannot browse the web, send anything or change your CRM.

![How a job runs](../images/b2b-sales-analyst-diagram.svg)

## What it does

- **Finds an opening angle** for one target company, based on what that company visibly does.
- **Writes a one-page call brief** before a meeting.
- **Writes a handoff brief** for the person making first contact.
- **Audits a pipeline** to separate live deals from dead ones.
- **Reviews** targeting, outbound sequences, follow-ups and lost deals.

It says what it could not verify. Every report lists missing data and the approvals needed.

## Sample output

- [Pipeline audit](../samples/sales-analyst-pipeline-audit.md): figures produced by the agent's own script on a made-up deal list.
- [Opening angle for one company](../samples/sales-analyst-opening-angle.md): an illustration of the report format, for an invented company.

## Tested on real leads

In November 2026 I ran it end to end on a real lead list, through seven jobs from ranking the list to call preparation. Its quotes were checked against the source material, and all seven jobs passed. Two examples of what it caught:

- a job advert filed under the wrong company, because the names were similar
- a gap in the research that the research file said was not there

The test also found faults in the skills that feed it, and I fixed those.

## How it is kept safe

It reads two risky things at once: private sales data, and web pages that may contain text written to steer an AI. So:

- It has no web access. Its only way out is to Anthropic, where the model runs.
- Commands it runs have no network at all and cannot see its login.
- What you hand it is read-only, and it can deliver files to one folder only.
- It is told to report instruction-like text, not follow it. The seal holds even if that fails.

What the seal cannot stop is a misleading report, so every report is treated as a draft.

## Built with

Claude Code and Docker. The 30 sales skills are an open-source pack by Marek Dabrowski / AdLume (MIT licence). My work is the sealed container, its rules and checks, and the separate research skills that prepare its material.

[Back to the showcase](../README.md)
