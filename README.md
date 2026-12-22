# Agent showcase

AI agents I have designed, built and run on my own work, by [Gareth Newman](https://www.linkedin.com/in/gareth-newman-gg).

I am a founder, not a career developer. I built these with Claude Code to do real jobs in my business: record and write up meetings, edit videos, research accounts and draft content. This page shows what each one does and how it is kept safe. The code is in private repositories and is available on request.

| Agent | What it does | Status |
|---|---|---|
| [Personal assistant](agents/personal-assistant.md) | Turns recorded meetings into checked notes, action items and CRM updates, on your own PC | In use |
| [Video editor](agents/video-editor.md) | Turns a green-screen recording into a branded, captioned video | In use, offered as a client install |
| [B2B sales analyst](agents/b2b-sales-analyst.md) | Turns account research and CRM exports into call briefs and draft openers | In use, tested end to end on real leads |
| [Writing agent](agents/writing-agent.md) | Drafts blog and LinkedIn posts from a research library and house style guides | Working, rebuild planned |
| [Plausible Agentic OS](agents/plausible-agentic-os.md) | A design for running many agents together: one governed brain for every AI agent a company runs | First version built and run, second in design |

![Meeting dashboard of the personal assistant, with invented data](images/personal-assistant-meetings.png)

*The personal assistant's dashboard. Every person, company and meeting shown is invented.*

## How I build agents

- **Seal first.** Each agent runs Claude Code in its own Docker container. It reaches only the services it needs, through a proxy, and sees only the folders it is given.
- **The agent drafts, a person decides.** Agents suggest, and nothing is sent, published or changed in a list until someone approves it.
- **Plain code where plain code will do.** Scripts handle arithmetic, checks and file handling. The model handles judgement.
- **Outside text is data, not instructions.** Web pages and emails can carry text written to steer an AI, so an agent that reads them is sealed, and told to report such text and not follow it.
- **Failures are recorded.** Mistakes found in testing and use are written down, and the next version is built from that list.

## Seeing the code

The code is not in this repository. If you would like to see how one of these is built, [message me on LinkedIn](https://www.linkedin.com/in/gareth-newman-gg) and tell me which agent and why. I share private repositories with individuals, on terms agreed with each person.

All rights reserved. See [LICENSE](LICENSE.md).
