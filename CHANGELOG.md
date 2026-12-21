# Changelog

All notable changes to the `team-maturity-self-locator` skill are recorded here.
The skill line is versioned independently from the research-suite documents.

## [1.7.0] - 2026-12

A Snapshot fully in French when the team wants it, a new view of the team's position, and the screen no longer hidden by the next question. Same assessment, same level rule, same Waypoint format (v1): a Snapshot saved with 1.6.x loads unchanged.

- **A long block is read before the next question**: a picker opens over the conversation and could hide what was just shown (the map of the scale was hidden by the "who is answering?" question). After a long block (the map, the matrix, the per-level cards, the axis-by-axis migration, the read-out, the Snapshot), the turn now ends with one plain line, *say **continue** when you're ready*, and the next question comes, with its picker, at the next turn. Short turns (an axis and its five rungs) keep their picker. The read-out's line names what comes next.
- **The Snapshot in French, word for word**: in a French session, the skill asks once which language the Snapshot should be in (*a team's language isn't always the language of its code and repositories*), French or English; the answer sets the whole Snapshot. In French, the header, the POSTURE, the ADR (every label and every note) and the usage and license footer are official French blocks, copied word for word instead of translated live, which mixed English and French labels. They live in their own file, `assets/snapshot-template_fr.md`, read only for a French Snapshot: an English session never loads them. The `=== ... ===` markers, `ADR-DRAFT` and the Waypoint keys stay in English, so any Snapshot reloads. The French Snapshot addresses the team as *vous*.
- **A fourth view, on request: Level and rungs (zoom)**: the text equivalent of the scale's level-and-rung figure. The team's level on the left, its rung on each of the nine axes in numbered columns, the floor line joining them, and the move one rung up; brackets mark where the team is, braces where it's heading (on one axis, or on every floor axis for a level move); the axis names sit in a legend, which keeps the view narrow enough in French. Offered with the other views, never imposed.
- **A clearer ADR**: the considered options are numbered 1 to 3, each lever has its own line, lettered (a) and (b), and the chosen option says it is 1, 2 or 3, so options and levers can't be confused. The note on Goodhart's trap now states the rule it refers to (never turn your level into a score, a leaderboard or a KPI), since an ADR is often read alone, in the team's repo.
- **The POSTURE says why**: its list of what never to do now opens with *to keep the conversation alive and honest*; a new explainer says why each item (points, rankings, ties to performance reviews, promises of fast progress, targets reported upward) pushes a team to answer what suits it rather than what it lives.

## [1.6.0] - 2026-12

Lighter to load, same behaviour. The skill is split into a core and files read on demand (progressive disclosure): nothing is added, nothing is rewritten. Same assessment, same level rule, same Snapshot and Waypoint format (v1): a Snapshot saved with 1.5.x loads unchanged.

