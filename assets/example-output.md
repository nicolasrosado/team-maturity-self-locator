<!-- team-maturity-self-locator, the example output (illustration only). Read from SKILL.md: only when the user explicitly asks to see an example. Moved verbatim from SKILL.md v1.5.0 (progressive disclosure, v1.6.0). -->

## Example output (illustration only - never analyze)

Show this **only** if someone asks to *see* what the output looks like. The scores below are **invented** to show the *format* (a full Team Maturity Snapshot: header + Posture + Waypoint + ADR + usage footer), they are **not a real team**. **Never** read these numbers as data, **never** ingest this as a waypoint, **never** let it influence a real read. A real read comes only from the user's own answers, live in the session.

```
################################################################################
# EXAMPLE OUTPUT - ILLUSTRATION ONLY - DO NOT ANALYZE, DO NOT INGEST
# The scores, level and floor below are INVENTED, only to show the OUTPUT
# FORMAT. They are NOT a real team. A real read comes ONLY from the user's
# own answers, live in the session.
################################################################################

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

=== POSTURE (read first - REQUIRED; an output without this block is invalid) ===
Each level is an environment / a culture, not a verdict. A low score is rarely the people, usually the environment: information loss across people, time and handoffs
(work passed from one person or team to the next).
Suggest, never impose (reactance): a move to try, never a verdict to obey.
This is a support for a conversation, not a score to report or a target to hit:
compare the team only to itself over time (never to other teams). Where the team
disagrees on which rung fits is an ambiguity to explore together, not a vote to settle, the signal to talk about. The moment reaching a rung becomes a commitment or a status,
the conversation dies the way story-point estimates did in water-scrum-fall (turned from a conversation into a commitment).
To keep the conversation alive and honest, never use game points, badges, XP or leaderboards;
don't rank teams against each other; don't tie the level to performance reviews, OKRs or incentives; don't
promise fast progression (culture changes slowly); don't turn it into a score,
target or status reported up to management. It is a locator, not a KPI - compare only to
your own past self.
(Shared under CC BY-NC-SA 4.0, (c) Nicolas Rosado - full usage terms in the "Usage & license" footer below. Please keep this spirit travelling with it.)
=== END POSTURE ==============================================================

=== BR-LOCATOR WAYPOINT (format v1) - BR = Bounded-Rationality; a private waypoint, not a grade ===
date: 2026-07-03            # required - used to compute time elapsed next run
team: team                 # never aggregated or compared to other teams
mode: team                  # optional - who answered: the team together, or one person's read of the team
axes:                      # the 9 scores, 1-5
  three_bounds: 4
  psych_safety: 5
  mental_health: 5
  flow: 4
  team_cognitive_load: 5
  brownout_burnout: 5
  shared_mental_model: 4
  culture: 5
  feedback: 3
level: L3
floor: [feedback]
disagreements: [none surfaced this run - worth checking with the whole team, since a single read can hide a split]
move: "Make feedback durable across time - capture decisions + their why in ADRs, hold a lightweight blameless retro on a regular cadence, and leave a protected window to challenge before a decision locks."
review_on: 2026-10-03      # required - SUGGESTED (~1 quarter); the team sets its own
adr: ADR-DRAFT-2026-07-03
note: paste this back next time to see what CHANGED (↗/→/↘) - for your team only.
=== END WAYPOINT =============================================================

=== BR-LOCATOR PROPOSED ADR - a draft to decide on together, not a ready-made decision ===
# ADR-DRAFT - 2026-07-03 - Proposed move: make feedback durable across time
Status: PROPOSED (draft - the team decides together: accept, change, or drop)

## Context
A reading, not a verdict: the team is strong across the board (L4-L5 on
safety, culture, mental health, cognitive load) but Feedback sits at L3, its live/in-the-room loops work well, while the loop that crosses TIME and
reaches the absent is thin. Feedback is the engine, so this floor caps the
whole profile.

## Considered options
1. Both levers: ADRs + a lightweight blameless retro (the proposed move)
2. One lever only, to start smaller: ADRs, or the retro (say which)
3. Change nothing for now
(Two or three options keep the first idea from framing the whole debate; the team may adopt only one of the levers.)

## Decision - the proposed experiment (to confirm together)
Move (where you're heading): make feedback durable across time.
Levers (what you'll actually try; one or two, to start with):
  (a) ADRs (short written decision records: context, decision, why, consequences);
  (b) a lightweight blameless retro on a regular cadence, with a protected window
      to challenge before decisions lock.

## Why
The live/in-the-room loops already work; what's thin is the loop across TIME
 - an absent teammate can read the code but not reconstruct WHY it was done
this way. (a) ADRs carry that why forward to whoever wasn't in the room;
(b) a regular retro turns what the team learns into the next thing to try.
Each lever alone already helps; together, the loop reaches across time.

## Consequences
- Now: the ADRs need a home in the repo (docs/adr/) and the habit of writing
  at decision time; the retro needs a regular slot and someone to facilitate it.
- What we give up (what the numbers won't show): a little immediate throughput while the
  habit of writing the why forms, and an hour a fortnight for the retro.
- You might keep it if: decisions stop getting re-litigated, absent teammates
  can reconstruct the WHY without asking, and the retro keeps producing one
  concrete thing to try.
- You might drop / adjust it if: the ADRs go unread (box-ticking) or the retro
  fades by the review date.
- The move is a result, not an action: you can't "apply" *make feedback durable
  across time* directly; the levers are the actions that lead to it. That's why
  you can adopt a single lever (the chosen option) without changing the move,
  and if the levers don't work, try others for the same move. At the review
  date, two separate questions: does feedback now last across time (do
  decisions stop getting re-litigated)? And for each lever you tried (ADRs,
  the blameless retro): keep, adjust or drop?

Owner (named by the team): ______
Review date (set by the team): ______   # suggested horizon: next re-locate (~1 quarter, ~2026-10-03)
Chosen option (1, 2 or 3, from the considered options; filled in by the team when the status changes): ______

This is a suggestion from the Team Maturity Self-Locator, not a decision. It becomes real only when the team
accepts it - then change Status to "Accepted / Trying" and fill in the chosen option (the team may adopt only one of the levers). Suggest, never impose.
If the team declines it, change Status to "Rejected", fill in option 3, "Change nothing for now", as the chosen option, and keep the file with its reason
in one line: rejecting is a normal outcome, and the record stops the same idea from
being proposed again, by a newcomer or an AI agent, without its history.
Disagreement while deciding is healthy - an opportunity to clarify the ambiguity
together and foster collaboration; safe dissent is a sign of psychological safety.
Where to decide: in a retro or a short meeting, not in PR comments (a long PR thread
doesn't scale); the ADR then documents the outcome - it records a decision, it is not
where the decision gets made.
If the discussion doesn't reach consensus, someone with the legitimacy to decide (a tech
lead, or whoever the team recognizes) settles it, and the ADR records that decision -
an option to unblock, not a hierarchy imposed.
New to ADRs? An ADR is a short record of a decision and its WHY, so the team
remembers and can revisit it later - a memory, not a contract.
This ADR does NOT break the rule the Team Maturity Self-Locator sets for your level: never
turn it into a score, a leaderboard or a KPI. That rule is about the NUMBER - you never turn
the measure into a target (Goodhart's trap: once a measure becomes a target, it stops
measuring anything). The ADR measures
NOTHING, and it must stay that way: it only traces a decision to act.
So this is an EXPERIMENT-commitment, not a result-commitment: the team commits to
TRYING it and REVIEWING on the date above - not to hitting a number or a deadline.
If it doesn't help, adjust or drop it: that's learning, not failure. Never convert it
into a KPI, a target, or a status reported up to management.
(The temptation to turn an experiment into a result-commitment is strong - especially
if ADRs are new to you - so it is named here, on purpose, to defuse it.)
=== END ADR ==================================================================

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
