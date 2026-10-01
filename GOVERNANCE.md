# CoPAIR Skills Governance

This document describes the initial governance model for the CoPAIR skills repositories. The model is intentionally lightweight and may evolve as the pilot program develops.

## Goals

Repository governance should help CoPAIR:

- encourage experimentation;
- distinguish prototypes from reviewed resources;
- preserve scientific and technical accountability;
- make skills reproducible and understandable;
- enable peer review;
- identify appropriate human-review points; and
- maintain useful skills after the original author moves on.

## Repositories

CoPAIR uses two conceptual stages:

### CoPAIR Skills Incubator

The incubator is the working area for:

- experimental skills;
- prototypes;
- incomplete documentation;
- early evaluation;
- fellow collaboration; and
- skills that are not yet ready for broader reuse.

### CoPAIR Skills

This repository contains the curated collection of skills that have undergone sufficient documentation, testing, and review for broader reuse.

## Roles

### Skill author

The person or group developing the skill.

Responsibilities include:

- defining the task and scope;
- documenting the workflow;
- creating evaluation cases;
- recording limitations;
- responding to review; and
- maintaining the skill while actively responsible for it.

### Domain reviewer

A researcher with relevant scientific expertise.

Responsibilities may include:

- checking scientific assumptions;
- reviewing the scope of conclusions;
- evaluating human-review requirements;
- reviewing test cases; and
- determining whether evidence supports promotion.

### Technical reviewer

A reviewer with expertise in computing, software, BioHPC, BioSlurm, security, or related infrastructure.

Technical review is especially important when a skill:

- executes code;
- submits compute jobs;
- uses external services;
- accesses networks;
- handles research data;
- installs software; or
- modifies files or computing environments.

### Repository steward

Repository stewards maintain:

- repository structure;
- templates;
- contribution processes;
- metadata standards;
- GitHub configuration;
- release organization; and
- general repository maintenance.

Repository stewardship does not imply scientific approval of every skill.

## Skill maturity levels

### Experimental

The skill is actively being developed. It may be incomplete and should not be assumed to be reliable.

### Candidate

The author has tested the skill and believes it is ready for independent evaluation.

### Validated

The skill has undergone independent testing and appropriate scientific and/or technical review.

### Released

The skill has been accepted into the curated CoPAIR collection for broader reuse.

### Deprecated

The skill should no longer be used, typically because it is outdated, has a known problem, or has been replaced.

## Promotion

A typical progression is:

```text
Experimental
    ↓
Candidate
    ↓
Validated
    ↓
Released
```

Promotion should be based on evidence rather than age or completeness of presentation.

Before promotion, reviewers should consider:

- whether the task is clearly defined;
- whether required inputs and outputs are documented;
- whether evaluation cases are representative;
- whether another person has successfully tested the skill;
- whether important scientific limitations are explicit;
- whether human-review points are appropriate;
- whether computing and security risks have been reviewed; and
- whether the skill is understandable to someone other than its author.

## Deprecation

A skill may be deprecated when:

- underlying software or APIs change;
- scientific guidance becomes outdated;
- a serious limitation is identified;
- the skill is replaced by a better maintained alternative; or
- the skill can no longer be meaningfully validated.

Deprecated skills should state the reason for deprecation and, when possible, identify the recommended replacement.

## Changes to governance

During the pilot, governance may change as CoPAIR learns which processes are useful. Significant changes should be proposed through a pull request so that the rationale and discussion are preserved.
