# CoPAIR Skill Review Checklist

Use this checklist when reviewing a skill for promotion or release.

Not every item applies to every skill. Reviewers should use scientific and technical judgment rather than treating the checklist as a substitute for expertise.

## 1. Purpose and scope

- [ ] The skill addresses a specific, reusable task.
- [ ] The intended users are clear.
- [ ] The situations in which the skill should be used are clear.
- [ ] Important situations in which the skill should **not** be used are documented.
- [ ] The scope is small enough to evaluate meaningfully.

## 2. Required files

- [ ] `SKILL.md` exists.
- [ ] `README.md` exists.
- [ ] `copair.yaml` exists.
- [ ] Metadata matches the skill directory/name.
- [ ] Supporting files referenced by the skill exist.

## 3. Instructions

- [ ] Required inputs are clear.
- [ ] Missing information is handled appropriately.
- [ ] The workflow is explicit and understandable.
- [ ] Expected output is defined.
- [ ] Important final checks are included.
- [ ] The instructions do not rely on unstated knowledge unique to the author.

## 4. Scientific review

- [ ] Scientific assumptions are appropriate.
- [ ] Observations are distinguished from interpretations.
- [ ] The skill avoids conclusions not supported by the available evidence.
- [ ] Known limitations are documented.
- [ ] Relevant references or authoritative guidance are included where needed.
- [ ] Human scientific judgment is required at appropriate decision points.

## 5. Evaluation

- [ ] Representative evaluation cases are present.
- [ ] Expected behavior is documented before or independently of the generated answer.
- [ ] The skill has been tested on more than one scenario.
- [ ] Difficult or ambiguous cases are included when appropriate.
- [ ] Important failures found during testing were addressed or documented.
- [ ] Another person has tested the skill before validation.
- [ ] Evidence supports the requested maturity status.

## 6. Code and computing

If the skill contains scripts or executes tools:

- [ ] Dependencies are documented.
- [ ] Scripts have a clear purpose.
- [ ] Commands are appropriate for the target environment.
- [ ] Destructive actions are avoided or require explicit confirmation.
- [ ] Temporary/storage locations are appropriate.
- [ ] Resource requirements are documented when meaningful.
- [ ] The workflow is reproducible.
- [ ] Relevant BioHPC/BioSlurm guidance has been reviewed.

## 7. Data safety and security

- [ ] No credentials or secrets are present.
- [ ] No inappropriate restricted/confidential data are committed.
- [ ] Example/evaluation data are appropriate for repository visibility.
- [ ] External network access is documented.
- [ ] Any transmission of research data is explicit and justified.
- [ ] Data-handling limitations are documented for users.

## 8. Documentation and usability

- [ ] The README makes sense to someone other than the author.
- [ ] A researcher can tell what the skill needs and what it produces.
- [ ] Important terminology is explained or referenced.
- [ ] Examples are understandable.
- [ ] Known limitations and human-review points are easy to find.
- [ ] The maintainer information is current.

## 9. Promotion decision

Requested transition:

```text
Experimental → Candidate
Candidate → Validated
Validated → Released
Released → Deprecated
```

Reviewer decision:

- [ ] Approve
- [ ] Approve after minor changes
- [ ] Additional testing/review required
- [ ] Do not promote at this time

### Reviewer notes

Record the rationale, required changes, and any remaining limitations in the pull request.
