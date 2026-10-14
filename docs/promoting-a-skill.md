# Promoting a CoPAIR Skill

This guide describes the expected path for moving a skill from the experimental `copair-skills-incubator` repository into the curated `copair-skills` repository.

The purpose of promotion is not to declare that a skill is perfect. It is to establish that the skill is sufficiently clear, tested, reviewed, and maintainable for broader reuse.

## Overview

The typical progression is:

```text
Experimental
    ↓
Author testing
    ↓
Candidate
    ↓
Independent peer testing
    ↓
Domain review
    ↓
Technical review, when needed
    ↓
Validated
    ↓
Promotion to copair-skills
    ↓
Released
```

Not every skill will require the same amount of review.

A simple instruction-only skill may need little technical review.

A skill that:

- executes shell commands;
- submits BioSlurm jobs;
- modifies files;
- installs software;
- accesses external services;
- transmits research data; or
- depends on complex software

will generally require more technical review.

## 1. Experimental

New skills normally begin as:

```yaml
status: experimental
```

At this stage, the author is still defining and testing the workflow.

Experimental skills may be incomplete.

Typical activities include:

- refining the research task;
- writing `SKILL.md`;
- testing prompts and workflows;
- adding examples;
- developing scripts;
- identifying failure modes;
- creating evaluation cases.

An Experimental skill should not be presented as validated.

## 2. Candidate

A skill may move to **Candidate** when its author believes it is ready for independent testing.

A Candidate should normally have:

- a clearly defined task;
- a usable `SKILL.md`;
- documented required inputs;
- a defined output format;
- important limitations documented;
- explicit human-review points;
- initial evaluation cases;
- successful author testing.

The author can request Candidate review through a pull request.

If approved, update:

```yaml
status: candidate
```

Candidate means:

> **Ready to be tested and reviewed by other people.**

It does not mean released.

## 3. Independent peer testing

Before validation, someone other than the original author should try the skill.

Ideally, the tester should be able to use:

- the skill;
- its README;
- its examples; and
- its evaluation material

without needing the author to explain every step.

Peer testing should look for:

- unclear instructions;
- missing assumptions;
- missing inputs;
- unexpected behavior;
- fragile workflows;
- output that is difficult to interpret;
- unrecognized limitations.

Record important findings in the pull request or evaluation material.

## 4. Domain review

A domain reviewer checks the scientific aspects of the skill.

Questions may include:

- Is the scientific workflow appropriate?
- Are important assumptions explicit?
- Are observations distinguished from interpretations?
- Does the skill avoid unsupported conclusions?
- Are limitations documented?
- Are the human-review points appropriate?
- Are evaluation cases representative?
- Are relevant methods or references adequately documented?

The reviewer does not need to approve exact wording. The goal is to assess whether the workflow is scientifically responsible for its stated scope.

## 5. Technical review

Technical review is required when the implementation introduces meaningful computing, software, infrastructure, security, or data-handling considerations.

Review may include:

- scripts;
- dependencies;
- file operations;
- storage locations;
- BioHPC or BioSlurm behavior;
- network access;
- external APIs;
- containers;
- installation commands;
- data transmission;
- potentially destructive actions.

For BioHPC-related workflows, BioHPC staff may serve as technical reviewers.

Instruction-only skills may require little or no formal technical review.

## 6. Validation

A skill may be marked **Validated** when appropriate reviewers agree that:

- the task is clearly defined;
- another person has successfully tested it;
- representative evaluation cases exist;
- scientific limitations are explicit;
- human-review points are appropriate;
- required technical review is complete;
- documentation is understandable;
- known issues are documented.

At that point:

```yaml
status: validated
```

may be appropriate.

Validation means:

> The skill has undergone meaningful independent testing and review.

It does not imply that the skill is guaranteed to work in every research context.

## 7. Promotion to `copair-skills`

Once a skill is validated, it can be proposed for promotion to the curated repository:

```text
Cornell-BioHPC/copair-skills
```

The promoted skill should preserve its directory structure.

For example:

```text
skills/genomics/sequencing-qc-interpreter/
```

in the incubator should remain:

```text
skills/genomics/sequencing-qc-interpreter/
```

in the curated repository.

Before promotion, confirm:

- `SKILL.md` is current;
- `README.md` is current;
- `copair.yaml` is current;
- evaluation material is included;
- references are included where appropriate;
- scripts are reviewed and documented;
- examples contain no inappropriate data;
- maintainers are identified.

Promotion should normally occur through a pull request to `copair-skills`.

## 8. Released

After acceptance into the curated collection, the status may be updated to:

```yaml
status: released
```

Released means that CoPAIR considers the skill suitable for broader reuse within its documented scope.

Released skills still require maintenance.

## 9. Maintenance and deprecation

A released skill should be revisited when:

- underlying software changes;
- APIs change;
- institutional computing environments change;
- scientific guidance changes;
- important limitations are discovered;
- better evaluation cases become available.

If a skill should no longer be used:

```yaml
status: deprecated
```

should be considered.

When possible, a deprecated skill should explain:

- why it was deprecated;
- what users should use instead.

## Promotion checklist

### Scientific

- [ ] The skill addresses a specific task.
- [ ] Important assumptions are documented.
- [ ] Human-review points are explicit.
- [ ] Known limitations are documented.
- [ ] A domain reviewer has reviewed the skill when appropriate.

### Evaluation

- [ ] The author has tested the skill.
- [ ] Representative evaluation cases are included.
- [ ] Another person has independently tested the skill.
- [ ] Known failure modes are documented.

### Technical

- [ ] Dependencies are documented.
- [ ] Scripts are reviewed and tested when present.
- [ ] Data and security implications have been reviewed.
- [ ] BioHPC/BioSlurm behavior is appropriate when relevant.

### Documentation

- [ ] `SKILL.md` is complete.
- [ ] `README.md` is understandable to someone other than the author.
- [ ] `copair.yaml` is current.
- [ ] Examples and references are appropriate.

### Repository

- [ ] The skill is in the correct domain directory.
- [ ] The skill name matches the directory name.
- [ ] No secrets or inappropriate research data are committed.
- [ ] Maintainers are identified.

## The goal

The purpose of this process is not to create unnecessary bureaucracy.

It is to make sure that when a CoPAIR skill moves from experimentation to broader reuse, another researcher can understand:

- what it does;
- how it was tested;
- where it may fail;
- what requires human judgment; and
- who is responsible for maintaining it.
