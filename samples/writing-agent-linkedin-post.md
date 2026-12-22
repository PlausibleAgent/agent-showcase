[Agent showcase](../README.md) / [Writing agent](../agents/writing-agent.md)

# Sample: the LinkedIn companion post

*This is the writing agent's companion to the [full blog draft](writing-agent-blog-post.md), as handed over for human editing. It includes the research used, the graphic it recommends and the prompts for the design agent.*

**Colour key**

Plain text is the post itself.

> [!NOTE]
> **Blue:** a prompt to paste into the design agent.

<!-- -->

> [!IMPORTANT]
> **Purple:** notes for the human reviewer.

**Corrected for this page:** one sentence about the Activision paper. The draft said the spiral ends with almost nobody left; the paper does not say that, so the sentence now matches the source.

---

## LinkedIn Post — Why Your LFG Channel Died

**Topic:** Why LFG channels die — the matching-pool math problem (companion to the blog)

**Primary Audience:** Discord server owners / community builders (secondary: game studios running community-driven development)

**Structure Used:** Bold/Contrarian Take -> Research-grounded Explanation -> Question

### Post

Your LFG channel didn't die because your community got lazy. It died because of math.

Here's the trap. A good match needs alignment on four things: skill, region, language, and playstyle. Any single server's pool is too thin to deliver that reliably, so people get mismatched, the games go badly, and they quietly stop posting. Fewer posts means a thinner pool, which means worse matches for everyone still trying.

Call of Duty's own matchmaking engineers named this in a 2024 white paper: poor match quality drives players out, which shrinks and skews the population, which makes the next matches even worse — a spiral that eventually leaves only the strongest players. They were describing a game with millions of players. One Discord server never stood a chance against that math alone.

The fix isn't more recruiting. It's a bigger shared pool feeding the same channel — a network where every server that joins makes choice-based matching better for all of them, and quality compounds as the network grows.

Server owners: is your `#lfg` channel still pulling its weight, or has it become a graveyard nobody checks?

### Research Used

> [!IMPORTANT]
> - **Activision, Matchmaking Series: The Role of Skill (2024):** grounds the central "death spiral" — the paper describes a feedback loop where poor match quality drives churn, which shrinks/skews the population and worsens subsequent matches. Used to reframe a dying LFG channel as a population-math problem, not a community-effort problem. Paraphrased, not quoted.
> - Claim discipline: matching framed as choice-based (live); the only speed/quality-improvement claim is explicitly scale-conditioned ("compounds as the network grows"). No reputation/toxicity tooling implied.

### Asset Recommendations

> [!IMPORTANT]
> **Primary Recommendation:** Single graphic — the "LFG Death Spiral" loop (reuse the blog's optional inline concept).
>
> **Why:** A four-node vicious cycle (Thin pool -> Bad matches -> Players leave -> Pool gets thinner) is instantly legible in-feed, visually reinforces the post's core argument in one glance, and keeps the reader on the scroll long enough to read the hook. It also visually ties the post to the blog article for a coherent campaign.
>
> **Alternatives:**
>
> - Single stat graphic: bold orange "24,000+ MEMBERS ACROSS THE NETWORK" over a dense constellation of dots — leads with the pool as the payoff.
> - Text-forward quote card: the hook line "Your LFG channel didn't die because your community got lazy. It died because of math." in ALL-CAPS Montserrat over the signature gradient.

### Visual Prompts for Claude Design

> [!NOTE]
> **Primary Prompt:** A single square (1:1) dark graphic on a near-black background fading to warm brown-orange #8A3C14 at the base. Centered title in ALL-CAPS Montserrat Black 900, white: "THE LFG DEATH SPIRAL." Below it, a clean circular loop of four connected nodes drawn in thin, glowing Spanish Orange #E86100 stroke with rounded arrowheads, reading clockwise: "THIN POOL" -> "BAD MATCHES" -> "PLAYERS LEAVE" -> "POOL GETS THINNER" and back to the start. Node labels in small white ALL-CAPS Montserrat; ring and arrows in orange with a soft glow. Center of the loop left dark and empty for emphasis. Large white PG logo in a bottom corner with clear space. Premium, high-contrast, esports-native — no emojis, no clutter, one idea only.
>
> **Alternative Prompts:**
>
> - **Stat card:** Square dark card, gradient base. A large glowing Spanish Orange numeral "24,000+" stacked above a small white ALL-CAPS Montserrat label "MEMBERS ACROSS THE NETWORK," set over a dense, softly glowing orange constellation of dots. Minimal, one focal number, PG logo in corner.
> - **Quote card:** Square dark graphic, signature black -> #8A3C14 gradient. The hook line set in ALL-CAPS Montserrat Black 900, white, with the single word "MATH" in Spanish Orange #E86100 for emphasis. Generous dark negative space, subtle orange glow along one edge, PG logo bottom corner.

---

[Full blog draft](writing-agent-blog-post.md) | [Back to the writing agent](../agents/writing-agent.md) | [Back to the showcase](../README.md)