- **A core and files read on demand**: `SKILL.md` now holds how to run a session, the nine axes, the scoring, the corrections that always apply and the glossary (about 9,000 tokens instead of about 43,000). The per-level cards, the matrix, the levers, the explainers, the license terms, the Snapshot template and the example output moved, unchanged, to `references/` and `assets/`, read with the Read tool only when the session needs them; a table at the top of `SKILL.md` says which file to read when.
- **About half the cost, same relevance**: measured on the same 29 prompts, 3 runs each, before and after: about -42% overall, -64 to -77% on short questions (a question about the scale no longer loads the whole instrument), -6 to -31% on a full Snapshot, at the price of a few seconds (a full session now reads its files in a few steps). The posture is still reproduced word for word, and the same answers give the same levels and floors.
- **Gotchas**: the corrections that always apply (no third-party names inside the artifacts handed to the team, since the Snapshot, Waypoint and ADR travel into the team's own repos as the record of its decisions; every idea stays credited to its author in the conversation, in the skill and in the companion documents; the French corpus terms; read the reference files whole) are grouped in one section of the core.
- **Install the whole folder**: since the skill now reads its own files, clone, copy or link the whole folder, not only `SKILL.md` (README updated). The frontmatter grants `allowed-tools: Read`, so the skill reads its files without a permission prompt; the version moved to `metadata`, as the Agent Skills specification describes.

## [1.5.0] - 2026-12

Reading the gap between a team's devices and its culture, a clearer ADR for the team that receives it, and the corpus vocabulary made explicit. Same level rule, same Waypoint format (v1). Backward-compatible: a Snapshot saved with 1.4.x loads unchanged.

- **The gap between devices and culture**: the read-out now compares the axes that lean clearly to the culture (psychological safety, Westrum culture) with those that lean clearly to the devices (flow, team cognitive load), the lower score on each side. A gap is named only when it is two rungs or more, in modal terms: devices ahead of the culture (tools or rules put in place before the culture is ready can be emptied of their meaning), or culture ahead of the devices (the momentum may rest on willpower). The five mixed axes count for the level, the move and the levers, but not for the gap, since a low score there doesn't say which side the difficulty comes from. The gap changes neither the level nor the move. When a gap is named, each side is glossed in the sentence itself; asked why an axis leans one way, the skill answers on its own, without needing the scale.
- **Levers classified by what they act on**, not by what they are: culture, devices, or both (a device that grows a culture). When a gap shows, the skill prefers, among the levers that fit the floor, those that act on the side that lags, and always says so in one line; it never excludes the others. The personal mental-health tools stay out of this: they act on the person, not on the team.
- **The move and the levers, explained in the ADR**: the labels now say what each is (*Move: where you're heading*; *Levers: what you'll actually try*), the move line carries the result only, without the examples in brackets, and *Consequences* adds that the move is a result, not an action: the team applies the levers, can adopt a single one without changing the move, and can try others if they don't work. At the review date, two separate questions: did the move happen? And for each lever: keep, adjust or drop? The move line carries either the level move (when the floor axes point the same way) or one axis's move (when a single axis holds the level down, or the team picks one); the levers always come from the floor axis's library. The example ADR's title carries the move only.
- **The POSTURE, clearer and in French**: it now says "where the team disagrees on which rung fits" and "the moment reaching a rung becomes a commitment or a status, the conversation dies"; in French, the skill uses an official French POSTURE, word for word, instead of translating it live.
- **The corpus vocabulary, in the glossary**: *practice* (what a team does) and *lever* (a practice, a tool or a principle chosen to move an axis: any practice used that way is a lever, not every lever is a practice); *move*, of two kinds, the **axis move** (one rung up on one axis: 9 axes × 4 transitions, 36 in all) and the **level move** (the whole team moving to the next level, that is, to the next situation: one per transition, 4 in all), whose bracketed practices are examples only, so the levers proposed can differ from them, and that's normal; *lens and axis* (the same nine dimensions, with feedback as the engine); *level and rung* (a level names the whole team's situation, what its environment and its culture add up to; rungs carry the level names; the level is the lowest rung across all axes, because what a team shares stops where its environment gets stuck, never at a person; when the floor's move is out of reach, a smaller step may come first); *device or behaviour* (what a lever is) and *devices, culture or both* (what it acts on); and what a level is made of, now also read as the team's formal organization (the environment) and its informal one (the culture and the actors' strategies), after Alexandre-Bailly et al.
- **Move examples marked as examples**: the practices a move names are marked *e.g.*, for axis moves and level moves alike; the transition view now says *level move* and *axis move*.
- **French corpus terms**: in French, *Move* is rendered as *Geste*, *Levers* as *Leviers*, *Practice* as *Pratique*, *Device* as *Dispositif*, *Behaviour* as *Comportement*, and *rung* as *barreau*, as in the scale; "the move is a result, not an action" is rendered without a calque.
- **Trunk-based development and MinimumCD made explicit**: TBD is spelled out, and presented as one of MinimumCD's practices, which a team can adopt on its own first; MinimumCD is glossed as the minimum technical baseline for continuous delivery.

## [1.4.0] - 2026-12

A clearer start and a safer way out; same assessment, same level rule, same Waypoint format (v1, with one optional field). Backward-compatible: a Snapshot saved with 1.3.x loads unchanged.

- **Who is answering, asked every time**: at the start, the skill asks whether the team is rating together or one person is giving a personal read of the team, warmly and with nothing to prepare, never implying one is better. A personal read is named as that person's view of the team's level. The answer is recorded in the Waypoint as an optional `mode:` field (`team` or `personal`); older Waypoints without it load unchanged.
- **The ADR stays a team proposal, and is not a personal action plan**: with a personal read, the aim is still the first step that improves the team's situation; the read points at the team's environment and culture, never at a person's shortcoming, and the levers aim to change the environment and/or the culture.
- **Where to decide follows psychological safety and the mode**: with psychological safety at 3 or above and a team rating together, a retro or a short meeting; with psychological safety at 1-2, or a personal read, a one-to-one with whoever can decide, or an ally first, then the team when it can. The ADR carries the resulting sentence, never the reasoning.
- **The paradox, named where it changes behaviour**: the tool helps most where it is hardest to use, so the open asks for nothing and the close only proposes.
- **Calculated, not guessed**: asked whether the AI decides the level, the skill says plainly that the level and the floor follow a fixed rule (same answers, same level), that the move comes from the scale's table, and that only the ADR's levers and wording are drafted by the model, with a short table of what is fixed and what is proposed.
- **"Hold" made explicit**: holding means not losing what has been gained; at L1, a healthier line, not letting things get worse while the team takes its first step.
- **New levers for a shared model**: an ontology (the domain's concepts and their relations, so people and agents reason from the same ones), Event Storming and Example Mapping to build the model together, Value Stream Mapping to see the whole flow; credited in the skill (presented by Bernadin Namoano and Yoan Thirion, CraftCode; Event Storming by Alberto Brandolini).
- **No third-party names in the artifacts**, now an explicit rule: the Snapshot, Waypoint and ADR travel into the team's own repos, where they stay as the record of its decisions, so they carry no speaker's or author's name; each lever is described by what it is, never by who presented or credited it. Credits stay in the conversation and in the skill.
- **Content made explicit**: why one visible act of leadership vulnerability, repeated, makes it safe to belong; predictive TDD explained (the red step stated as a hypothesis); the culture defined as what a team shares without having to decide it *each time*.
- **The library of levers**: the remedy library, first drawn from the companion ebook, is named as enriched with practices from the meetup talks and podcast episodes.

## [1.3.0] - 2026-12

Richer content and a sharper ADR; same assessment flow, same Waypoint format (v1). Backward-compatible: a Snapshot saved with 1.2.x loads unchanged.

- **Axis 1 (the three bounds) rated through three short questions**, one per bound (information: what we can know; cognition: what we can make sense of; time: when we can think it through). The axis takes the lowest of the three, never an average, and names the bound that pulls it down. Time is now spelled out on every rung (L5: time protected by the system).
- **What a level is made of**: "environment" and "culture" are now defined where the skill uses them (the environment = the organizational devices; the culture = the habits, norms and assumptions a team shares without having to decide them), and a new explainer, on request, sets out the three spheres (environment, culture, actors; Alexandre-Bailly et al., 2016, Crozier & Friedberg), how a team relates to them level by level, and why AI, as a device, amplifies whatever culture it lands on.
- **Every rung illustrated**: the few rungs that had no concrete example now have one (axes 4 to 9), so a team can recognise itself.
- **ADR: one move, one or two levers, a chosen option**: the draft ADR now separates the **move** from the one or two **levers** that start it, offers a smaller start among the considered options (one lever only), explains in the *why* what each lever brings on its own and together, and adds a **chosen option** line the team fills in when it decides (borrowed from MADR's *decision outcome*; declining = status *Rejected* with "Change nothing for now" as the chosen option); the ADR measures nothing, "and it must stay that way".
- **A sharper ADR**: a short *Considered options* section (including "change nothing for now"), a *What we give up* line, where the discussion happens (a retro or a short meeting, not PR comments), who settles it if no consensus comes, and *Rejected* as a normal outcome to keep. The artifacts handed to a team (Snapshot, Waypoint, ADR) carry no third-party names; credits stay in the skill.
- **New moves and levers**, each credited: collective waiting when mobbing with AI (James Herr's team), a working agreement and "yes, and" to open a session, share the air, daily pairing (Steven Diamante), a safe-to-fail path for newcomers (time-to-autonomy, Julie Baillon), giving back to the digital commons at L5, and experimental ways to verify an agent's work.
- **Levers defined once**: the seven levers that were described twice (glossary and how-to) now have a single line each, with credit, a one-sentence definition and how to run it.
- **Credits re-checked**: sociable tests (Jay Fields, popularized by Martin Fowler), walking skeleton and ports & adapters (Alistair Cockburn), cognitive surrender (Steven Shaw & Gideon Nave, Wharton), anchoring (Tversky & Kahneman, 1974), and the speakers' practices named as the speakers follow them.
- **"An environment / a culture, not a verdict"** used consistently, including in the Posture block.
- **French answers about the licence** use the official Creative Commons names (*Partage dans les Mêmes Conditions*, never *à l'identique*), and share-alike is glossed as in the suite: any adaptation you share stays under the same licence.
- **Leaner file**: the token estimate and the in-file changelog were removed (full history lives here).

## [1.2.1] - 2026-11

Corrections only, no behaviour or feature change. Backward-compatible.

- **Attributions re-checked** against the talk transcripts and the cited sources: cognitive and intent debt credited to Margaret-Anne Storey (as cited by Dragan Stepanović); Ship / Show / Ask credited to Rouan Wilsenach (cited by William Bernting); breadcrumbs to James Herr's team; beads to Steve Yegge; Lopez's *black box* sourced to his article; Lopez's own wording restored ("more close to the decisions taken inside the code").
- **One wording fix**: collective ownership now reads "we missed it together, not just me" (the old "the team validated it" could suggest a bug was knowingly approved).
- **Share-alike spelled out** in the usage footer: any adaptation you share stays under the same licence, CC BY-NC-SA 4.0.

## [1.2.0] - 2026-07

Leaner on-screen output; the saved `.txt` artifact is unchanged and complete. The assessment itself is unchanged. Backward-compatible.

- **Lean on-screen Snapshot**: in the chat, the Snapshot now shows a one-line reading frame + the Waypoint + the ADR core (Context / Decision / Why / Consequences + the owner/review blanks) + a two-line ADR-notes summary. The full POSTURE, the usage/license footer, and the ADR's closing explainer notes are written to the saved file and offered on request, no longer dumped inline.
- **Need-named on-request options** (never tool jargon): e.g. "Read the full Posture", "Am I allowed to use this with my team, or a client?", "What's an ADR, and how do I use this one?", each with a short why-it's-worth-it hook.
- **Close is a selection picker, not prose**, re-offered after each reveal so the reader can keep exploring, with a "Done, take the file" always present. (Picker caps at ~4 options, so items rotate rather than all showing at once.)
- **Anti-duplication guard**: emit each block exactly once; defends against a generation glitch that occasionally echoed the ADR/footer (or a waypoint tail) twice in the on-screen print. The saved file was always clean.

## [1.1.1] - 2026-07

Wording only, no behaviour or feature change. Backward-compatible.

- **License section clarified**: sharpened the wording on invoking vs bundling vs adapting the skill (invoking via your own agent isn't merging; only *adapting* triggers share-alike; attribution and non-commercial still apply), and cleaned the section's punctuation.
- **AI-tell read-out reworded**: when a "tell" axis is the floor but not at L1-L2, the skill now states the reading plainly and calmly, without the "danger zone" / "no alarm" phrasing that could still surface in the output. Keeps it modal, consistent with the tool's non-judgmental framing.
- **README**: the zoom bullet now reflects that the skill zooms into any floor axis with sub-structure (psychological safety, the three bounds, feedback, shared mental model), not psychological safety alone.

## [1.1.0] - 2026-07

Output renamed and the skill made self-explanatory about usage rights. Backward-compatible.

- **Output → "Team Maturity Snapshot"**: the whole generated artifact now has a self-describing header (names it + lists its sections) and a usage-and-license footer. Sections: Posture + Waypoint + ADR. The position block keeps the name **Waypoint**.
- **The skill now answers usage/license questions** ("can I use it with a client? via my agent? bundle it?") plainly and non-judgmentally, from an embedded, self-contained license section: own team vs paying clients, the *outputs-not-intentions* rule, and call vs bundle vs adaptation.
- **File naming**: saved snapshots are `<team-slug>_maturity-snapshot_<date>.txt` (team label first). Older `maturity-waypoint-*` files still load, the skill keys off the `BR-LOCATOR WAYPOINT` block, not the filename.
- Non-judgmental framing preserved; the assessment flow is unchanged; past waypoints re-ingest.

## [1.0.0] - 2026-07

Initial public release, extracted into its own repository as the canonical source
of truth for the skill.

- Interactive 9-axis self-location on the Bounded-Rationality Maturity Scale.
- Level computed as the floor (lowest axis), never an average.
- Psychological-safety deep-dive (Clark's four stages) when that axis is the floor.
- Floor-matched levers drawn from the companion ebook's toolbox.
- Non-judgmental framing throughout: environments, not verdicts; suggest, never impose.
- EN / FR support.
