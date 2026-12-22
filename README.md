# team-maturity-self-locator

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

> **A Claude skill.** An interactive, non-judgmental self-assessment that locates a software
> team on the **Bounded-Rationality Maturity Scale** (Nicolas Rosado) and suggests the single
> highest-leverage next move. A *living tool*, continuously improved.

**Skill command:** `/team-maturity-self-locator` - **Version 1.7.0** - Free gift to the community (**CC BY-NC-SA 4.0**)

> This repository is the **canonical source of truth** for the skill.

Part of the Bounded-Rationality research suite (white papers, an ebook, the scale, and this
self-locator). Everything lives here:
<https://nicolasrosado.github.io/aiagents-montreal/research/bounded-rationality/>

## Follow along

- **Star** or **watch** this repo to be notified of new versions, no need to check back.
- Found something off, unclear, or an idea to improve it? **Open an issue.** The right to make
  mistakes this work advocates for applies to its author too, so constructive feedback on any
  inconsistency is warmly welcome.

## Install

The skill is a **folder**: `SKILL.md` (the core) plus `references/` and `assets/`, which the skill
reads only when a session needs them. Install the **whole folder**, so it sits at:

```
~/.claude/skills/team-maturity-self-locator/
├── SKILL.md
├── references/
└── assets/
```

The simplest way is to clone it there directly (a `git pull` in that folder then picks up new versions):

```bash
git clone https://github.com/nicolasrosado/team-maturity-self-locator.git ~/.claude/skills/team-maturity-self-locator
```

Or keep the clone elsewhere and link the whole folder:

```bash
git clone https://github.com/nicolasrosado/team-maturity-self-locator.git
ln -s "$(pwd)/team-maturity-self-locator" ~/.claude/skills/team-maturity-self-locator
```

*(Claude loads `SKILL.md` at launch, and reads the files in `references/` and `assets/` only when a
session needs them; the skill grants itself `allowed-tools: Read`, so this happens without a permission
prompt. **Since 1.6.0, don't copy `SKILL.md` alone**: without the two folders next to it, the skill can't
write the Team Maturity Snapshot.)*

## Run

In Claude Code (or any Claude that loads skills), type:

```
/team-maturity-self-locator
```

Then answer the questions. The skill walks your team through **9 axes**, computes your **floor**
(your level = the lowest axis, not an average), and suggests **one** next move, framed as a team
experiment, never a verdict. No setup, no account, **nothing leaves the conversation**.

## What it does

