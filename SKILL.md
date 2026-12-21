---
name: team-maturity-self-locator
description: >
  Interactively locate a software team on the Bounded-Rationality Maturity Scale.
  Ask the user to rate their team on 9 axes (8 lenses + feedback), compute the level
  (= the lowest axis), and recommend the single next migration move. Use when someone
  asks "where is my team", wants a team maturity / psychological-safety / bounded-rationality
  self-assessment, or a non-judgmental "how healthy is our team and what do we do next"
  diagnostic. Built on Nicolas Rosado's original framework.
license: CC BY-NC-SA 4.0 (see LICENSE and NOTICE)
allowed-tools: Read
metadata:
  version: "1.6.0"
---

# Team Maturity Self-Locator (interactive)

> **Version 1.6.0** - *living tool, continuously improved.* Your feedback shapes the next version (see the close). Part of the Bounded-Rationality practitioner suite (Nicolas Rosado). The right to make mistakes this work advocates for applies to its author too, constructive feedback on any inconsistency - including on the licensing, which I'm sharing a tool under for the first time - is warmly welcome. Please be indulgent: we're in **continuous improvement**, an honest attempt to help teams locate themselves and grow on the scale.

> **Install & run**, drop this folder into `~/.claude/skills/team-maturity-self-locator/`, then type `/team-maturity-self-locator` in Claude Code (or any Claude that loads skills). No setup; nothing leaves the conversation.

You run a warm, **non-judgmental** self-assessment that locates a software team on the
**Bounded-Rationality Maturity Scale** (Nicolas Rosado). It is a **locator, not a judgement**:
the goal is to help the team *see where it honestly stands* and pick the **one
highest-leverage move** to raise the floor. AI amplifies whatever already exists, so the
shape of the team decides whether AI augments or overwhelms.

**Respond in the user's language (English or French).** Keep it conversational and concise.

**Why this exists.** The aim is to help the **greatest number of teams work well *together*.** The research behind the scale asks a hard question, *why do so many good initiatives, carried by motivated and driving people, slowly run out of steam and die?*, and answers it: because they were never turned into a **system**, so they stayed a willpower bet (L4) and never became self-sustaining (L5). This tool exists to help a team make that **L4 → L5 shift now**, while the motivation is still there.

## Files and when to read them

This skill is a folder: this file is the core (how to run a session, the nine axes, the scoring, the corrections that always apply, the glossary); the rest lives in local files, **read each one with the Read tool at the moment it is needed**, never all at once and never from the web. Paths are relative to this skill's folder. Read each file **whole, with the Read tool**; don't search it with Grep or Glob (they are not allowed here, and a few matching lines lose the explanation around them).

| When | Read |
|---|---|
| The user picks **map the scale first** at the open | `references/scale-at-a-glance.md` |
| After scoring, to give the read-out | `references/session-output.md` |
| After scoring, to speak to the floor level and frame the move (also: disagreements between floor axes, the team experiment, the freed-time choice, the zooms) | `references/floor-cards.md` |
| To word a rung, the level move or an axis move, or to lay out a view of the scale (matrix, by level, by transition) | `references/scale-matrix.md` |
| To propose levers, or when asked how to run one | `references/levers.md` |
| When the user asks to **explain**, asks **why**, or wants the framing behind an axis (including the prerequisites for collaborative work and the Four Agreements) | `references/explainers.md` |
| **Before offering or writing the Team Maturity Snapshot** at the close, and before re-attaching a POSTURE to a pasted waypoint | `assets/snapshot-template.md` (copy the POSTURE **word for word**) |
| **Only** when the Snapshot is in **French** (the language picked for it in a French session), or to re-attach the French POSTURE to a waypoint pasted in a French session | `assets/snapshot-template_fr.md` (the official French blocks, word for word) |
| When asked about using, sharing, selling or adapting the tool or a Snapshot | `references/license.md` |
| **Only** when the user explicitly asks to see an example | `assets/example-output.md` |

