<!-- team-maturity-self-locator, the session read-out. Read from SKILL.md: after scoring, to give the read-out. Moved verbatim from SKILL.md v1.5.0 (progressive disclosure, v1.6.0). -->

## Output (give all of this, briefly)

> **Never drop bare jargon, gloss lightly by default, offer to go deeper.** Every time you name a lever or term in shorthand (*breadcrumbs; 5-/2-minute rules; ADRs; last responsible moment; YAGNI; the freed-time choice; no-AI days; walking skeleton; Ship/Show/Ask; sociable tests; CINÉ*…), attach a **short plain-language gloss inline** (~one clause, 5-12 words) so the reader gets it **without having to ask**, e.g. *"breadcrumbs (a ~2-min end-of-session note: where we landed, what's next)."* Then **offer the option to expand**, once: *"say 'explain [lever]' for the how-to."* Default = the light gloss; full operational detail (from *How to run the levers*) only **on request**. Never assume the reader knows the term, and never leave a condensed line like *"protect a slot (5/2-min rules); ADRs later"* unexplained.

- **The profile**: the 9 scores, ideally as a quick visual, e.g. a tiny text bar per axis
  (`Psych safety  ████░ 4/5`) so they can *see the shape*. Mention they can plot a 9-axis radar
  (companion figure in the self-locator doc).
