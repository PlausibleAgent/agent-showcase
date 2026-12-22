# Personal assistant

Records your online meetings, writes them up, checks its own notes and keeps a small CRM, all from your own Windows PC. I built it to replace a paid meeting-notes service, so that my recordings stay with me.

![How a meeting becomes checked notes](../images/personal-assistant-diagram.svg)

## What it does

- **Records** each meeting with OBS as two audio tracks: you, and everyone else.
- **Transcribes** it on your PC, with speakers labelled.
- **Writes the notes:** decisions, action items with owners and dates, open questions, and sections suited to the type of meeting.
- **Checks the notes.** A separate pass compares them with the transcript and lists anything doubtful for you to settle.
- **Answers to its own name** in the meeting, so you can give it instructions out loud.
- **Learns your names and terms,** including the ways speech recognition mishears them.
- **Answers questions** about past meetings in a chat window.
- **Suggests updates** to your contacts, vocabulary and CRM. Nothing changes until you confirm it.
- **Prepares you for the next call,** by person or by company.

## Give it a name, then talk to it

You choose the assistant's name when you set it up. Say that name in a meeting, followed by an instruction, and it acts on it when it writes the notes. In these examples the assistant is called Max:

- "Max, action for me: send Priya the pricing sheet by Friday."
- "Max, note that Priya wants a pilot first."
- "Max, file this meeting under Consulting."
- "Max, move Northwind to proposal."
- "Max, off the record." Then later: "Max, back on the record."

Only your own microphone counts, so a guest saying the name changes nothing. The notes list every instruction as applied or not applied, with the reason. CRM changes still wait for you to confirm them.

## Screenshots

These are real screenshots of the dashboard running on invented data. Every person, company and meeting shown is made up.

**Meetings and open actions.** The first screen shows what you owe, what others owe you and your recent meetings, by area of work.

![Dashboard with open actions and recent meetings](../images/personal-assistant-meetings.png)

**Ask about a meeting you half remember.** Here the owner has only a first name and a vague idea of the subject. The reply was written for this example, to show the kind of answer it gives.

![Chat window answering a vague question about a past meeting](../images/personal-assistant-chat.png)

**New people and new spellings.** The assistant notices people it has not met and words the transcriber got wrong. It shows the line it heard, and you confirm, correct or deny.

![New people and misheard words waiting for approval](../images/personal-assistant-new-people-and-terms.png)

**Vocabulary.** Each name or term is kept with the ways it gets misheard, and later transcripts are corrected from this list. The assistant's own name is on it too.

![Vocabulary list with correct spellings and mishearings](../images/personal-assistant-vocabulary.png)

**Notes for one meeting.** Each decision and action links to the moment it was said.

![Meeting notes panel](../images/personal-assistant-notes.png)

**CRM.** The assistant heard a company name it could not match, so it asks.

![CRM pipeline with suggestions to review](../images/personal-assistant-crm.png)

**Meeting prep.** What you owe them, what they owe you and what was decided.

![Meeting prep for a company](../images/personal-assistant-prep.png)

## How it is kept safe

- The container that hears your audio has no network connection.
- The container that writes the notes gets text, never audio, and can reach only Anthropic.
- The dashboard has no route to the internet and opens only on your PC.
- The transcript text does go to Anthropic, because that is where the model runs.
- Each container has self-tests that check its seal.
- It went through repeated audits, including a security audit, with fixes after each.

## Built with

Claude Code, the Claude Agent SDK, Docker, OBS Studio, and open speech models run through sherpa-onnx.

## Access

For personal use, on request. [Back to the showcase](../README.md)
