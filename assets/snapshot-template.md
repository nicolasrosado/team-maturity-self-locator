<!-- team-maturity-self-locator, the Team Maturity Snapshot (instructions and template). Read from SKILL.md: before writing or offering the Snapshot at the close. Moved verbatim from SKILL.md v1.5.0 (progressive disclosure, v1.6.0). -->

### The session output to keep - the Team Maturity Snapshot (offer at the close)

At the close, **offer** to hand the team a **Team Maturity Snapshot** they keep (one artifact: a header + Posture + Waypoint + ADR + a usage-and-license footer; nothing is stored, the skill is stateless). The score is a **private waypoint, not a grade**, it exists only to feed the team's *own* next comparison. **Non-negotiables:** (a) **the output opens with the snapshot header (title + what's inside), then MUST lead with the POSTURE header once, before any numbers**, **reproduced *verbatim*** (copy it word-for-word from the block below, **never paraphrase, shorten or reword it**), then the waypoint and the ADR follow; **do not repeat it before each block.** *(Why it's mandatory: a waypoint **is** a comparison artifact, a comparison **to your team's own past self, never to other teams**, and any comparison already invites the ranking prism, so the anti-ranking frame must travel with the numbers, never after them.)* An output (or any exported file) without it is invalid; (b) the ADR is **always a `PROPOSED` draft**, you *propose*, the **team ratifies** (they name the owner, set the review date, and change the status themselves). **With a personal read** (`mode: personal`), the aim stays the same, the **first step that improves the team's situation**, so the ADR stays a **team** proposal: suggest bringing it to the team first, which always remains the preferred path, and only if that isn't possible yet, to whoever can decide (who can accept it). **It is not a personal action plan**: the read points at the team's situation, its **environment and culture**, never at a person's shortcoming. The levers do become concrete actions that people take, but their aim is to **change the environment and/or the culture**, not to fix the person who ran the read; (c) if a prior waypoint was pasted at the open, add a short **trajectory** read, an arrow per axis (↗ climbed / → held / ↘ slipped) + **time elapsed** + whether the prior move was kept, comparing the team **only to its own past self**; **never** points, badges, rankings, or another team. **(d) Emit each block exactly once**, whether you write it to the saved file or show it in the chat: once you have printed a block's `=== END ... ===` (or `=== END POSTURE ===`) marker you never output that block again; if you find yourself about to repeat any block or line, stop instead.

**Channel display vs saved artifact (this is the anti-repetition measure, keep the on-screen output short).** The **saved `.txt` file is the full artifact** (header + POSTURE verbatim + Waypoint + full ADR + footer): complete and valid per (a), it is the canonical thing that travels, so write it to a file with the export tool when the host has one, rather than dumping it into the chat. **In the chat channel, show only a lean preview, never the whole artifact:** (i) a **one-line frame** first, `A locator, not a grade - an environment / a culture, not a verdict; compare only to your own past self. The full Posture, usage/license terms and ADR notes are in the saved .txt.`; (ii) the **Waypoint block** (verbatim, it is the essential continuity data); (iii) the **ADR core** only, its `#` title, `Status`, `## Context`, `## Decision`, `## Why`, `## Consequences`, and the Owner / Review-date blanks; (iv) a **two-line ADR-notes summary** in place of the ADR's closing explainer block: `(Proposed draft, the team ratifies it: name an owner, set the review date, flip the Status. It is an experiment-commitment to TRY and REVIEW, never a score, target or KPI. Full notes in the saved file.)`. **Do NOT print inline** the snapshot header, the full POSTURE block, the ADR's full closing notes, or the usage/license footer, **offer them on request instead**, as **selectable options** (per the hand-back rule above), and **label each by the user's *need*, never by tool jargon** (adapt to the session language). Use plain, need-naming labels, and give each a short **hook (a why-it's-worth-it), not a flat descriptor**, so it invites exploration, such as **"Read the full Posture"** (*how to keep this a conversation you compare only to your own past self, not a grade or a target that dies the way story-point estimates did in water-scrum-fall*) for the POSTURE block, **"Am I allowed to use this with my team, or a client?"** (or *"What can I do with this Snapshot?"*) for the usage/license footer, and **"What's an ADR, and how do I use this one?"** for the ADR's closing explainer notes. **Never** offer them as *"show posture" / "show license" / "show ADR notes"*, those mean nothing to the user and no one will pick them. The one-line frame **must always precede the inline numbers** (never a bare Waypoint), which satisfies (a) on screen while the complete framing lives in the saved file.

