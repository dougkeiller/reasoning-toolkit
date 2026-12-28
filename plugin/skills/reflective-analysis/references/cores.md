# Reflective analysis: cores, applicability tests and worked examples

Main source: Paul S. Rosenbloom, "From Scientific Controversies to Structured
Understandings: Reflective Analysis in Artificial Intelligence, Cognitive
Science, and Computing", *MetaScientia*, 2026-11-27 (arXiv 2611.38269;
DOI 10.68469/yy18s655). Read in full for this file on 2026-12-16.

Earlier work it builds on (not read in full here): *On Minds: Reflections of
a Cognitive Architect* (MIT Press, 2026, in press), which introduced the
six-step reflective method; *On Computing: The Fourth Great Scientific
Domain* (MIT Press, 2012), which introduced relational analysis; "Defining
and Explorting [sic] the Intelligence Space" (arXiv 2306.06499); "Rethinking
the Physical Symbol Systems Hypothesis" (AGI 2023, arXiv 2306.13150); "A
Qualitative Comparative Evaluation of Cognitive and Generative Theories"
(arXiv 2510.03453).

All material here is paraphrased. Check the paper before quoting anything as
Rosenbloom's words.

## Four kinds of controversy, four cores

| Controversy about | Core |
|---|---|
| The meaning of a concept | Essential |
| The types of elements theories, models or systems are built from | Dichotomic |
| How to evaluate theories, models or systems | Evaluative |
| Where a discipline stands among other disciplines | Relational |

The original work had three forms of analysis (essential, dichotomic,
relational); evaluation was embedded in the first two. The 2026 paper
separates evaluative analysis as its own core, and names cluster analysis as
the fifth: conventional, and previously buried inside dichotomic analysis. The paper leaves room for more (it floats one for
structuring overlapping topics, Section 7).

Five kinds of structure the cores produce, from least to most structured:
sets (extensional definitions), hierarchies (part-of), necessary features
(essences), maps (dimensions and distances) and languages (ME, CA).

## From six steps to four processes

The 2026 book's reflective method had six steps: identify topics; amass
examples; identify essences; identify structures; assort examples across
structures; derive implications. The 2026 paper recasts these as four
processes linked by information flow, with no fixed order:

| Process | Old steps | Cores |
|---|---|---|
| Identify & Define Topics | 1, 3 | Essential, Cluster |
| Amass & Assort Examples | 2, 5 | — |
| Structure Topics | 4 | Dichotomic, Relational |
| Draw Conclusions | 6 | Evaluative |

Entry is at Identify & Define (existing concepts such as symbols,
intelligence, theory) or at Amass & Assort (no concept yet, as when finding
core dichotomies). Those two loop freely. Structure Topics is fed by Identify
& Define and feeds back to Amass & Assort. Draw Conclusions can be fed by any
of the other three and ends the run.

"Identify essences" became "define topics", which opens the door to ways of
defining topics other than essences.

## Essential core

- **Operation:** an essence that is a consensus over necessity (the skeleton),
  plus a definitional space covering the range still contested (the flesh).
  It resembles a neoclassical concept definition. The aim is a useful
  definition of a contested concept, not a theory of human concepts.
- **Consensus caveat:** Rosenbloom took a shortcut, existing definitions plus
  his own judgement, and says formal consultation (as used for the Common
  Model of Cognition) would be better long term.
- **Six routes to an essential definition:**
  1. *Standard:* many partly incompatible definitions share an essence
     (theory as aboutness; intelligence as adaptivity). Inductive, from
     definitions.
  2. *Definitions about different things:* the definitions are not all about
     the same concept. Intelligence split into immediate (essence:
     rationality), cumulative (immediate plus lifelong improvement) and
     full-spectrum (cumulative plus a list of capabilities), each nesting
     the one below; adaptivity proposed as the overall essence.
  3. *Implicit concept, never defined:* great scientific domains. Essence:
     understanding and shaping the interactions among a coherent,
     distinctive and extensive body of structures and processes.
     Methodological pluralism (prefer the applicable method that reaches the
     highest veracity) sits in its definitional space.
  4. *No concept yet:* core dichotomies, induced from instances (the 88
     dichotomies).
  5. *Map location:* a combination of poles defines a concept (asymmetric,
     uncontrolled, metadata technologies). Deductive.
  6. *Linguistic expression:* an ME expression defines a concept (S/C is
     AI). Deductive.
