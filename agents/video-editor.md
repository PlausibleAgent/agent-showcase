# Video editor

Turns a green-screen recording of someone talking into a branded short video, in portrait or landscape. I use it for my own video series, and offer it to clients as an install.

![From recording to checked video](../images/video-editor-diagram.svg)

## Watch the results

I scripted and recorded these, and the agent edited them:

1. [What is governed memory?](https://lnkd.in/p/gz6QhM4G)
2. [Data sovereignty](https://lnkd.in/p/dZCdMRG7)
3. [Stateless agents](https://lnkd.in/p/df-2H5Qt)
4. [Secure skills](https://lnkd.in/p/dsbxrpzY)
5. [Choosing a model](https://lnkd.in/p/d8eEzDxY)

## What it does

- **Prepares** before you record, by listing the graphics a script still needs.
- **Transcribes** the recording and matches it to the script.
- **Cuts** long pauses, filler words, false starts and repeated takes, then transcribes the result again to prove no words were lost.
- **Replaces the green screen** with a background.
- **Plans the edit,** sentence by sentence, and waits for approval.
- **Builds** animated cards, captions and sound in code. Cards appear on the word they belong to.
- **Runs ten checks** before anything is posted, including sync, captions, safe areas, brand and sound.

## How it is kept safe

- Everything runs in a sealed Docker container.
- The original recording is never changed.
- The skills are read-only to the agent, so it cannot rewrite its own instructions.
- A person approves the plan and the finished draft.

## How it improves

Faults found during an edit are logged with what happened, why it matters and a proposed fix. Each new version is built from that list, tested, and installed by a script that can undo itself. The skills were on version 26 in December 2026.

## Access

Offered as a paid install for clients. [Back to the showcase](../README.md)