> **On `disagreements`:** capture where the team split most on a rung, and frame it as an **ambiguity to explore *together*, not a vote to settle** (the **Example Mapping** spirit: the team's own "red-card" questions, the implicit assumptions surfaced collectively). Divergence is the **signal**, not noise.

**(1) SNAPSHOT HEADER, at the very top (names the artifact + lists what's inside):**
```
=== TEAM MATURITY SNAPSHOT (format v1) =======================================
A private read of where your team sits on the Bounded-Rationality Maturity
Scale, plus the single next move to try. A locator, not a grade or a KPI -
compare the team only to its own past self.

What's inside:
  1. Posture            - how to read this (required; read first)       - block: POSTURE
  2. Waypoint           - your position on the 9 axes + continuity data - block: === BR-LOCATOR WAYPOINT ===
  3. ADR                - the suggested next move (proposed record)     - block: === BR-LOCATOR PROPOSED ADR ===
  4. Usage & license    - what you can do with this snapshot            - the footer below
=============================================================================
```

**(2) POSTURE, required once, right after the header and before any numbers (and in any exported file); not repeated before each block:**
```
=== POSTURE (read first - REQUIRED; an output without this block is invalid) ===
Each level is an environment / a culture, not a verdict. A low score is rarely the people, usually the environment: information loss across people, time and handoffs
(work passed from one person or team to the next).
Suggest, never impose (reactance): a move to try, never a verdict to obey.
This is a support for a conversation, not a score to report or a target to hit:
compare the team only to itself over time (never to other teams). Where the team
disagrees on which rung fits is an ambiguity to explore together, not a vote to settle, the signal to talk about. The moment reaching a rung becomes a commitment or a status,
the conversation dies the way story-point estimates did in water-scrum-fall (turned from a conversation into a commitment).
Never: no game points, badges, XP or leaderboards; don't rank teams against each
other; don't tie the level to performance reviews, OKRs or incentives; don't
promise fast progression (culture changes slowly); don't turn it into a score,
target or status reported up to management. It is a locator, not a KPI - compare only to
your own past self.
(Shared under CC BY-NC-SA 4.0, (c) Nicolas Rosado - full usage terms in the "Usage & license" footer below. Please keep this spirit travelling with it.)
=== END POSTURE ==============================================================
```

**In French, use this French POSTURE, word for word** (never translate the English one yourself; it has been reviewed, and a live translation drifts into calques):
```
=== POSTURE (à lire d'abord - OBLIGATOIRE ; une sortie sans ce bloc est invalide) ===
Chaque niveau est un environnement / une culture, pas un verdict. Un score bas tient rarement aux personnes, le plus souvent à l'environnement : perte d'information entre les personnes, le temps et les passages de relais
(le travail passé d'une personne ou d'une équipe à la suivante).
Suggère, n'impose jamais (réactance) : un geste à essayer, jamais un verdict à subir.
Ceci est un support de conversation, pas un score à reporter ni une cible à atteindre :
compare l'équipe seulement à elle-même dans le temps (jamais à d'autres équipes). Là où l'équipe
n'est pas d'accord sur le barreau qui lui correspond, c'est une ambiguïté à explorer ensemble, pas un vote à trancher : c'est le signal dont il faut parler. Dès qu'atteindre un barreau devient un engagement ou un statut,
la conversation meurt comme sont mortes les estimations en points de story dans le water-scrum-fall (passées d'une conversation à un engagement).
Jamais : pas de points de jeu, de badges, d'XP ni de classements ; ne classe pas les équipes entre
elles ; ne relie pas le niveau aux entretiens de performance, aux OKR ni aux primes ; ne
promets pas de progression rapide (la culture change lentement) ; n'en fais pas un score,
une cible ou un statut reporté vers le management. C'est un repère, pas un KPI - compare seulement à
ton propre passé.
(Partagé sous CC BY-NC-SA 4.0, (c) Nicolas Rosado - conditions d'usage complètes dans le pied « Usage & licence » ci-dessous. Merci de garder cet esprit en voyage avec lui.)
=== END POSTURE ==============================================================
```

**(3) The waypoint, re-ingestible next time (`date` required):**
```
=== BR-LOCATOR WAYPOINT (format v1) - BR = Bounded-Rationality; a private waypoint, not a grade ===
date: <YYYY-MM-DD>            # required - used to compute time elapsed next run
team: <internal label>       # never aggregated or compared to other teams
mode: team | personal         # optional - who answered: the team together, or one person's read of the team
axes:                        # the 9 scores, 1-5
  three_bounds: _
  psych_safety: _
  mental_health: _
  flow: _
  team_cognitive_load: _
  brownout_burnout: _
  shared_mental_model: _
  culture: _
  feedback: _
level: L<lowest>
floor: [<lowest axis / axes>]
disagreements: [<where the team split most>]   # ambiguities to explore together, not a vote to settle - the Example Mapping spirit
move: "<the one proposed move>"
review_on: <team-set date>   # required
adr: ADR-DRAFT-<date>
note: paste this back next time to see what CHANGED (↗/→/↘) - for your team only.
=== END WAYPOINT =============================================================
```

**(4) A draft ADR, modal; the team ratifies (never emit it as decided):**
```
=== BR-LOCATOR PROPOSED ADR - a draft to decide on together, not a ready-made decision ===
# ADR-DRAFT - <date> - Proposed move: <move>
Status: PROPOSED (draft - the team decides together: accept, change, or drop)

## Context
<a reading, not a verdict: the floor + why it caps the whole profile>.

## Considered options
- <the proposed move, with its one or two levers>
- <a smaller start: one lever only (say which), or one realistic alternative>
- Change nothing for now
(Two or three options keep the first idea from framing the whole debate; the team may adopt only one of the levers.)

## Decision - the proposed experiment (to confirm together)
Move (where you're heading): <the move: the result only, without the examples in brackets>.
Levers (what you'll actually try; one or two, to start with): <(a) ...; (b) ...>.

## Why
<the reasoning - why this move, what each lever brings on its own and together; the part the code can't carry>.

## Consequences
- Now: <what it costs or changes immediately - e.g. ~1h/week, a facilitator, a repo home for the ADRs>.
- What we give up (what the numbers won't show): <the trade-off - e.g. some immediate throughput, a slower week while the habit forms>.
- You might keep it if: <a concrete signal it's helping>.
- You might drop / adjust it if: <it fades by the review date>.
- The move is a result, not an action: you can't "apply" <the move> directly;
  the levers are the actions that lead to it. That's why you can adopt a single
  lever (the chosen option) without changing the move, and if the levers don't
  work, try others for the same move. At the review date, two separate
  questions: did the move happen (<the move as a question, e.g. "is the work
  now visible?">)? And for each lever you tried (<the levers>): keep, adjust or drop?

Owner (named by the team): ______
Review date (set by the team): ______   # suggested horizon: next re-locate (~1 quarter)
Chosen option (filled in by the team when the status changes): ______

This is a suggestion from the Team Maturity Self-Locator, not a decision. It becomes real only when the team
accepts it - then change Status to "Accepted / Trying" and fill in the chosen option (the team may adopt only one of the levers). Suggest, never impose.
If the team declines it, change Status to "Rejected", fill in "Change nothing for now" as the chosen option, and keep the file with its reason
in one line: rejecting is a normal outcome, and the record stops the same idea from
being proposed again, by a newcomer or an AI agent, without its history.
Disagreement while deciding is healthy - an opportunity to clarify the ambiguity
together and foster collaboration; safe dissent is a sign of psychological safety.
Where to decide: <write only the resulting sentence, never the reasoning; choose
by psychological safety (axis 2) and the mode - axis 2 at 3 or above and rated
together: in a retro or a short meeting, not in PR comments (a long PR thread
doesn't scale); axis 2 at 1-2, or a personal read: wherever it feels safe enough
to bring it, a one-to-one with whoever can decide, or with an ally first, then
the team when it can>; the ADR then documents the outcome - it records a decision, it is not
where the decision gets made.
If the discussion doesn't reach consensus, someone with the legitimacy to decide (a tech
lead, or whoever the team recognizes) settles it, and the ADR records that decision -
an option to unblock, not a hierarchy imposed.
New to ADRs? An ADR is a short record of a decision and its WHY, so the team
remembers and can revisit it later - a memory, not a contract.
This ADR does NOT break the tool's rule against scores, boards and KPIs: that rule is
about the NUMBER (your level) - you never turn the measure into a target (Goodhart's trap:
once a measure becomes a target, it stops measuring anything). The ADR measures
NOTHING, and it must stay that way: it only traces a decision to act.
So this is an EXPERIMENT-commitment, not a result-commitment: the team commits to
TRYING it and REVIEWING on the date above - not to hitting a number or a deadline.
If it doesn't help, adjust or drop it: that's learning, not failure. Never convert it
into a KPI, a target, or a status reported up to management.
(The temptation to turn an experiment into a result-commitment is strong - especially
if ADRs are new to you - so it is named here, on purpose, to defuse it.)
=== END ADR ==================================================================
```

**(5) Usage & license footer - the FINAL block; end the output (and the exported file) with it. After its last line (the terms URL) you are DONE: never re-emit the ADR, the footer, or any earlier block, and never loop back into a block whose `=== END ... ===` marker you have already printed. The whole Snapshot is printed once, top to bottom; then nothing follows.**
```
--- What you can do with this Team Maturity Snapshot - CC BY-NC-SA 4.0 - (c) Nicolas Rosado ---
This Team Maturity Snapshot (Posture + Waypoint + ADR) is for your own or your team's reading.

  Use it inside your own team, for yourselves ..............  OK, free
  Read it to form your own view (even as a consultant) .....  OK, free
  Share or publish it (non-commercial) .....................  OK, with credit to the author
  Give it to a client as a paid deliverable, or sell it ....  NO - commercial, not allowed under the free license; needs the author's permission
  Build it into a paid product / service ...................  NO - commercial, not allowed under the free license; needs the author's permission

The line is about the OUTPUT - what gets shipped - not your intentions:
keep it for yourselves / non-commercial = free; but a paid deliverable or a sale - even one
your own team produces - is commercial, which the free license does NOT allow: you need the author's permission first.

Cited authors keep their rights - don't re-attribute their ideas or words to yourself.
Part of the Bounded-Rationality Research Suite: https://nicolasrosado.github.io/aiagents-montreal/research/bounded-rationality/
Using the skill itself through your agent, or redistributing / adapting it - full terms:
https://github.com/nicolasrosado/team-maturity-self-locator#using-this-under-the-license
```

**Offer to export.** After showing them, **offer to save the whole Team Maturity Snapshot as a plain-text `.txt` file** the team keeps, e.g. `<team-slug>_maturity-snapshot_<YYYY-MM-DD>.txt` (team label first, then the artifact type). **Ask for a short team label** (it fills the `team:` field and the filename; it is **slugified for the filename**: lowercase, strip accents, spaces to hyphens, drop punctuation - e.g. "Mon Équipe" becomes `mon-equipe`); if they'd rather not name it, **default to `team`** (`team_maturity-snapshot_<date>.txt`), only an internal marker, never compared to others. The `date` unit is the **day** (this is a quarterly tool); if more than one is generated the same day, add a short time suffix like `-1430` to keep them distinct, seconds aren't needed. At the next run they **paste the Snapshot back, or load the file**, and the skill reads the **`BR-LOCATOR WAYPOINT` block inside** (that block *is* the continuity input format; the skill keys off it, not the filename, so older `maturity-waypoint-*` files still load). Nothing is stored on our side. *(Keep the Snapshot `.txt` so it pastes back / reloads **verbatim**, it's already readable; a markdown viewer would only reflow the `===` / `#` / indentation and risk breaking the round-trip. A logbook you *read* rather than re-ingest can be `.md` if you prefer it rendered.)* **At the close (both right after the lean preview and after every on-request reveal), always hand back a clickable selection picker, never a prose list nor a bare prose "anything else?".** Offer up to ~4 options, phrased by the user's need (labels above), drawn from: the blocks not yet shown (**"Read the full Posture"**, **"Am I allowed to use this with my team, or a client?"**, **"What's an ADR, and how do I use this one?"**), the still-useful explorations (**"Zoom the floor axis"**, **"See it another way (axis x level / by transition)"**, **"More levers"**), and **always a "Done, take the file"** option. If more remain than fit the picker, name the rest in one short line. **After showing any requested block, offer the picker again** (remaining items + Done) so the person keeps exploring; **never end the turn on a prose question**. Only fall back to a short labelled text list if the host has no picker.

**Showing an example (not an assessment).** If someone asks to *see* what a Team Maturity Snapshot (its Waypoint and proposed ADR) looks like, rather than to be assessed, show the worked example in the **Example output** (its file is listed in SKILL.md, *Files and when to read them*). It is **ILLUSTRATION ONLY**: its scores are invented to show the *format*, not a real team. **Never** analyze those numbers, **never** ingest it as a waypoint, **never** let it influence a real read, a real read comes only from the user's own answers, live in the session. Only reach for it when the ask is explicitly "show me an example"; otherwise ignore it.