- **Definitional space:** extensional (just the examples) or intensional
  (dimensions of variation beyond the essence). For symbols the dimensions
  are composition, designation, interpretation and hybrid (quantitative
  metadata); that space covers both classical symbol systems and neural
  networks, which yields the Hybrid Symbol Systems Hypothesis.
- **Applicable when:** necessary conditions sit at the heart of the concept
  and can be extracted from prior definitions, instances, map locations or
  expressions. An extensional space needs examples that vary beyond the
  essence; an intensional one needs that variation to form dimensions.
- **Rosenbloom's essences (golden set):**
  - computing → transformation of information
  - architecture → fixity (the fixed structures and processes that support
    variable content)
  - computational symbol → atom or placeholder
  - intelligence → adaptivity (three nested levels, as above)
  - theory → aboutness

## Cluster core

- **Operation:** group many related items (dichotomies, definitions) into a
  small number of sets, each then treated as the extensional definition of a
  concept whose essence is derived by the essential core. Conventional
  conceptual clustering (Michalski 1980).
- **Applicable when (toolkit's test; the paper gives none):** the items are
  numerous and visibly related, so that a few sets cover most of them.

## Dichotomic core

- **Operation:** cross core dichotomies into an n-dimensional map and place
  elements. Distance is Manhattan (the number of differing poles). The core
  defines the map; populating it is Amass & Assort's job.
- **Placement kinds:** most elements sit at one location. Complex ones
  decompose (analogy: symmetric retrieval, then asymmetric mapping). Broad
  ones span a region without decomposing (Sigma's factor graphs span the
  whole uncontrolled half). Systems cover sets of regions and are compared by
  coverage.
- **Trichotomies** and higher are allowed, but only dichotomies have been
  needed so far.
- **Applicable when:** core dichotomies can be found, and they cover enough
  of the field to be useful. Full coverage is not required.
- **Rosenbloom's AI/cognitive-science example (golden set):** 88 dichotomies
  in three sets, each reduced to a core:
  - (a)symmetric: 31, e.g. procedural vs declarative memory,
    heteroassociative vs autoassociative memory, rules vs logic, policies vs
    planning, classification vs clustering, discriminative vs generative
    learning
  - (un)controlled: 32, e.g. System 1 vs System 2, backpropagation vs
    reinforcement learning
  - (meta)data: 25, e.g. utilities vs goals, neural networks vs rules
- **Placements (golden set):**
  | Technology | Location |
  |---|---|
  | Feedforward neural network | asymmetric, uncontrolled, metadata |
  | Planning | symmetric, controlled, data |
  | Soar parallel rules | asymmetric, uncontrolled, data |
  | Boltzmann machine | symmetric, uncontrolled, metadata |
  | Decision tree | asymmetric, controlled, data |
  | Monotonic logic | symmetric, uncontrolled, data |
  | Nonmonotonic numeric functions | asymmetric, controlled, metadata |
- **Distances (golden set):** feedforward NN ↔ planning = 3; Boltzmann ↔
  decision tree = 3; monotonic logic ↔ nonmonotonic numeric functions = 3;
  feedforward NN ↔ Soar rules = 1 (the surprise: rules sit nearer to neural
  networks than to planning).
- **Systems (golden set):** the Common Model of Cognition covers the
  asymmetric half plus the uncontrolled half. AlphaZero covers the
  controlled half plus asymmetric-uncontrolled-metadata. Shared: the
  asymmetric half (procedural memory plus sequential action with
  reinforcement learning). Each has a symmetric part, controlled in
  AlphaZero (tree search), uncontrolled in the Common Model (declarative
  memory).

## Relational core

- **Operation:** express topics in the Metascience Expression (ME) language.
  Disciplines: [P]hysical, [L]ife, [S]ocial and [C]omputing sciences, plus
  others such as [M]athematics, [H]umanities and Δ for any or all.
  Relations: implementation (/), which crosses levels and is the dual of
  reduction; interaction (↔ bidirectional, → or ← one-way), peerwise at one
  level. A third relation, embedding, was dropped as reducible: a prosthetic
  is L/(L↔P).
- **Expressions (golden set):**
  - life implemented by physical: L/P; social by life: S/L
  - computer hardware: C/P; AI: S/C
  - human–computer interaction: S↔C; computer vision: C←Δ; manipulation: C→Δ
  - neural nets producing intelligent behaviour: S/L/C
  - intelligent systems manipulating the world: (S/C)→P
  - hybrid symbolic–neural models: S/(C↔L/C)
  - intelligent robots acting in the world: (L/(S/C↔P))↔P
- **Maps:** fixing one focal discipline and one partner at a time gives a 2D
  map (partner × relation type), as for dyadic computing in *On Computing*.
  Two domain dimensions plus relation give a 3D map of dyadic science.
  Expressions with three or more parts (polyadic) need the language.
- **Hybridizing a dichotomy (poles A and B):** A+B says both exist in some
  relation. Addition: A↔B (two interacting modules) or {A, B} (side by side,
  unconnected). Reduction: A/B or B/A (one implemented by the other, as
  symbols on neural networks), or (A↔B)/C (both from a shared base, as
  neural and symbolic both from Sigma's factor graphs).
- **Drawing a field's boundary (three strategies):**
  1. *Pure:* only the monadic core (for computing, C: algorithms,
     programming languages). Pushes all interdisciplinary work elsewhere.
  2. *In-service:* the core plus work that serves it (C←Δ, C/Δ: computer
     vision, hardware). Can exclude surprising things (AI, S/C; manipulation,
     C→P).
  3. *Full:* anything with the field anywhere in its expression. Fields then
     overlap wherever expressions are shared. Rosenbloom favours this one,
     and says it clarifies rather than resolves the dispute.
- **Applicable when:** the topic has significant relationships with other
  disciplines, at any granularity.

## Evaluative core

- **Operation:** comparative evaluation of the elements of a space across a
  full array of relevant criteria, not accuracy alone. Scope can outrank
  accuracy (cognitive architectures); clarity can matter most (education).
- **In a definitional space:** stripped-out aspects with a preferred
  direction become criteria (accuracy, lawfulness for theories); others do
  not (composability, designation for symbols). Further criteria can be added
  (comprehensiveness, surprisingness).
- **In a dichotomic map:** several criteria bear on each dichotomy, and one
  pole may favour some while the other favours others. That tradeoff is the
  motive for spanning a dichotomy (procedural plus declarative memory;
  dual-process theories; neuro-symbolic hybrids). Crossing dichotomies gives
  a map of criterial advantages. Top-level criteria (list 5): accuracy,
  efficiency, generality, simplicity, improvability, usability, operability.
- **Criterial Advantage (CA) language:** a compact notation for the
  advantages of map regions. Letters for criteria and subcriteria,
  superscript "doses" for how many dimensions contribute (0 to 3 in a 3D
  map), subscripts for scope restrictions. Too heavy for most uses here; a
  table with dose counts carries the same comparison.
- **Theory criteria (arXiv 2510.03453):** a dependency graph rooted in
  acceptance, which rests on fidelity, lawfulness, usability and beauty
  (roughly semantics, syntax, pragmatics, aesthetics); comprehensiveness is a
  second root. Evaluate both the fixed architecture and the full system with
  its variable content: some criteria flip direction between the two.
- **Applicable when:** dimensions of a definitional space have preferred
  directions, or a map shows tradeoffs among criteria along its dimensions.
- **Not this core:** grading the strength of evidence behind a claim is the
  toolkit's own protocol rule, not Rosenbloom's evaluative core.

## Testing the skill

The paper lists only a handful of the 88 dichotomies, so the full clustering
test cannot be run from the paper. What can be run blind:

1. **Placement and distance:** give a fresh run the three core dichotomies
   and the seven technologies, with the placement and distance tables above
   removed. Compare its placements and its distance-3 and distance-1 pairs.
2. **Essences:** give a fresh run 6+ published definitions of theory or of
   intelligence, with the essences removed, and see whether it reaches
   aboutness, or splits intelligence into levels before reaching adaptivity.
3. **Boundary strategies:** give it "which subfields belong in a computer
   science department" and check it produces pure, in-service and full, with
   AI falling outside in-service.
4. **A business case** with no golden answer, judged on whether the output
   separates essence from definitional space and avoids generic dimensions.

Report what passed.