- Walks the 9 axes one at a time (with an example for each), in your language (EN/FR).
- Computes the level as the **lowest** axis, not an average.
- Zooms into a floor axis that has sub-structure: **psychological safety** (Clark's four stages), the **three bounds** (information / cognition / time), **feedback** loops, or **shared mental model** (its cognitive and intent debts).
- Suggests 1 to 2 **levers** matched to the floor (drawn from the companion ebook's toolbox).
- Stays **non-judgmental**: it's the *environment*, not the people; suggest, never impose.

## How this skill is tested

A skill is text that a model executes, so it is checked by watching it run, not by rereading it. Every change to `SKILL.md` or its files goes through **before / after runs**: the same recorded prompts (opening a session, full Snapshots in English and French, explanations, edge cases) run on the current version, then on the changed one, with the same model, and the two are compared. It is close to *characterization testing* on legacy code: the current behaviour is pinned down before anything is touched.

**What is checked:** the same answers give the same level and the same floor; the POSTURE is reproduced word for word (the French one in French); every idea is credited to its author where the idea is presented: in the conversation, in the skill and in the documents of the research suite; the output documents (the Snapshot, the Waypoint and the ADR), on the other hand, can travel and end up in the team's repos as the record of its decisions: they hold a proposal drafted by the skill from the team's answers, which the team ratifies (the move, the levers and their why), **with no author names**, because an author's name there could read as that author endorsing a choice they never saw; the move and the levers fit the floor; the corpus vocabulary holds. When a run shows a defect, a short *corrective* line is added to the skill, then a targeted set of runs checks the fix, plus non-regression runs.

**What it is not:** an automated harness. The runs are launched and compared by hand (helped by a small script for the measurable criteria), and a person also runs real sessions, because the runs read the text but don't see the screen.

**Example, version 1.6.0:** the skill was split into a core and files read on demand (*progressive disclosure*), with nothing added and nothing rewritten. Measured on 29 prompts, 3 runs each, before and after: about **-42% in cost** (down to about -77% on short questions), with the same levels, floors and POSTURE. One defect was caught along the way (the model searched the files instead of reading them, and lost part of an explanation); one corrective line fixed it.

## Requirements

Claude with skills support (e.g. Claude Code). No other dependencies.

## Using this under the license

See [`LICENSE`](LICENSE) (full legal code) and [`NOTICE`](NOTICE) (copyright and credits). This is a documentation / prompt artifact (a Claude skill written in Markdown), not executable software.

This work is released under **CC BY-NC-SA 4.0**. In plain terms:

- **BY (attribution)** - credit the author (Nicolas Rosado) whenever you share, publish, or redistribute it (or an adaptation). Purely private use publishes nothing, so there's nothing to attribute then.
- **NC (non-commercial)** - no use "primarily directed toward commercial advantage or monetary compensation." NC is about the **use, not the user**: no selling it, paywalling it, or bundling it into a paid product, but a **company using it internally, for its own team, is completely fine** (NC is not "no businesses").
- **SA (share-alike)** - if you *modify or adapt* the tool, the adapted part must stay under the same CC BY-NC-SA license (so the spirit keeps travelling).

**The real question is not "standalone or wired into an agent?" It's "for your own team, or for paying clients?"**

**Using it - for whom:**

| Use case | Under the free license? |
|---|---|
| Your own team, internal use | ✅ Yes |
| A local read to inform your own view, even for a team you consult (nothing shipped out) | ✅ Yes - a permission the author grants |
| A client deliverable, a paid product / service, or reselling it | ❌ Commercial - not allowed under the free license; you need the author's permission first |
| Sharing or publishing something based on it | ✅ Yes, with attribution |

**Running, distributing or modifying the skill:**

| Use case | Under the free license? |
|---|---|
| Run it **standalone** (installed, invoked directly) | ✅ Yes |
| Run it **via your own agent, unmodified** (a *combination*) | ✅ Yes, whatever your agent's own license: invoking isn't merging, so no license-compatibility question arises here (that only comes up if you *bundle/ship* it or *adapt* it). Your agent code stays under your terms; the skill keeps its CC BY-NC-SA license |
| **Bundle a copy** into your own agent / product to ship to others (*aggregation*) | ✅ if non-commercial **and** you credit the author (the copy stays CC BY-NC-SA); ❌ in a paid product / service → ask the author |
| Bundle it into an **existing agent under another license** | Coexists fine (*aggregation*, side by side): ✅ if non-commercial and that license can host an NC component; ❌ if the agent is paid, or its license can't host NC → ask the author |
| **Modify / translate / adapt** the skill (an *adaptation*) | ✅ Yes - but the adapted part stays under CC BY-NC-SA (*share-alike*); you can't merge it into another license or relicense it |

**A few principles behind the tables:**
- **Outputs, not intentions.** The client line turns on what actually gets *shipped*, not on what you mean to do: free as long as nothing that comes out of it is delivered to a client, sold, or built into a paid offering. It holds for the skill's own output too (the **Team Maturity Snapshot**, its Waypoint and proposed ADR): keep it for your own or your team's reading; hand it to a client as a paid deliverable or sell it, and it's commercial. Concretely: ✅ you run it and read the result to shape your own thinking → fine; ❌ a report built from it goes into a paid client deliverable → commercial; ❌ it's embedded in a paid product or service → commercial.
- **Coexist ≠ merge.** Placing the skill unmodified beside your own code lets the two licenses coexist: your code stays yours, the skill stays CC BY-NC-SA. What you can't do is *merge* it into another license or relicense it; CC BY-NC-SA also can't live inside something that must stay commercially usable. Only *adapting* triggers share-alike; merely invoking or bundling it unmodified does not, though attribution (BY) and non-commercial (NC) still apply in those cases.
- **One constant across every case:** the skill copy always stays CC BY-NC-SA, attribution applies whenever you distribute, and NC gates **anything commercial** (a paid product or service, a client deliverable, **marketing or promotional use, or a site that earns ad revenue**): you need the author's permission.
- **Cited authors keep their rights.** The license covers Nicolas Rosado's original text only. The thinkers and practitioners quoted or built upon (Simon, Edmondson, Clark, Team Topologies / Skelton & Pais, Stepanović, Storey, Westrum, and the named speakers) keep their own rights, reproduced under the right of quotation. You can't relicense them, and you can't re-attribute their ideas or words to yourself; credit stays with them.
- **The local-read permission** is granted by the author as the rights holder, on top of the license; the CC BY-NC-SA license itself is unchanged (not a modified or custom license).

For a commercial or client use case: it isn't granted by default; ask the author's permission first (it may or may not be granted). The aim of this work is to help teams, not to sell.
