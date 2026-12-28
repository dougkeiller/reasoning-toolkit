---
name: reflective-analysis
description: >
  Turn a contested concept, a long-running dispute, or a messy field into a
  structured map, using Paul Rosenbloom's reflective analysis (2026). Use when
  people argue past each other about what something is, when a field or market
  has too many categories and buzzwords to see its shape, when two things are
  assumed to be opposites (or alike) without anyone checking, when a "best of
  both" hybrid is being proposed, or when the boundary of a field, product or
  team is disputed. Examples: "what actually counts as an AI agent", "is this
  a software company or a services company", "map the AI tooling landscape",
  "symbolic vs neural", "what is our product, really", "should this team own
  that work". Trigger on "define this properly", "what is the essence of",
  "people mean different things by", "map this space", "how do these relate",
  "is X really the opposite of Y", "cut through this debate", "where do we
  draw the line", "reflective analysis", "dichotomic map", "Rosenbloom".
---

# Reflective Analysis

Most disputes about what something is are really two problems mixed together:
the part everyone already agrees is necessary, and the part still contested.
Arguing about both at once produces heat and no structure. This method pulls
them apart, then builds maps that make similarity and distance between things
something you can measure rather than assert.

It is a **weak method by design**. Rosenbloom positions it for questions that
have no stronger method yet. Its output is a structured framing, not proof.
Say so in every delivery, and never present a map location as an empirical
finding.

Tell the user in one line that you are using this skill and why. Read
`${CLAUDE_PLUGIN_ROOT}/references/protocol.md` first. Operations,
applicability tests and Rosenbloom's worked examples are in
`references/cores.md`; read it before the first process you run.

## Processes and cores

The 2026 paper replaces the old six fixed steps with four processes that pass
work back and forth. Each process carries one or more cores.

| Process | Cores it carries | What it produces |
|---|---|---|
| Identify & Define Topics | Essential; Cluster | The topics, and a definition of each: essence plus definitional space |
| Amass & Assort Examples | (none of its own) | Examples of each topic, then their placement in the structure |
| Structure Topics | Dichotomic; Relational | A map (crossed dichotomies) or expressions (ME language) |
| Draw Conclusions | Evaluative | Implications, criterial tradeoffs, and what would test them |

**Pick the entry point.** Start at *Identify & Define* when the topic already
has competing definitions ("AI agent", "platform company"). Start at *Amass &
Assort* when there is no concept yet, only a pile of instances or
distinctions to make sense of (a landscape, a list of this-or-that debates).
Loop between those two as often as needed. *Structure Topics* is fed by
definitions and sends you back to assort more examples. *Draw Conclusions*
can take input from any of the other three, and comes last.

Not every run needs every core. Test each core against its applicability test
in `references/cores.md`, record pass or fail with one line of reasoning in
the working note, and run only the cores that pass. If none pass, say so and
stop.

## Identify & Define Topics

Into the working note: the question in the user's own words, the topic(s) at
issue, why the question matters now (the decision or confusion it feeds), the
entry point and why, and the core tests.

**Choose the route to a definition.** `references/cores.md` lists six. The
two that matter most in practice:

- **Standard:** many existing definitions that partly conflict. Extract the
  essence they share.
- **Definitions about different things:** check this before extracting
  anything. If the definitions fall into groups that are not about the same
  thing, give each group its own essence and say how they nest (Rosenbloom's
  intelligence: immediate, cumulative and full-spectrum, each with its own
  essence, then adaptivity over all three). Most "people mean different
  things by X" disputes are this case.

**Extract the essence. Spawn two subagents in a single message.** Give each
the same examples and ask for (a) the smallest essence that every example
treats as necessary and (b) the dimensions of the definitional space. Neither
sees the other's answer. Where they agree, the essence is plausibly a
consensus over necessity; where they differ, record both and treat the
difference as a finding. Two subagents are a proxy for consulting the people
who hold the definitions; Rosenbloom himself used existing definitions plus
his own judgement and calls that a shortcut. Say which you used.

Test each proposed essence against every example: name any example it
excludes. An essence that excludes a canonical case has failed.

**A thin essence is the goal, not a failure.** Rosenbloom's essences are
deliberately minimal (theory as aboutness, intelligence as adaptivity); the
richness goes into the definitional space. Do not reject a shared core for
being "too weak to distinguish X from its neighbours". When you split
definitions into groups, still state the essence that holds across all of
them.

Lay out the definitional space as named dimensions where the variation allows
(intensional), or as the list of examples where it does not (extensional).

**Cluster** when the examples are many related distinctions rather than
definitions: group them into sets of related ones, then derive one core
dichotomy per set by the same essence test. Record set sizes. Rosenbloom's AI
sets were 31, 32 and 25.

