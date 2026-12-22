[Agent showcase](../README.md) / [Writing agent](../agents/writing-agent.md)

# Sample: a full blog draft

*This is the writing agent's draft for Plausible Gaming, as handed over for human editing. The placeholders and edit notes are left in on purpose. Figures are as they stood when it was written. "LFG" means looking for group: finding people to play with.*

**What to look for**

- **Research:** three sources, named where they are used. The edit notes say how each was handled.
- **Graphics:** green notes mark where each one goes. The [prompts for the design agent](#design-prompts-for-claude-design) are at the end.
- **Human review:** the [edit notes](#human-edit-notes-estimated-10-15-minutes) list what the editor must check, including a claim the agent left out because it could not verify it.

The [LinkedIn companion post](writing-agent-linkedin-post.md) was written from this draft.

**Colour key**

Plain text is the blog post itself.

> [!TIP]
> **Green:** where a graphic goes.

<!-- -->

> [!NOTE]
> **Blue:** a prompt to paste into the design agent.

<!-- -->

> [!IMPORTANT]
> **Purple:** a note for the human editor.

**Corrected for this page:** one sentence about the Activision paper. The draft put the word "collapses" in quotation marks and said almost no players were left; the paper does not say that, so the sentence now matches the source.

---

## Why Your LFG Channel Died (And the Matching Math That Killed It)

**Meta Description:** Your Discord LFG channel didn't die because your community got lazy. It died because of a matching problem no single server can solve. Here's the fix.

> [!TIP]
> **HERO GRAPHIC:** Use the provided hero graphic prompt

You remember when the `#lfg` channel was the heartbeat of your server.

People posted at all hours. Squads formed in minutes. Someone would drop "anyone for ranked?" and three replies landed before the message finished loading. Your server felt alive because the matching worked.

Now scroll through it. A post from six hours ago with no replies. A "still looking?" from yesterday that never got an answer. A regular who used to host every night and hasn't opened the channel in weeks. The community didn't leave because they stopped caring. They left because the channel stopped working, and a dead LFG channel takes the rest of the server down with it.

Here's the part most owners get wrong: this wasn't your fault, and it wasn't your community's fault. It's a math problem. And once you see the math, the fix is obvious.

### Why This Matters Right Now

An LFG channel is only as good as the pool of people it can match. That's the whole game.

When your server was small and tight, that pool was dense enough to work — enough overlapping schedules, ranks, and regions that most posts found a decent answer. But good matching needs more than a warm body who clicked "join." It needs alignment on **skill, region, language, and playstyle**. Miss on any of those and the match technically happened, but the game was miserable: the smurf stomping a lobby, the teammate 200ms away, the "chill" player dropped into a try-hard's ranked grind.

Every one of those bad matches teaches a player the same lesson: posting here is a waste of time. So they post less. Then the pool thins. Then matching gets worse for everyone still trying. Then they leave too.

Call of Duty's own matchmaking engineers named this exact trap. In their 2024 white paper on skill in matchmaking, Activision describes a **feedback loop** where poor match quality drives players out, which shrinks and skews the remaining population, which makes the next round of matches even worse — a spiral that, left alone, ends with "only the best of the best" and a very unwelcoming place for anyone new (Activision, Matchmaking Series: The Role of Skill, 2024). They were describing a game with millions of players. Your single server never stood a chance against that math alone.

> [!TIP]
> **INLINE GRAPHIC:** Place after this section — the single-server-vs-network reach comparison described in the design prompts below

### The Real Cost of a Bad Match

It isn't just a wasted 30 minutes. Bad matches actively poison the room.

A 2025 study using proprietary Call of Duty telemetry found that exposure to toxicity has a real, measurable causal effect: players disengage, and — critically — they mirror the behavior, spreading it to the next match (Morrier et al., PLOS One, 2025). The same paper notes that in a 2023 survey, **76% of adult players reported experiencing harassment** in online multiplayer games. Toxicity, the authors are blunt about it, drives churn and scares off new players.

Notice where most of that friction comes from. Not evil people. **Mismatch.** The tilted teammate, the language barrier, the skill gap that turns a match into a blowout. Line up on skill, region, language, and playstyle and a huge share of that friction simply never has a reason to exist. Fix the matching and you fix most of the "toxicity" problem underneath it.

That's what makes a healthy LFG channel worth protecting. Research on Discord communities calls a good server a **"third place"** — the informal hangout, after home and work, built on regulars, repeated interaction, and low-pressure familiarity (Kim et al., 2025). A dead `#lfg` channel doesn't just fail at matchmaking. It kills the regulars and the repeat visits that made your server a place people belonged.

### The Fix: Stop Fighting the Math Alone

You don't need a bigger server. You need a bigger pool feeding the same channel.

That's exactly what Plausible's Discord bot does. Install it and your LFG channel stops being an island. It joins the **Global LFG Network** — a shared network of servers, 24,000+ members and growing weekly, all feeding the same matching layer.

Here's how it works in practice. A player in your server hosts a group or asks to find one. The bot builds an LFG embed carrying the details that actually matter — the relevant **in-game stats, language, and playstyle** — and broadcasts it across the network to every server configured for that game. One post, network-wide reach for that title.

And it's **choice-based**, which is the whole point. Nobody gets assigned a random teammate. The embed surfaces validated information so players evaluate and pick who they group with. That's the difference between "I got matched" and "I chose well." The bigger the network pool your channel taps into, the more often that choice includes someone genuinely aligned on all four dimensions — because match quality is fundamentally a function of pool size, and the network is how you get the pool without growing to 24,000 members yourself.

Routing stays clean and per-title. If your server runs PUBG, you see PUBG requests from across the network and nothing else. Run CS2 and you get CS2. Run both and you get both. Your members never wade through noise for games you don't play.

### What Changes for Your Server

- **Your dead channel gets a pulse again.** Posts get answered because they reach a live pool, not just whoever happens to be online in your server tonight.
- **Better matches, less friction.** Alignment on skill, region, language, and playstyle removes the mismatches that most "toxic" games are actually made of.
- **You keep your community.** Fewer bad games means fewer quiet exits — the retention math that killed your channel starts running in reverse.
- **You stay in control.** Per-title routing means your members only ever see requests for the games your server actually plays.
- **It compounds.** Every server that joins makes matching better for every other server — and as the network grows, so does the quality and speed of the matches your members find.

### The Bottom Line

Your LFG channel didn't die because you did something wrong. It died because no single server holds a pool deep enough to match well on everything that matters, and bad matches quietly emptied the room.

You can keep trying to out-recruit that math one member at a time. Or you can plug your channel into a network that already solved the pool problem — and let your community get back to the part they actually showed up for: good games with good teammates.

Install the bot. Give your `#lfg` channel the pool it always needed.

> [!TIP]
> **INLINE GRAPHIC:** Optional — the "death spiral" loop diagram described in the design prompts

<!-- -->

> [!IMPORTANT]
> **HUMAN EDIT NOTE:** Insert the live Plausible bot install / network CTA URL before publishing (final line + any inline link).

### Human Edit Notes (estimated 10-15 minutes)

> [!IMPORTANT]
> - **CTA URL:** drop the live install / "add to Discord" link into the closing line and confirm the invite flow matches how owners actually add the bot today.
> - **Pricing/access:** I deliberately made no claim about cost or install tiers for the base LFG bot (couldn't verify it against the context master). If there's a public "free to join the network" line for 3rd-party servers, add it near the CTA — it's a strong closer for this audience. If not, leave as-is.
> - **Audience note:** this is written for server owners / community builders, a slight shift from the usual player-facing voice. Confirm that framing is intended; if you'd rather aim it at players who wish their server matched better, the pain section flips easily.
> - **Metric check:** "24,000+ members across the network, growing weekly" is used as the single network figure (never summed with the 15k/5k community numbers, per the overlap rule). Verify it's still current before publish.
> - **Research citations:** three sources used (Activision 2024 white paper; Morrier et al. 2025, PLOS One; Kim et al. 2025). All claims are paraphrased conservatively; the 76% figure is quoted as it appears in Morrier (a cited 2023 survey), not as our own data. Fine to trim one citation if the piece feels academic for the audience — Activision + Morrier carry the argument.
> - **Optional tightening:** if you need it shorter, the "Real Cost of a Bad Match" section can lose a sentence without hurting the arc.

### Design Prompts for Claude Design

#### Hero Graphic Prompt

> [!NOTE]
> **MANDATORY INSTRUCTION:** Follow the Plausible Gaming visual design guide exactly. Dark base only (black or the signature linear-gradient(180deg, #000000 0%, #000000 35%, #8A3C14 100%)). Spanish Orange #E86100 is the single accent — used for glow, borders, the kicker, and any numerals, never as a large flat fill. All in-graphic text in Montserrat: headline ALL-CAPS Black 900, tight tracking; kicker small ALL-CAPS orange. White logo on dark. No emojis, clip-art, cartoon/isometric styling, or off-brand colors. Pull any game art from the official Supported Game Assets folder.
>
> **Prompt:** A wide 16:9 cinematic hero on a deep-black background fading to warm brown-orange #8A3C14 at the base. Right side: a dramatic, naturally-saturated in-game render of a PUBG operator (or CS2 agent) framed in a heavily rounded-corner card (~40px radius) with a 3px Spanish Orange border and a soft orange outer glow, edges melting into the black via heavy vignette — confident, action-ready, offset to the right third. Left side (over the darkest region, on a subtle dark scrim): a small orange ALL-CAPS Montserrat kicker reading "YOUR LFG CHANNEL ISN'T DEAD", and beneath it a dominant white ALL-CAPS Montserrat Black 900 headline, 2-3 lines, reading "IT JUST NEEDS A BIGGER POOL". Faint, elegant orange connective lines/nodes drifting from the character toward the text edge to suggest a network — sparse, premium, not busy. Generous dark negative space. Overall mood: esports-broadcast energy, serious but welcoming. Small white PG logo in a corner on a dark backing.

#### Inline Graphic Prompt — Single Server vs. Network (comparison stat)

> [!NOTE]
> **MANDATORY INSTRUCTION:** Same brand rules as above. Dark near-black card (#040100 / #1F1F1F) on the page gradient, rounded corners (~24px), optional 3px orange border + soft glow. Montserrat only. Orange signals the winning side; the weaker side in muted grey #CCCCCC. One idea only.
>
> **Prompt:** A single dark comparison card, ALL-CAPS Montserrat title at top: "WHY ONE SERVER CAN'T MATCH." Two side-by-side stat blocks. Left block (muted grey #CCCCCC, understated, small): label "YOUR SERVER ALONE" above a small greyed silhouette of a thin, sparse cluster of dots — visibly few. Right block (Spanish Orange #E86100, glowing, dominant): a large orange numeral "24,000+" stacked above a white ALL-CAPS label "MEMBERS ACROSS THE NETWORK", with a denser, brighter constellation of orange dots behind it. A thin orange divider between the two sides. Let orange visually win. Minimal chart junk, generous padding, one clear takeaway.

#### Optional Inline Graphic Prompt — The Death Spiral

> [!NOTE]
> **MANDATORY INSTRUCTION:** Same brand rules. Dark card, Montserrat, orange as the single accent. No cartoon styling — clean, premium geometry only.
>
> **Prompt:** A dark near-black card titled in ALL-CAPS Montserrat: "THE LFG DEATH SPIRAL." A clean circular loop of four connected nodes drawn in thin glowing Spanish Orange stroke with rounded arrowheads, reading clockwise: "THIN POOL" -> "BAD MATCHES" -> "PLAYERS LEAVE" -> "POOL GETS THINNER" and back to the start. Node labels in small white ALL-CAPS Montserrat; the arrows and ring in orange with a soft glow. Center of the loop left dark and empty for emphasis. Minimal, premium, one idea — the vicious cycle at a glance.

---

[LinkedIn companion post](writing-agent-linkedin-post.md) | [Back to the writing agent](../agents/writing-agent.md) | [Back to the showcase](../README.md)
