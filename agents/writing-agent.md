# Writing agent

Drafts blog and LinkedIn posts for my gaming company, Plausible Gaming, in its house style and backed by published research. I also used it on the copy for [plausible.gg](https://plausible.gg).

![From topic to edited post](../images/writing-agent-diagram.svg)

## What it does

- **Reads the style, audience and product guides** at the start of every run.
- **Picks research** from a library of 68 papers across 11 themes, using an index to choose.
- **Reads each chosen paper in full** and cites only the paper, never the index.
- **Drafts** a blog post or a concise LinkedIn post, with a prompt for the matching graphic.
- **Checks its own claims** before showing the draft. A product feature that has not launched cannot be described as live.
- **Colour-codes its output,** so the editor can tell the post, the graphics prompts and the edit notes apart at a glance.
- **Leaves notes** for the human editor. The target is no more than 20 minutes of editing per blog post.

## Sample output

One topic, start to finish, as the agent handed it over for editing:

- [Full blog draft](../samples/writing-agent-blog-post.md), with research citations, graphics prompts for the design agent and notes for the human editor.
- [LinkedIn companion post](../samples/writing-agent-linkedin-post.md), with its own graphic recommendation.

## How it is kept safe

- It runs in a sealed Docker container that can reach only Anthropic.
- The research library and product facts are read-only.
- It publishes nothing. A person edits and posts.

## Status

This is one of my earliest agents. I plan to rebuild it with a grading rubric, using pairs of first drafts and human-edited versions as the examples.

[Back to the showcase](../README.md)
