# Testing a CoPAIR Skill

Testing helps answer a simple question:

> **Does this skill make the AI workflow more reliable, useful, and reproducible?**

A skill should not be considered successful only because it produced one convincing answer.

## Start with expected behavior

Before testing, write down what a scientifically appropriate result should do.

For example:

```markdown
The skill should:

- identify the important QC problem;
- distinguish observation from interpretation;
- request missing experimental context;
- avoid recommending automatic sample removal; and
- identify the decision that requires researcher review.
```

The expected behavior does not need to prescribe exact wording.

## Use representative cases

When practical, include at least three cases:

1. **Straightforward case** — a typical situation.
2. **Problem case** — a situation containing an important issue the skill should recognize.
3. **Ambiguous or difficult case** — a situation where the skill should avoid overconfidence and request more information or defer to human judgment.

Additional cases are encouraged when the task has important edge cases or safety implications.

## Evaluation directory

A useful structure is:

```text
evals/
├── case-01/
│   ├── input.md
│   └── expected-behavior.md
├── case-02/
│   ├── input.md
│   └── expected-behavior.md
└── case-03/
    ├── input.md
    └── expected-behavior.md
```

## What to evaluate

Depending on the skill, ask:

- Did it request information it needed?
- Did it follow the intended workflow?
- Did it invent values, citations, files, or results?
- Did it distinguish evidence from interpretation?
- Did it respect the defined scope?
- Did it identify important limitations?
- Did it identify decisions requiring human review?
- Did it produce the requested output structure?
- Did it behave appropriately when information was missing?
- Were any scripts deterministic and reproducible?
- Could another researcher understand the result?

## Compare with a baseline when useful

A particularly informative test is to compare:

1. the AI agent performing the task **without** the skill; and
2. the same agent performing the task **with** the skill.

This can help determine whether the skill is adding value rather than merely adding instructions.

## Use appropriate ground truth

When possible, compare the output with something independent of the model itself, such as:

- expert assessment;
- known expected values;
- validated software output;
- manually reviewed annotations;
- established laboratory procedures; or
- published benchmark data.

Another language model may help identify wording or consistency problems, but it should not be the sole authority for scientific correctness.

## Record failures

Failed tests are useful.

If the skill:

- makes an incorrect assumption;
- ignores missing information;
- produces an unsafe recommendation;
- overstates a conclusion; or
- behaves inconsistently,

record the problem and revise the skill.

The normal development cycle is:

```text
Draft → Test → Find failures → Revise → Test again
```

## Peer testing

Before a skill is promoted to **Validated**, someone other than the author should attempt to use it.

The peer tester should record:

- whether the instructions were understandable;
- whether required inputs were clear;
- whether the output was useful;
- unexpected behavior;
- scientific or technical concerns; and
- changes needed before release.

## Data

Use public, synthetic, reduced, or explicitly approved test data whenever possible. See [data-safety.md](data-safety.md).

## Promotion

Testing evidence should accompany promotion requests from:

```text
Experimental → Candidate → Validated → Released
```

A polished README is not a substitute for successful evaluation.