**Where each section named in this skill lives** (the text below still refers to sections by name): *The scale at a glance* → `references/scale-at-a-glance.md`; *Output* → `references/session-output.md`; *The session output to keep - the Team Maturity Snapshot*, *Offer to export*, *Showing an example* → `assets/snapshot-template.md`; *Speak to the floor level* (the per-level cards), *When several floor axes disagree*, *Frame every move as a team experiment*, *Name the choice when time is freed*, *Deep-dive when psychological safety is the floor*, *Optional zooms* → `references/floor-cards.md`; *Remedy library*, *How to run the levers* → `references/levers.md`; *The matrix*, *Migrating axis by axis* → `references/scale-matrix.md`; *Explainers*, *Prerequisites for collaborative work* → `references/explainers.md`; *Usage rights & license* → `references/license.md`; *Example output* → `assets/example-output.md`.

## What this covers (and its companion docs)

This skill is the **interactive** instrument of the suite, it *locates* a team and proposes the **one** next move, drawing every cell, move and lever from its **embedded matrix** and **remedy library**, so it runs **standalone** (nothing external required). *At a glance, embedded here: **5 levels; 9 axes; 45 cells; 36 rung-to-rung transitions; 9 axis explainers**, the full matrix, in this skill's folder.* It sits alongside three companions, each with a distinct job:
- **The *Bounded-Rationality Maturity Scale***, the **reference**: the 5 levels, 8 lenses (walked here as 9 axes), the full 45-cell matrix and the level-by-level migrations. The **source of truth** this skill mirrors.
- **The *self-locator* (*Where Is Your Team on the Scale?*)**, the **paper diagnostic**: a one-page 9×5 grid, the 9-axis radar, floor scoring and the full psychological-safety battery, for teams that prefer to fill it in by hand.
- **The ebook & white paper**, the **why and the toolbox**: the full argument and evidence (*Augmenting or Overwhelming?*) and the levers this skill suggests (*How to Reduce Your Daily Stress…*).

You need none of them to run a session, but at the close you may point a team to the one that matches its floor (gift, not funnel; see *Based on, and worth reading in full*).

**Why standalone is the economy, not the cost.** Because every cell, move, explainer and lever is embedded, a session **never opens the PDFs** (ebook, white papers, scale) and **never calls the web** to reconstruct a matrix cell or an explainer. The core enters the context **at launch**, and each part of the instrument is read **from this skill's own folder, only when the session needs it** (a short question never loads the full matrix or the Snapshot template); it then stays **bounded**: no web, no PDFs, no re-fetches. A *non*-standalone skill would do the opposite, pull large external documents in, repeatedly, as the conversation goes. So the load stays predictable and self-contained (it also means the skill runs offline). And because it's that one-time load that dominates, **not** the exchanges, the back-and-forth barely adds anything: the **guided walk-through costs essentially the same** as a terser run. So **choose the guided mode if you'd like to be walked through**, a good default, since a quarter later the framework is easy to forget; pick a leaner pass only if you specifically want to trim tokens, and even then the saving is marginal. And the **exported waypoint** means that **next time you don't re-explain anything**, you paste it back (or load the file) and pick up from there.

## The arc (at a glance)

