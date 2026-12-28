---
name: decision-triage
description: >
  Sort a decision into one of nine kinds before deciding, so it gets the right
  method instead of a scoring matrix by default. Run this FIRST whenever
  someone faces a choice and asks what to do: "should I", "which should I
  pick", "help me decide", "what are my options", "is this a good idea", "do I
  take this offer", a job offer, apartment, vendor, purchase, negotiation,
  emergency or ethics call. It runs before any research or decision-matrix and
  tells you whether to use them at all. Not for factual lookups, for decisions
  already made, or for scoring, ranking or screening people, such as job
  candidates or applicants.
---

# Decision triage

Different decisions need different methods. A scoring matrix is right for comparing laptops and wrong for an evacuation, a negotiation, a stream of apartment listings or an option that crosses an ethical line. This skill decides which kind of decision it is, then runs that kind's method, so heavy research goes only where it pays.

Tell the user in one line that you are using this skill and why.

If the decision turns on what a disputed term means ("is this vendor really an agent platform", "is this a services business"), define the term first with `reflective-analysis`, then triage.

## Step 1. Write down the decision

In a few lines, set out the facts as they stood *before* deciding, in the user's words: the decision, the known options, what happens if it goes wrong, the cost to undo it, whether it recurs, the deadline, what is unknown, who is affected, who must agree, and any existing policy. An obvious inference is fine if you mark it ("Likely: a year of lower pay"); don't invent specifics. Where a fact is truly unknown, say "Unknown".

If one missing fact would obviously change the route (whether the clock is running, whether the options can be seen side by side, whether the other side can bargain), ask that one question before you route. Otherwise route with what you have.

## Step 2. Route it

Answer each question below from the facts, in order, and stop at the first yes (GUARD and WIDEN continue as described). If a question is too close to call, work out the route both ways: if both readings lead to the same route, use it; if not, take the more careful route and say what would change it.

Report the route in one line: the path and the question that fired. Example: "WIDEN → PROBE: only one option on the table (Q7), and it's hard to undo with a cheap test available (Q8)."

### The triage, in order: the first yes wins

1. **GUARD.** Would any option breach a legal, safety, fiduciary or moral line that can't be traded for money or convenience? Strike those options and continue with the rest. If only one is left, that's the answer. A risk you are weighing (every evacuation road carries some danger) is not a line; a line is something you would refuse whatever the payoff. Exposing a client's confidential files to someone who doesn't need them is a line, not a risk to weigh.
2. **RAPID.** Does waiting cost more than analysis could gain (minutes to hours)?
3. **TREE.** Does the commitment come in known stages with go/no-go gates?
4. **STREAM.** Do options arrive one at a time, so each must be taken or passed before the rest can be seen?
5. **GAME.** Does a self-interested counterpart's response decide the outcome, *and* can their answer move with what you do or offer? A counterpart whose yes or no is fixed policy is a lookup (Q8), not a game.
6. **RULE.** Has this exact decision, with the same options and criteria, come up before, or does a standing rule cover it? A recurring occasion where the choice itself changes each time doesn't count: dinner recurs, but where to eat is a fresh choice. Only at minor-to-moderate stakes, except that a standing safety or fraud rule applies at any stakes.
7. **WIDEN.** Is only one real option on the table, or X vs. doing nothing? Skip this if the harm is minor and the choice is cheap to undo. If yes, generate options, then continue at Q8.
8. **PROBE.** Is it hard to undo, and could affordable evidence change the winner? If it's hard to undo but can't be tested, PROBE still applies (compare across 3–5 scenarios).
   Also PROBE if **no one can know cause and effect here in advance**: only trying it will show what works, and a small, safe-to-fail trial exists (a new team process, a first AI workflow in a team that hasn't used one, how staff will take a change). This is Cynefin's "complex" domain, where analysis can't settle the choice. Skip this door if the harm is minor and the choice is cheap to undo. It does not apply when the uncertainty is a fact someone could look up or measure: that is the first PROBE door, or SCAN.
9. Otherwise **SCAN**.

## Step 3. Run the method

| Route | Method | Research? |
|---|---|---|
| **GUARD** | Veto, don't weigh. Strike the breaching options and never put the protected value in a score. If two protected values conflict, set out what each requires and hand the call to the user. | None |
| **RAPID** | If the user knows this kind of situation well, take the first workable option and run it forward in your head for a fatal flaw. If not, take the safest action that buys time. Answer in a few lines. | None |
| **TREE** | Draw the stages and gates, estimate rough odds at each where you can, and work backward from the end. Commit to stage 1 only, and write down the condition for going on or stopping at gate 1. | Only to estimate a gate's odds |
| **STREAM** | Set a good-enough bar from what's known about the market, take the first option that clears it, and lower the bar if the search drags on. If nothing is known about how good options run, look at the first ~37% without committing, then take the next one that beats them all (not valid if you can go back to a passed option). | A quick look at typical quality, if needed |
| **GAME** | Play their side. Map the counterpart's goals and fallback options, role-play two rounds of moves and counter-moves, and look for similar past conflicts. Choose the move that still works against their best response. | Their likely fallback options, if needed |
| **RULE** | Apply the standing rule, or write a 2–4 cue checklist in priority order, each with a stop-and-decide exit. Ask the user to log cases where it misfires. | None |
| **WIDEN** | Ask "If none of these options were allowed, what else would meet the goal?" Get to 3 or more real options (a quick search helps), then go back to Q8 with them. If one new option is a negotiation, run it with GAME's method inside the chosen route. | Quick search for missing options |
| **PROBE** | Name the one assumption that would sink the choice. Set a pass/fail bar in advance, then test it with the cheapest thing that answers it. A private fact (a startup's runway, a landlord's flexibility) needs a call, a document or a trial. `research-toolkit:research` in Deep mode is for public facts such as market rates and base rates. Then re-triage with the result. If it can't be tested, pick the option that holds up across 3–5 scenarios. If it came in by the cause-and-effect door, run two or three small trials at once instead of one test, and set in advance what result means scale it up and what means stop. | Deep, on the sinking assumption only |
| **SCAN** | Screen, then score. Scale it to the stakes (below). | Depends on stakes |

**Scale SCAN to the stakes.** Getting this wrong is the commonest failure: picking a dinner spot shouldn't trigger a research sweep.

- *Minor stakes, cheap to undo, options already known:* compare in a few lines on the one or two criteria that matter, and pick. No tools.
- *Real stakes, or options not yet known:* use `research-toolkit:research` (Sweep, then the scored Cut), then `decision-matrix` (never to score people). With 6+ options, first cut those that miss a must-have. If one criterion dominates, pick on it alone.
- *High stakes:* add a pre-mortem and kill criteria before committing (`devils-advocate`).

## Known gaps

- GUARD can't check an unverified claim (for example, a rumor that a vendor underpays its workers). Say the claim is unverified and treat checking it as a PROBE.
- WIDEN counts the options as they stood before GUARD struck any.
- TREE assumes rough odds at each gate, which personal projects rarely have. Use ranges or plain "likely / unlikely".
- STREAM and GAME end the path, so a cheap check (reading a lease, getting an independent estimate) can get skipped. Do the check inside the method when it's cheap.
- The cause-and-effect door in Q8 comes from Cynefin. No controlled test shows that sorting situations this way improves decisions.
- PROBE's "hard to undo" bar can block a cheap test on a moderately reversible choice. If a test costs minutes and could flip the answer, run it anyway and say so. PROBE was the least reliable category in the author's own tests, so double-check a route that turns on it.

If research-toolkit isn't installed, do the research steps by hand with web search and say so.
