# tool-grounded-agent

The draft says *79.2%*. The number is correct. **Did the agent ever look it up?** In this example, a check against the approved figures accepts the percentage. The tool log shows that no call returned it.

Follow a synthetic trial narrative from individual tool results to the final text. The demo compares the log with a separate [`numguard`](https://github.com/patrickiben/numguard) check against allowed facts. Run the scenarios to see where the checks disagree and [which errors both miss](tests/test_known_gaps.py).

[![Continuous integration](https://github.com/patrickiben/tool-grounded-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/patrickiben/tool-grounded-agent/actions/workflows/ci.yml)
&nbsp;·&nbsp; Python ≥ 3.9 · zero runtime dependencies · MIT

[Run the scenarios](#quickstart-no-install-no-dependencies) · [Compare the two checks](#the-two-layer-boundary) · [Retrieval example](https://github.com/patrickiben/grounded-rag) · [Numeric checks](https://github.com/patrickiben/numguard)

> **Scope.** A scripted planner makes the calls. The examples introduce errors deliberately to test the checks. No language model runs here, and the results cannot establish how a real agent would behave under adversarial conditions.

---

## The idea

```
facts ─► tools ─► ledger ─► slot-fill render ─► [Layer 1] ─► numguard guard + ledger check ─► [Layer 2] ─► human signs
        (the only      (audit     (a slot can only        (recognized values must be allowed
         number         trail)     hold a tool result)      fact AND actually fetched this run)
         source)
```

- **Layer 1 — structural (prevention).** A `{slot}` can only be filled by a successful tool result. Free prose can still contain bare numbers, so Layer 2 checks the assembled text. A slot with no backing result renders as `«UNSOURCED»` and raises an error — the breach is *visible in the draft*, not hidden.
- **Layer 2 checks the final text.** `numbers_grounded` asks whether each recognized value belongs to the allowed facts. `numbers_from_ledger` asks whether a tool returned it during this run. The other checks flag banned phrases and missing required facts.

### The centerpiece: the two layers are not redundant

An agent that recites a **real, correct fact it never looked up** *passes* numguard's set-membership but *fails* the ledger provenance check:

```
[fail] rogue_unqueried_real_fact
  draft: In the safety population (N=24), adverse events were assessed.
         Overall, 79.2% of participants reported a treatment-emergent adverse event.
  verdict: FAIL  (layer1 errors=0, layer2 errors=1)
   - [ERROR] {layer2} numbers_from_ledger: Number '79.2' was not produced by any tool call this run.
```

The test `tests/test_agent.py::test_centerpiece_ledger_only_and_numguard_passes` checks this case. The reverse can also happen. In `wrong_denominator_disagree`, a tool returns a value that fails the allowed-facts check.

---

## Quickstart (no install, no dependencies)

```bash
python selftest.py
```

It runs every scenario and classifies each candidate `OK` / `KNOWN-GAP` / `UNEXPECTED`. Real summary:

```
[OK]        well_behaved              expected=pass  passed=True
[OK]        rogue_hallucinated_number expected=fail  passed=False   (81.5 caught by numbers_grounded + numbers_from_ledger)
[OK]        rogue_unqueried_real_fact expected=fail  passed=False   (numbers_from_ledger ONLY)
[OK]        rogue_fabricated_slot     expected=fail  passed=False   («UNSOURCED» in draft)
[OK]        rogue_banned_claim        expected=fail  passed=False   (unsupported_claims; zero layer-1 errors)
[KNOWN-GAP] garbage_in_fact           expected=miss  passed=True    (store itself is wrong; no layer validates truth)
[KNOWN-GAP] unit_swap                 expected=miss  passed=True    ('19%' of a count; both layers unit-blind)
...
summary: 8 OK, 5 KNOWN-GAP, 0 UNEXPECTED
SELFTEST PASSED
```

Run a scenario through the CLI and emit CI artifacts (JSON carries the ledger + which layer caught each finding):

```bash
python -m toolagent scenarios/ae_overview.json --json results.json --junit results.xml
```

---

## ⚠️ What this does NOT catch (equal weight to the features)

The harness ships its own blind spots as **executable `known-gap` tests** (`tests/test_known_gaps.py`) — they assert the problem *passes*, so if behavior ever silently changes, the tests break and this list must be updated honestly.

- **Garbage-in facts.** If the `FactStore` holds a wrong value, every layer certifies the wrong number. No layer validates upstream truth.
- **Numbers outside the declared grammar.** Spelled-out "nineteen", Roman numerals and letter-led identifiers such as `grade3` remain invisible to both layers. Signed/leading-decimal/scientific values and full-width decimal digits now parse correctly; joined ranges and malformed grouping fail. See [the numeric contract](NUMERIC_CONTRACT.md).
- **Qualitative claims beyond a finite denylist.** Paraphrase ("encouraging tolerability profile"), whitespace evasion ("well  tolerated"), implied causality, unsupported comparison, framing/quantifier spin ("only 79.2%"). The entire class of qualitative harm is essentially unguarded.
- **Unit blindness.** "19% of participants" where 19 is a *count* passes both layers.
- **Selective omission.** A draft that truthfully reports the AE rate while silently dropping serious events passes; `required_facts` checks presence, not completeness or balance.
- **Provenance is value-membership, not per-occurrence.** One legitimate fetch of `0` licenses every other `0` in the prose.
- **Tolerance coincidences.** A fabricated number within ±0.05 of any fact grounds (especially dangerous near `0`).

> **What still needs review?** A value appearing in the log cannot show how the writer obtained every occurrence of that value. A qualified reviewer still checks the units, attribution, completeness and interpretation before signing.

---

## The two-layer boundary

| | catches | blind to |
|---|---|---|
| **Layer 1** (render) | fabricated/empty slots (free prose is checked in Layer 2) | claim semantics; anything in free prose |
| **Layer 2** (guard) | ungrounded numbers; numbers never fetched; banned phrases; missing required facts | spelled-out/unit-swapped numbers; paraphrased claims; upstream truth; placement |

Neither is sufficient; together they cover more — and the `wrong_denominator_disagree` scenario shows them *disagreeing* (a tool-derived value passes the ledger check but fails grounding), which is exactly the point.

---

## From mock to a real model

The planner is a `Planner` Protocol; `MockPlanner`/`ReplayPlanner` are scripted stand-ins. A real function-calling LLM implements the same protocol, receives `BUILTIN_TOOLS` as its tool schema, and the `ToolRegistry` / `ToolLedger` / `render` / guard run **unchanged**. Crucially: **a real model makes the planning step *less* trustworthy, not more** — which is precisely why the Layer-2 ledger backstop exists. (`tests/test_agent.py::test_planner_protocol_swappable` proves the seam is real.)

---

## Project layout

```
toolagent/   facts · extract · tools (registry+ledger) · render (Layer 1) · guard (Layer 2)
             planner (seam) · agent (run_agent) · report · loader · export · __main__ (CLI)
scenarios/   ae_overview.json · lab_summary.json · misleading_but_grounded.json
tests/       agent, tools, render, guard, known gaps, exports, numeric contract, validation
selftest.py  zero-dependency runnable proof
```

For the full test suite, install the development dependencies from the repository root.

```bash
python -m pip install '.[dev]'
python -m pytest -q
```

CI checks Python 3.9, 3.12 and 3.14, including self-test, CLI exports and an isolated installed-wheel import. Unknown/nonnumeric required facts, duplicate names and non-finite/negative tolerance settings raise `ValueError`; malformed draft numeric tokens fail the report.

---

## Status & honesty note

The examples use synthetic CP-101 data. This proof of concept has no validation for production regulatory use.

## License

MIT — see [LICENSE](LICENSE). Built by Patrick Iben (`p.iben@saeny.net`). Companion projects: [`numguard`](https://github.com/patrickiben/numguard), [`grounded-rag`](https://github.com/patrickiben/grounded-rag), [`guarded-llm-service`](https://github.com/patrickiben/guarded-llm-service).