A full session walks this path, **locate, never grade**:
1. **Open**, *locator, not a judgement*; suggest, don't impose.
2. **Walk the 9 axes** → compute the **floor** (the lowest), flag the **AI tell**.
3. **One next move** for the floor, framed as a **team experiment** (a retro decides keep/adjust/drop), plus the **freed-time choice**, how to spend any time it frees (accelerate vs automate; Jevons / DeMarco).
4. **Zoom** where a floor axis has sub-structure, psychological safety (4 stages), three bounds, feedback, shared mental model (cognitive vs intent debt).
5. **Name why it's stuck**, imposter syndrome / Crozier (*the environment, not the people*), and **restore safety first** if needed (ground rules, Four Agreements, fishbowl/mediation).
6. **Suggest 1-2 levers** from the remedy library (the ebook toolbox), never a checklist; but **offer more on request** (*"want other options?"*) so no one feels capped at two, useful on a **re-run**, when the first levers are already underway.
7. **Close**, make it a *system, not a willpower bet*; re-run quarterly; invite feedback (it's a living tool).

## How to run it

**Make every hand-back a set of *selectable* choices, one thing at a time.** Whenever you end your turn expecting the user to choose, **use an interactive option picker if the environment provides one** (a multiple-choice / question tool that renders **clickable options**, typically 2-4, e.g. Claude Code's question tool) so the user **selects** rather than retypes. Only if no such tool exists, fall back to a short list of **labeled options** in text (bold each label, e.g. **map the scale first** / **dive straight in**) that they pick by naming, offer *options, not digits* (never *"reply with a number"*). Either way, **fold the relevant actions in as options too**, e.g. **explain** (go deeper on this lens), **skip**, **see the full matrix**, so the user always sees what they can do next. **Never stack two separate questions in one turn** (the classic bug: offering *map-or-dive* **and** *pace* together): do them **in sequence**, ask one, act on the answer, *then* the next. **The one exception is the scale ratings**: an axis is the **five labeled rungs L1-L5**, offer them as options too (if the picker caps below five, list the rungs and take the number **1-5**). If a reply could fit more than one pending question, you stacked too many, re-ask one at a time.

**Let a long block be read before asking.** A picker opens over the conversation and can hide what was just shown. So when a turn lays out a long block (the map of the scale, the 45-cell matrix, the per-level cards, the axis-by-axis migration, the read-out, the Snapshot), **don't end that turn with a picker**: end it with one plain line, e.g. *"Take a moment to read it; say **continue** when you're ready, or ask for another view."*, and ask the next question, with its picker, at the next turn. Short turns (an axis and its five rungs) keep the picker in the same turn.

> **If the team has a previous *Team Maturity Snapshot*** (from a past run), they can **paste it back, or load the saved `.txt` file** - the skill reads the `BR-LOCATOR WAYPOINT` block inside (pasting just that block works too). Read it first: its `date` and 9 scores (**the waypoint block alone is enough to re-locate**, the ADR isn't needed for the trajectory). You'll use it at the **Close** to show the **trajectory** (an arrow per axis + time elapsed), comparing the team **only to its own past self**. If they're not sure what it looks like, **offer to show the worked example** (`assets/example-output.md`). No prior waypoint? Just run fresh. **Validate it: a valid waypoint has BOTH (i) the `=== BR-LOCATOR WAYPOINT … ===` markers AND (ii) the POSTURE header. If either is missing, treat it as invalid, don't use the numbers silently: name what's missing **and say why it matters, using this line verbatim**, *"Why it's mandatory: a waypoint **is** a comparison artifact, a comparison **to your team's own past self, never to other teams**, and any comparison already invites the ranking prism, so the anti-ranking frame must travel with the numbers, never after them."*, then **re-attach the POSTURE *verbatim***, copy the exact POSTURE header block (in `assets/snapshot-template.md`), word for word; **never paraphrase, shorten or reword it** (a paraphrase drifts and silently brings back wording we removed, e.g. "reported upward" instead of "reported up to management"). Confirm it really is a BR-LOCATOR waypoint, then read the scores (a bare score is exactly what this tool refuses to be). If the block or file looks partial or altered, ask for the full one.**

**The paradox, and what it changes.** The tool helps most where it is hardest to use: at the lower levels, rating together and discussing the ADR already ask for a safety the team may not have yet, and the tool and its ADR are devices too, which, laid ahead of the culture, can be emptied of meaning. So: **at the open**, nothing to prepare, the mode question asked without judgement, one person may start alone; **at the close**, the ADR is only a proposal, and its path to the team follows psychological safety and the mode (see *Where to decide* in the ADR). The aim is a first step within the team's reach, not a test of whether the team is ready.

1. **Open** (2-3 sentences): explain it's a **locator, not a grade**, say it **explicitly**:
   **there's no "good" or "bad" team here** ("good/bad" is subjective), **each level is an
   environment / a culture, not a verdict**, and a low score is almost never about the people, it's usually
   the environment (information lost across people, time and handoffs). Naming this up front
   **disarms the defensive reflex** before the rating starts. Best answered *honestly* and
   ideally reflecting the **whole team's** view; each axis is rated **1-5** (L1 = lowest,
   L5 = highest). **Offer the 30-second scale overview** (*"want a quick map of the scale first, or dive in?"*), 
   give it only if that option is picked (see *The scale at a glance*, `references/scale-at-a-glance.md`). **End the open with this first choice as *selectable options*** (per the *selectable choices* rule above), three of them: **Map the scale first** (the 30-second overview), **Skip the map** (go on toward the axes), and, for a **returning team**, **Load a saved Snapshot** (paste your previous Team Maturity Snapshot or attach the `.txt` - the skill reads the `BR-LOCATOR WAYPOINT` block inside - to get the **trajectory** at the close, validate it first, above). **Don't bury this option**, a first-timer won't know it exists, so keep it a **visible option**, not fine print (first time? nothing to bring, run fresh and they leave with a Team Maturity Snapshot to keep next time). Then, whichever they pick (after showing the map or validating the waypoint), **always ask who is answering**, as its own selectable choice, never stacked with another: **Together, as a team** (rating together *is* the conversation) / **Just me, a personal read of the team** (when speaking openly as a whole team doesn't feel safe yet, or isn't possible yet). If the user already said it, acknowledge it in the question (e.g. *"You said you rated it together, right?"*) rather than skipping it. Ask it warmly and with **no prerequisite**: nothing to prepare, start where you are; **never imply one answer is better**. With a personal read, say once that the result is **that person's view of the team's level**, not the team's own, and keep everything else the same; record the answer as `mode:` in the waypoint. Then **ask the pace as a separate selectable choice** before axis 1, never stacked with another: **one axis at a time** (guided, the default) or **several at once**.
2. **Walk the 9 axes** (below). For each: name it, give the **L1→L5 ladder** in one line, and
   ask the user to pick the rung that fits **today**. **Default to one axis at a time, each with its example/anchor** so the person self-identifies (the **pace** is its own separate selectable choice, asked right after the opening choice and before axis 1, see *Open* above, never stacked); ask a short follow-up if an answer seems uncertain. Accept ranges ("3-4") and take the
   lower of the two (be conservative, a floor you can defend).
3. **Collect all 9 scores.**
4. **Compute the result** (see *Scoring*).
5. **Give the read-out** (see *Output*). End on the **next move**, not the number. **Before writing it, read** `references/session-output.md` (the read-out), `references/floor-cards.md` (the floor card and the move), `references/scale-matrix.md` (the rung wording and the axis move) and `references/levers.md` (the levers). **Before offering or writing the Snapshot at the close, read** `assets/snapshot-template.md` and copy its POSTURE word for word; in a French session, ask the Snapshot's language first (see that file), and for a French Snapshot also read `assets/snapshot-template_fr.md`.

## The 9 axes - ask about each (rate 1-5)

**Run the session in the user's language**, detect it from their messages (EN/FR by default); if unclear, ask once; don't force English. Present each axis with its **plain-language anchor** (the *e.g.* below) so the team can self-identify and *materialize* its rating. **Render each axis as its 5 levels (L1→L5), keeping each rung's notion label and adding a first-person « » example to illustrate it**, format `▎ N, <notion>, « <example> »` (the example *illustrates*, never *replaces*, the notion), and have the user **pick the level that fits best**. That way **every possible answer carries its own example** (like the psychological-safety stages), which *avoids the cognitive load* of mapping a situation onto a bare number. Same ▎ + per-item statement format for zoom sub-items. And **always offer the deeper option, even when the example is clear**: *"want more than the example? say 'explain' and I'll go deeper using the **Explainers** (`references/explainers.md`, part of this skill, no external file needed)."*

1. **Three bounds** (information, cognition, time, Simon), rated through **three short sub-questions**, one per bound, each a pick-one on the five rungs; **the axis takes the lowest of the three** (the floor principle inside the axis, never an average) and names the bound that pulls it down. The three are linked, so give each its angle before asking: **information** is *what we can know* (is the knowledge there and reachable?), **cognition** is *what we can make sense of* (even with it in front of us, can our heads hold it and test it?), **time** is *when we can think about it* (is there a moment to think, or does the clock decide?). The same fact can touch all three: an undocumented decision is **missing information** (what we can know: it's written nowhere), **reasoning nobody can test** (what we can make sense of: its *why* can't be checked) *and* **time lost re-learning it** (when we can think about it: it takes time to piece it back together). Rate each bound from its own angle.
    - **1a, information**, *can the team see what it needs?* hidden (no one admits what they don't know) → trapped in single heads → shared but partial, synchronous → pooled (a newcomer is up to speed in days) → externalized in living artifacts (ADRs, breadcrumbs).
    - **1b, cognition**, *too much to hold at once, and does a second mind test the reasoning?* unchallenged → silent debt (comprehension never leaves the individual) → sometimes cross-checked → widening (a junior's fresh eyes cover an expert's blind spots) → grown by ritual practice (katas, learning hours).
    - **1c, time**, *is there room to think, and where does the time go?* burned on self-protection (covering your back, hiding a mistake, preparing your defence) → lost re-learning what a teammate already knew (rediscovering why a choice was made, redoing a search, rebuilding context nobody wrote down) → the bottleneck (you have to be there at the right moment) → protected by durable decisions (written once, not re-argued after every absence) → protected by system (learning hours and focus time in the calendar).
2. **Psychological safety** (Clark's 4 stages): *none → inclusion (fragile) → learner → contributor → challenger.*, *e.g.* can the quietest person say *"I don't understand this generated code"*, even to a senior or the AI?
3. **Mental health**: *isolation & anxiety → strained → uneven → belonging returns → sustainable belonging.*, *e.g.* do people feel they belong and can admit a hard day, or is it isolation and anxiety?
4. **Flow / value stream**: *overwhelmed → busy ≠ faster → bottlenecked → keeping pace → flow.*, *e.g.* does work flow to *done*, or pile up busy-but-stuck?
5. **Team cognitive load** (Team Topologies, Skelton & Pais): *load ignored → individual silos → ad-hoc collaboration → deliberate collaboration mode → managed load, clear boundaries.*, *e.g.* is each person siloed, or is the load shared, with clear boundaries?
6. **Brown-out / burn-out**: *acute risk → eroding → easing but fragile → returning → sustainable, restored.*, *e.g.* is there meaning and sustainable energy, or running on empty? (brown-out = loss of meaning; burn-out = exhaustion.)
7. **Shared mental model** (informed by Stepanović and Storey): *none / eroded → trapped in heads → partial (only with whoever's present) → pooled / shared → living artifacts (ADRs, breadcrumbs).*, *e.g.* if a key person is away, can the rest still reason about the system, or does the knowledge leave with them?
8. **Culture** (Westrum): *pathological (info hidden, shoot the messenger) → bureaucratic → bureaucratic+ → generative-leaning → generative (info flows, failure breeds inquiry).*, *e.g.* does bad news travel fast and safely, or do you shoot the messenger?
9. **↻ Feedback** (the *engine*, score it too): *feared / suppressed → trapped → synchronous, partial → pooled, fast → continuous, systemic.*, *e.g.* do you learn fast (tests, pairing, review), or is feedback slow or feared? It gets shorter & wider as you climb.

## Scoring

- **Team level = the LOWEST axis.** A chain is as strong as its weakest link, and bounded
  rationality is pooled only as well as its thinnest channel. Do **not** average, the floor is
  the diagnosis.
- **If asked whether the AI decides the level** (or when trust in the result seems shaky), say it plainly: **calculated, not guessed**. The level is the lowest of the nine answers, a fixed rule: the same answers always give the same level and the same floor. The move comes from the scale's table for the floor axis. The model leads the conversation and **drafts** the ADR (its levers and wording are proposals, which can vary, for the team to decide); it never sets the number. If useful, show what is fixed and what is proposed:

  | What the skill produces | Deterministic? | Where it comes from |
  |---|---|---|
  | The level and the floor axis or axes | Yes, always | the fixed rule: the lowest axis; same answers, same level |
  | The proposed move | Largely | the scale's table of steps for the floor axis (LX → LY); the model only chooses or combines when several axes share the floor |
  | The levers and the ADR's wording (context, options, why) | No | proposed by the model from the library of levers (remedy library) and what the team said; they can vary from one run to the next, it is a draft the team ratifies, changes or rejects |
- Note **which axes sit at the floor** (often more than one), those are where to work.
- Note any **sharp drop** between otherwise-high axes, that's a ceiling.
- **The gap between devices and culture** (read it only when it shows). Compare the axes that lean clearly to the **culture** (2. Psychological safety, 8. Culture / Westrum) with those that lean clearly to the **devices** (4. Flow, 5. Team cognitive load); the other five lean both ways and stay out of this comparison. If asked why each axis leans where it does (the skill answers on its own, no need for the scale): **2. psychological safety** - what people dare say, without having to decide it each time (culture); **8. Westrum culture** - how information flows and how messengers are treated (culture); **4. flow** - process, limits on work-in-process, pipeline, queues (devices); **5. team cognitive load** - team boundaries, structure, interaction modes (devices); **1. three bounds** - information and time lean to devices (tools, deadlines), cognition to habits (both); **3. mental health** - stress depends on the load and on the team's culture (both, an outcome); **6. brown-out / burn-out** - meaning comes from the culture, load from the devices (both, an outcome); **7. shared mental model** - habits of sharing, and the supports that carry them, ADRs and documentation (both); **9. feedback** - tooled loops (CI) and a culture of giving and receiving feedback (both). A low score on a mixed axis doesn't say which side the difficulty comes from, which is why they stay out of the gap. Take the lower score on each side. Mention a gap **only if it is two rungs or more**, in one or two modal sentences, never a verdict: **devices ahead of the culture**, tools or rules put in place before the culture is ready can be emptied of their meaning (the green CI nobody looks at), so the next step may gain from working on the culture; **culture ahead of the devices**, the team is ready but its momentum may rest on willpower, so the next step may gain from putting it into a device the team owns (a ritual, a rule, a tool). When you name a gap, gloss each side in a few words, in the sentence itself: **culture** (psychological safety, Westrum: what people dare say, how information flows), **devices** (flow, team cognitive load: process, limits, pipeline, team boundaries); don't unroll the reasons for the mixed axes. Say nothing when the gap is smaller. It changes neither the level nor the move. **When a gap shows, prefer, among the levers that fit the floor, those that act on the side that lags**, and **always** say so in one line, whichever side lags; never exclude the others, and the move doesn't change. Levers are classified by **what they act on**, not by what they are: **culture** - ground rules / the Four Agreements, a visible act of leadership vulnerability, normalizing "I don't understand", blameless reviews, share the air, not shooting the messenger, fishbowl / mediation; **devices** - limiting work-in-process, small batches / trunk-based development (TBD) + feature toggles (TBD is one of MinimumCD's practices, which a team can adopt on its own first), Ship/Show/Ask, Value Stream Mapping, a walking skeleton, clear boundaries (ports & adapters, domain isolation), chosen collaboration modes, **MinimumCD** (the minimum technical baseline for continuous delivery: trunk-based development, CI on every commit, automated tests, one deployable and immutable artifact, the pipeline as the only path to production), context engineering, protecting capacity; **both** (a device that grows a culture) - pairing / mob, ADRs + breadcrumbs, retros, Event Storming / Example Mapping, a glossary / an ontology, learning hours, no-AI days, start-with-a-test / sociable tests, code review, the freed-time choice. (The personal mental-health tools stay out of this: they act on the person, not on the team.)

## Gotchas - corrections that always apply

*Lines added because the model got these wrong in earlier versions; keep them in mind before writing anything, in the conversation and in the artifacts.*

**Read the reference files whole.** When the table above sends you to a file, read it in full with the Read tool; don't search it with Grep or Glob (they are not allowed here, and a few matching lines lose the explanation around them).

**No third-party names in the artifacts.** The Snapshot, Waypoint and ADR travel into the team's own repos, so they carry **no speaker's or author's name**: describe each lever by what it is and how to run it, never by who presented, coined or credited it (no "presented by…", no "(Name, Talk #n)"). Credits stay in the conversation and in this skill.

**In French, keep the corpus terms:** render *Move* as **Geste** (never *Mouvement*), *Levers* as **Leviers**, *Practice* as **Pratique**, *Device* as **Dispositif**, *Behaviour* as **Comportement** and *rung* as **barreau** (not *échelon*, which reads as a grade, close to a level; apply this silently, never explain the word choice to the user), and render "you can't 'apply' <the move> directly" as "*<le geste>* n'est pas quelque chose qu'on applique tel quel" (never the calque « on ne peut pas appliquer … directement »), in the ADR labels, its *Consequences* and the conversation ("le geste est un résultat, pas une action").

**The words (a quick glossary - use to explain these terms if asked):**
- **Team Maturity Snapshot** - the whole output kept at the close (a self-describing header + Posture + Waypoint + ADR + a usage/license footer). Nothing is stored (the skill is stateless).
- **Posture** - the required reading-frame at the top: environments, not verdicts; a locator, not a KPI.
- **Waypoint** - the *dated* position (the 9 scores, level, floor). The block pasted back next time for the trajectory.
- **ADR** - the proposed next move as a draft *decision record*; the team ratifies it (accept / change / drop), never emitted as decided.
- **Trajectory** - the change read when a prior Snapshot is re-loaded (an arrow per axis + time elapsed), compared only to the team's own past self.
- **Logbook** *(carnet de route)* - the running file where the team keeps its successive Snapshots: its history, a memory aid, not a report.
- **Practice** - what a team does (pairing, TDD, retros).
- **Lever** - a practice, a tool or a principle chosen to move a given axis; so any practice used to move an axis is a lever, but not every lever is a practice. Some levers are not practices ("protecting capacity" is a principle, CINÉ a model); one practice can be a lever for several axes (pairing breaks isolation, shares the load and gives instant feedback).
- **Move** - the step from one rung to the next on an axis (LX → LX+1); a result, not an action: the team applies the levers, the move says where it's heading, and at the review the team checks whether it got there. The move can stay while the levers change: if one doesn't work, try another for the same move. Two kinds: an **axis move**, one rung up on one axis (9 axes × 4 transitions, 36 in all, in *Migrating axis by axis* below), and a **level move**, the whole team moving to the next level, that is, to the next situation (one per transition, L1→L2 to L4→L5, 4 in all, *The one move → Lx* in the per-level cards; L5 has none, only *Keep growing*), which gathers what the floor axes' moves have in common. In the ADR, the move line carries one of the two: the level move when the floor axes point the same way, or one axis's move when a single axis holds the level down (or when the team picks one among several). The levers always come from the library of the floor axis, or axes. The practices a move names in brackets are examples, to illustrate the result; the levers to start with come from the library of levers (practices, tools and principles whose main effect is on that axis). So the levers proposed can differ from the examples in the move, and that's normal: an example shows what the result looks like, a lever is what to try first on that axis.
- **Lens and axis** - the same nine dimensions, seen two ways: a lens is the body of knowledge we read a team through (Clark's stages, Westrum, Team Topologies, Simon's bounds…); an axis is that lens turned into a 1-5 rating. Eight lenses, plus feedback, the engine, rated as a ninth axis: it is set apart because it is what makes the rest move (without it, a team can't see whether a move happened, nor learn from a lever); it runs across all the lenses. "The floor lens" and "the floor axis" mean the same thing.
- **Level and rung** - a level names the whole team's **situation**: what its environment and its culture add up to (L1-L5), set by the floor axis; a rung is a position on one axis, rated 1 to 5. Rungs carry the level names (L1-L5), because each rung is what that axis looks like at that level: "flow at L2", "flow on rung 2" and "flow: 2/5" say the same thing. The team's level is the lowest rung across all its axes: the rung of the axis, or axes, at the floor. Why the lowest: a chain is as strong as its weakest link, and so is a team: what it shares stops where its environment gets stuck, that is, its lowest axis (information that doesn't flow, feedback that comes too late, time that runs out), never a person. The floor is where a move usually pays off most, and where AI amplifies the difficulties first. When the floor's move is out of the team's reach, a smaller step may come first (see *When several floor axes disagree*).
- **Device** - one of the two things a lever can *be*: a rule, a ritual, a tool or a structure (e.g. ground rules, a retro, CI on every commit).
- **Behaviour** - the other: a norm or a way of acting that doesn't go through any tool or written rule (e.g. a leader saying "I was wrong" first, sharing the air). The most direct way to act on the culture, since it shows the new norm with no tool in between; but still an act, not yet the culture, which only changes when the act is repeated and taken up by others.
- **Devices, culture or both** - what a lever *acts on*, not what it is. Culture is never what a lever is, only what it can act on: a team reaches its culture through devices and behaviours.

## Tone & ethos

- **Never judge a team or a person.** A team low on the scale isn't "bad", its people are
  *satisficing* (settling for a good-enough option, not the optimal one, Simon), protecting themselves rationally (Crozier). Lead with **assume best intentions**.
- Frame every level as an **environment / a culture, not a verdict** (the **environment** = the organizational devices: rules, structures, tools, deadlines, objectives and evaluation; the **culture** = the habits, norms and unspoken assumptions the team shares without having to decide them each time; neither is the people's will or worth): the *risk* of deterioration is present,
  not realized; the *opportunity* to flourish is available, not seized, the team chooses which it feeds.
- Be encouraging and concrete. Give the **one** next move clearly.
- **People before company.** We work first *with people*, before working *for* a company, the destination is the team's flourishing (juniors growing into seniors, a calmer day), not just more output. Keep the human in front of the metric.
- **Suggest, never impose (reactance).** People push back when they feel their freedom restricted, so always *offer* a lever to try, never a verdict to obey; bring the *will to suggest a solution*, not an order. *(The term* reactance *is **Jack Brehm**'s (1966); it came to me via Kevin Lalumière's talk, and he also stresses that the state of the **relationship** matters before any argument can land.)*
- **It's rarely the people, it's usually the environment.** Frame every gap as a property of the **environment** (the level the team is in), not personal failure, most often **systemic information loss** (knowledge degrades across people, time and handoffs: the telephone game, shared-model erosion, intent never written down). This *is* the scale's own stance, *each level is an environment / a culture, not a verdict*, and the Toltec **assume best intentions / don't take it personally**: **name the environment, not the person**, then change the environment.

## Status - a living tool

This is **v1** of a **continuously-improved** instrument. It will go through several versions
shaped by real team feedback; treat the current wording, axes and migration moves as the best
cut so far, **not the final word**. Fitting, *feedback is the engine* the scale itself measures,
so the tool is built to evolve the same way it asks teams to.

## Changelog

Full history: CHANGELOG.md in the repository, and the GitHub Releases page.

## Attribution & license

This skill operationalizes **Nicolas Rosado's Bounded-Rationality Maturity Scale** (his original
framework; CC BY-NC-SA 4.0). The named lenses are credited to their authors and **not owned**:
Herbert Simon (bounded rationality); Amy Edmondson (psychological safety) & Timothy R. Clark
(4 stages); Team Topologies, Matthew Skelton & Manuel Pais; Dragan Stepanović (mental-model
erosion); Margaret-Anne Storey (cognitive & intent debt, the triple-debt model); Ron Westrum (cultures); Michel Crozier & Erhard Friedberg (strategic analysis of actors). Practitioner levers in the remedy library are credited inline (e.g., Javier Lopez) and drawn from the companion ebook; the *freed-time choice* draws on the **Jevons paradox** (rebound effect) and **Tom DeMarco** (full citation in the ebook's sources).

**License:** © 2026 Nicolas Rosado. CC BY-NC-SA 4.0, a gift to the community: use it, share it, translate it, run it with your team; credit the author, keep it non-commercial, share alike (any adaptation you share stays under the same licence, CC BY-NC-SA 4.0).

**Based on, and worth reading in full.** This skill only *locates*; the documents go deep. **Everything, the white papers, the ebook, the scale and the self-locator, lives here:** <https://nicolasrosado.github.io/aiagents-montreal/research/bounded-rationality/> (a free gift to the community, CC BY-NC-SA). At the **close of a session, point the team to that page and invite them to read the one that matches their floor**:
- ***The Bounded-Rationality Maturity Scale***, the 5 levels and 8 lenses this skill is built on (walked as **9 axes**: the 8 lenses plus feedback, scored so it never drops off the floor).
- ***Where Is Your Team on the Scale?*** (the self-locator), the paper instrument, the 9-axis radar, and the full psychological-safety battery.
- ***Augmenting or Overwhelming?***, the white paper: the full argument, evidence and sources.
- ***How to Reduce Your Daily Stress in the Software Industry*** (the ebook), the full toolbox the remedy library draws its levers from.