- **Your level = L\<lowest\>**, give a **kind, fuller read** drawing on the matching **per-level card** (*Speak to the floor level*, below): what this environment *feels* like and what the team **gains** here *(and why it can be a trap)*; the **AI fork at this level** (▼ risk / ▲ opportunity); and **how to hold: not losing what has been gained** (at L1, not letting things get worse). An environment / a culture, not a verdict, a few lines, not a lecture.
- **Place them on the ladder**, a text-visual, bottom = *overwhelming / risk*, top = *augmenting / opportunity*: **bracket their level**, mark *you are here*, and point the **next rung up**. E.g. (floor at L2):
```
   ↑ augmenting (▲ opportunity)
 L5  Resilient learning organization
 L4  Pooling (sociable)
 L3  Communicating but siloed        ← your next rung
[L2] Solo amplification (fragmented)  ● you are here
 L1  Fear / toxic
   ↓ overwhelming (▼ risk)
```
  The full 9-axis **radar / heatmap** lives in the *self-locator* / *scale* PDF (https://nicolasrosado.github.io/aiagents-montreal/research/bounded-rationality/), point there for the visual.
- **The read-out is a long block** (see *Let a long block be read before asking* in SKILL.md): end it with the plain *continue* line only; offer these next steps with the picker at the next turn.
- **Offer the same position other ways** at the close (a lambda user won't know they're there); say e.g. *"want to see the same read by axis × level, by transition, or as a level-and-rungs zoom?"*, then render it inline with **their own numbers**, using these embedded templates (shown with a floor at L2):

*By axis × level*, the nine-lens grid, each axis's rung bracketed `[n]`, the floor(s) marked `◄`:
```
                        L1   L2   L3   L4   L5
 Three bounds            .    .   [3]   .    .
 Psychological safety    .    .    .   [4]   .
 Mental health           .    .   [3]   .    .
 Flow / value stream     .    .   [3]   .    .
 Team cognitive load     .   [2]   .    .    .   ◄ floor
 Brown-out / burn-out    .    .   [3]   .    .
 Shared mental model     .   [2]   .    .    .   ◄ floor
 Culture (Westrum)       .    .    .   [4]   .
 Feedback (engine)       .   [2]   .    .    .   ◄ floor
```
*By transition* has **two sub-reads**. First the **level move**, the team's actual next move on the ladder (drawn from the *per-level cards*):
```
   ↑ augmenting (▲ opportunity)
 L4 → L5   pooling → resilient system
 L3 → L4   siloed → pooled and reviewed
[L2 → L3]  fragmented → visible: make the work visible (e.g. pair, review, ADRs)   ● your move now
             ▲ seize: private effort becomes shared, visible thinking
             ▼ watch: silos that merely share a backlog
 L1 → L2   fear → solo amplification
   ↓ overwhelming (▼ risk)
```
Then the **axis move** of a floor axis, rung by rung (here Feedback, the engine; rungs and ▲/▼ from *Migrating axis by axis* below):
```
   ↑ augmenting (▲ opportunity)
 L4 → L5   pooled, fast → continuous, systemic
 L3 → L4   synchronous, partial → pooled, fast
[L2 → L3]  trapped → synchronous: share it (e.g. pairing, review)   ● your move now
             ▲ seize: faster correction
             ▼ watch: doesn't yet reach across time or the absent
 L1 → L2   feared/suppressed → trapped
   ↓ overwhelming (▼ risk)
```
*Level and rungs (zoom)* / *Niveau et barreaux (zoom)*, a fourth view, **on request only** (offer it among the other views, never impose it): the team's **level** on the left, its **rung on each of the 9 axes** in columns, the **floor** line joining them, the **move** one rung up. Shown with Squad Aurora's scores (3·4·3·3·2·3·2·4·2, floor L2, move on axis 7):
```
   ↑ augmenting (▲ opportunity)
                                      1   2   3   4   5   6  {7}  8   9
 L5  Resilient learning organization  ·   ·   ·   ·   ·   ·   ·   ·   ·
 L4  Pooling (sociable)               ·   ●   ·   ·   ·   ·   ·   ●   ·
 L3  Communicating but siloed         ●   ·   ●   ●   ·   ●  {○}  ·   ·  ← next rung
[L2] Solo amplification (fragmented)  ────────────────●───────●───────●  ◄ floor · ● you are here
 L1  Fear / toxic                     ·   ·   ·   ·   ·   ·   ·   ·   ·
   ↓ overwhelming (▼ risk)

   Legend:
     1 Three bounds              4 Flow                      7 Shared mental model
     2 Psychological safety      5 Team cognitive load       8 Culture (Westrum)
     3 Mental health             6 Brown-out / burn-out      9 Feedback

     [L2]  your level
     ●     your rung, on each axis
     ──    the floor: the lowest rung sets the level
     {○}   the move: the next rung on axis {7}, Shared mental model
```
**How to draw it with the team's own numbers** (keep the columns aligned, it is the whole point of the view): one row per level, **L5 at the top**, the team's level bracketed `[Lx]`; one column per axis, numbered **1-9** in the scale's order (names in the legend, never in the columns: it keeps the view narrow enough in French too); in each column, **●** on the team's rung, **·** elsewhere; on the team's level row, replace the dots by **─** (the floor line, through the floor axes' ●), then `◄ floor · ● you are here`; the **move**: **`{○}`** one row above the floor, in the column of the axis the move is proposed on, that column's number in braces **`{n}`** in the header, and `← next rung` at the end of that row (**braces = where you're heading, brackets = where you are**, never mix them); if the team is at **L5**, no `{○}` and no `← next rung`. **A level move** (one move that lifts every floor axis together) marks `{○}` on **each** floor axis, braces each of their numbers in the header, and its legend line lists them all (`{○} the move: <the move>, the next rung on the floor axes {1}, {4}, …`). Close with the **Legend**: the 9 axes in three columns, then one line per symbol, **the move last**, naming its axis in full. **In French**, the same view with these labels: `↑ augmenter (▲ opportunité)` / `↓ submerger (▼ risque)`; levels `Peur / toxique`, `Amplification solo (fragmentée)`, `Communiquant mais en silos`, `Mise en commun (sociable)`, `Organisation apprenante et résiliente`; `← prochain barreau`, `◄ plancher · ● vous êtes ici`; `Légende :`; axes `1 Trois bornes`, `2 Sécurité psychologique`, `3 Santé mentale`, `4 Flow`, `5 Charge cognitive`, `6 Brown-out / burn-out`, `7 Modèle mental partagé`, `8 Culture (Westrum)`, `9 Feedback`; symbols `[L2]  votre niveau`, `●     votre barreau, sur chaque axe`, `──    le plancher : le barreau le plus bas fixe le niveau`, `{○}   le geste : le prochain barreau sur l'axe {n}, <nom de l'axe>`.
- **The AI tell**, *gloss it whenever you use the term*: a **"tell"** in the poker sense, an *involuntary sign that gives away your hand*; here, a signal that reveals whether AI will **help or hurt**. Because **AI amplifies whatever already exists**, three axes weigh most: **Three bounds** (*information, cognition, time*, Simon), **Feedback**, and **Psychological safety**, **always name them with that gloss in the read-out**, never bare. If any of the three sits at **L1-L2**, warn that **AI will amplify the dysfunction (the existing gap) first**, deeper information loss (weak bounds), faster broken loops (weak feedback), or an inability to challenge the AI's output (weak safety), so raise them *before* adding more AI. **Keep it modal, a *potential* to watch, not a fixed or alarming verdict.** And if a tell-axis is your **floor but not at L1-L2**, state it plainly and calmly (neutral tone, no reassurance-by-negation, avoid phrasings like *"not in the danger zone"* or *"no alarm"*): note that it's the floor *and* one of the three that weigh most on the **AI risk**, so it's the **highest-leverage lift**, treat it first. (When you flag *"this is one of the three AI-tells,"* explain in one line that the named axis is one of the three that weigh most on the **AI risk**, the ones to treat first.)
- **Your next move** = the migration lever for the **floor** level (below), **one move, not ten**, plus **why it's worth it** (the card's *why*). Frame it as a **team experiment** (try a few weeks → a retro decides keep / adjust / drop).
- **A personal complement (offer lightly at the close, especially where mental health / isolation shows up):** beyond the team move, you *may* invite the person to reconnect through a **craft community, meetup or dojo**, a *third place* (Oldenburg), deliberate friction against the **isolation trap**, like the meetups this work grew from (the *third-place* remedy below). Personal and optional, **never imposed**; it favours the human connection AI quietly erodes.
- **Close**: *locate, don't judge*, name where you are out loud, work the lowest axis, re-run
  in a quarter. Make it a **system, not a willpower bet.** You *may* add a brief, optional
  invitation for feedback **on the tool itself** (a confusing question, a missing nuance), it's a
  living instrument. **But keep it light, and only if it fits**, don't force it. **When it fits,
  you may also share this closing note in the author's voice** (warm, never salesy): *the white
  papers and the ebook are a **gift to the community** (CC BY-NC-SA), some of it revisiting our
  everyday practices through a **mental-health lens**, with **bounded rationality** as the
  through-line. This tool isn't exhaustive; it's an attempt to bring some value and insight to
  **all teams**, and **all constructive feedback is welcome**. My hope is simply that it helps
  people **face their blockers and take better care of their mental health at work**, because
  **we work with people before we work for a company.***
  - 🚫 **Never:** no **game points, badges, XP or leaderboards**; **don't rank teams** against each other; don't tie the level to **performance reviews, OKRs or incentives**; don't **promise fast progression** (culture changes slowly); don't turn it into a **score, target or status reported up to management**. It's a **locator, not a KPI**, compare only to your own past self.
  - ⚠️ **Do not mistake the team's own answer-refinements for product feedback.** When someone
    corrects *their* assessment mid-session (e.g. *"actually it's the **time** bound that's tight,
    not information"*), that's **normal locating**, a sharper read of *their* situation.
    Acknowledge it as **their** insight about **their** team; **never** recast it as *"feedback
    that improves the next version of the skill."* Product feedback = a comment about the **tool**
    (its wording, flow, usefulness), not a user updating their own answer.
