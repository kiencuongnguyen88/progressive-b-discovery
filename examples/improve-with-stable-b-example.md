# Improve a working version while keeping Current B

This is an illustrative example, not evidence of the effectiveness of the method.

## 1. Current B and the Full Baseline

A markdown-first note tool preserves the user's intent and supports compact and full modes with agreed behavior. The Human opens bounded work to reduce duplicated formatting logic without changing that target or its output contract.

The Full Baseline is the last selected and accepted whole-product version. Keep its recoverable source revision, module composition, relevant dependencies, configuration, compatible state where needed, accepted scope, evidence, and known debt. It is not a claim that the product is complete or free of defects. If no accepted full version exists, designate a recoverable provisional comparison point without implying acceptance.

## 2. Agent Box: bounded module improvement

- **Fixed Boundaries:** Keep Current B, the module's input/output contract, protected behavior, scope, acceptance conditions, permissions, and budget explicit.
- **Allowed Freedom:** Vary the formatter implementation, refactor or rebuild it internally, and compare alternatives within the allowed trials.
- Choose a cohesive module and supply sufficient context, including affected consumers and dependencies. Do not split solely to fit a token limit.
- If comparison is worth the effort, create isolated candidates X and Y from the same baseline. The Current Version remains an option.

## 3. Compare evidence before choosing

Declare the acceptance conditions before building. Preserve both modes and user intent, pass the module contract and affected integration/regression tests, and demonstrate a meaningful improvement against the Full Baseline. Use independent evidence (for example, tests kept separate from the implementation agent) when risk warrants it. Use comparable conditions when comparing methods.

Illustrative outcomes:

| Version | Evidence | Decision input |
|---|---|---|
| Full Baseline | Known behavior and known debt | Comparison and recovery point |
| X | Less duplication in isolation, but breaks the full-mode consumer | Not eligible |
| Y | Preserves the contract and affected product behavior; reduces duplication | Eligible to propose |

A module pass is not product acceptance. Compare the resulting whole-product composition against the Full Baseline, including real-use evidence where relevant. Reuse still-valid evidence for unaffected parts. A safety or mandatory contract failure prevents adoption. Among otherwise comparable outcomes, consider complexity and Human burden as inputs to the decision. No justified improvement or no eligible candidate means keep the baseline.

## 4. Adopt only after the applicable acceptance decision

Fresh-read the current baseline and material dependencies. If the baseline changed or a candidate has a different parent, reconcile and compare against the actual current baseline; retest the affected composition. A combination of candidates is a new candidate and needs its own evidence.

A candidate does not gain authority from passing tests. Adopt it only under the applicable decision or Human Gate, after the resulting whole-product version is accepted. Advance the Full Baseline then, preserve the previous recoverable version, and account for state migration and rollback limits. Keep one selected product version. Never silently change Current B, scope, or acceptance conditions to make a candidate win.

## 5. Carry forward the existing checkpoint and lineage

Record the baseline revision and relevant dependencies under **Current Source State**. Describe candidate outcomes under **Evidence received**; use **Build Steps** and **Major Decisions** in the Construction Trail for the alternatives and reasons for the decision. After adoption, update **Current Version** and keep the appropriate record under **Preserved working checkpoint**. Use **Acceptance scope**, **Effect on Current B**, **Known Debt**, and **Next Move** as applicable. Record a material target change separately as **Proposed Next B**.

Stop at the declared exit. Bounded-work evidence may improve the Current Version without accepting the larger Current B. Further improvement needs a warranted, authorized new scope, not a permanent obligation to keep changing the product.