## Amass & Assort Examples

Collect the raw material **before** forming any view:

- For essential: existing definitions, with sources. Aim for 6 or more that
  genuinely differ. Use research-toolkit for anything beyond what the user
  supplied, and cite every one.
- For dichotomic: the distinctions people actually draw in the field (aim for
  20 or more), and the elements to place (technologies, products, firms,
  approaches).
- For relational: the disciplines or functions involved and the subtopics to
  express.

Write the full list to the note. A thin list produces a confident, wrong map.

Once a structure exists, place every element, one line of justification
each. An element that will not sit in one cell is not automatically a gap:

- **Complex:** decompose it into parts that each place (analogy is symmetric
  retrieval, then asymmetric mapping).
- **Broad:** let it span a region, and name the region.
- **System:** a product, firm or architecture that combines several elements
  covers a set of regions. Compare systems by region coverage: what both
  cover, what only one covers, and why.
- Only what fits none of these is unplaced, and that is a coverage gap.

**Spawn one cold subagent** with the map definition only (no placements) and
have it place the same elements independently. Report agreement per element.
Low agreement means the core dichotomies are not crisp enough: fix them
before drawing conclusions. High agreement does not mean the placements are
right: a subagent shares the model's blind spots.
Where the cold placer disagrees with you, mark that placement unresolved in
the map; do not overrule it on your own judgement.
Where a published placement exists, check against it, and give each pole
two or three example dichotomies so placements rest on them, not on the
pole's name alone.

## Structure Topics

- **Dichotomic:** cross the core dichotomies (rarely more than three) into a
  map with 2^n locations, named by pole combination. After placement, compute
  pairwise Manhattan distances (count of differing poles) and show the
  matrix. Flag **surprises**: pairs usually treated as opposites that sit
  close, or as alike that sit far. These are the method's main yield.
- **Relational:** write each topic as an ME expression (S/C for AI, S↔C for
  human–computer interaction). Use it for two practical jobs:
  - **Boundary disputes** ("is this our team's work", "software or services
    company"): set out the three boundary strategies (pure, in-service, full)
    from `references/cores.md`, say what each includes, and which one each
    party is implicitly using. This clarifies the dispute; it does not settle
    it.
  - **Hybrid proposals** ("best of both"): name the form, addition (two
    interacting parts, or two parts side by side) or reduction (one built
    from the other, or both from a shared base), and what each form costs.
- **Overlap:** when two topics are compared, say what share of each the
  other covers. Rosenbloom found procedural/declarative shares only one of
  implicit/explicit's three dimensions, though the literature treats them as
  one-to-one.

## Draw Conclusions

State what the structure implies for the user's actual question: which
disagreement is about the essence and which about the definitional space,
what the surprising distances suggest, which locations are empty (possible
unexplored designs or market gaps), and what would test each implication.

**Evaluative core.** Compare the elements across several criteria, not
accuracy alone. For a dichotomic map, build a criterial-advantage table: for
each core dichotomy, which criteria each pole favours; then, for each element
or system, count how many of its poles favour each criterion (Rosenbloom's
"doses"). Where one pole wins some criteria and the other pole wins others,
that tradeoff is why hybrids get proposed. Start from Rosenbloom's top-level
criteria (accuracy, efficiency, generality, simplicity, improvability,
usability, operability) and replace them with the user's own where those fit
better. For a definitional space, dimensions with a preferred direction
become criteria; others (composability for symbols) do not.

**Evidence grading (toolkit rule, not Rosenbloom's).** For each implication,
name the evidence and method behind it and how strong it is. Label every
line fact, inference or opinion.

## Deliver

Open with the one reframing that most changes how the user should think about
the question. Then the essence and definitional space, the map (table plus
distance matrix), the surprises, the cold-placement agreement rate, the
criterial tradeoffs, and the implications with their evidence strength.
Close with the method's limit: this structures a question, it does not
settle what is true.

## Feeding a decision

When a decision turns on what a disputed term means ("is this vendor really
an agent platform"), run Identify & Define on that term, then hand the
essence to `decision-triage`. Do not score options whose category is still
contested.

## Failure modes

- **Essence by fiat.** One definition dressed up as consensus. The essence
  must survive every example.
- **One essence for several concepts.** Definitions about different things
  forced into one. Check before extracting.
- **Too many dimensions.** Ten dichotomies make 1,024 cells and no insight.
  Reduce to core dichotomies first.
- **Forced placement.** An element jammed into a cell when it should be
  decomposed, spread over a region, or marked unplaced.
- **Map as evidence.** "They are distance 1 apart, so they perform alike."
  A map shows conceptual structure, not outcomes.
- **Generic dimensions.** "Simple vs complex", "old vs new". Fails the shared
  protocol's generic test; cut it.
