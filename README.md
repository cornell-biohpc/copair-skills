# CoPAIR Skills Incubator

This repository is the development workspace for experimental AI Agent Skills created through **CoPAIR (Communities of Practice for AI-enabled Research)**.

CoPAIR is a program for exploring how artificial intelligence can help address real research problems. A pilot program is being run by the Biotechnology Resource Center (BRC), with an initial focus on research in the life sciences.

## Purpose of this repository

The incubator is where CoPAIR fellows and collaborators can:

- create new skills;
- experiment with early ideas;
- develop prototypes;
- test and evaluate skills;
- request scientific or technical feedback;
- collaborate with other fellows; and
- prepare promising skills for review and eventual release.

Skills in this repository may be incomplete, untested, or actively changing.

> **Important:** A skill being present in this repository does not mean that it has been scientifically validated, technically reviewed, or recommended for production research use.

The overall development model is:

> **Experiment → Evaluate → Peer Test → Review → Curate → Publish**

## Relationship to `copair-skills`

CoPAIR uses two repositories with different purposes:

| Repository | Purpose |
|---|---|
| `copair-skills-incubator` | Experimental skills, prototypes, testing, and development |
| `copair-skills` | Curated skills that have undergone appropriate review and are suitable for broader reuse |

A typical skill progression is:

```text
copair-skills-incubator
        ↓
Experimental
        ↓
Candidate
        ↓
Peer testing
        ↓
Domain review
        ↓
Technical review, when needed
        ↓
Validated
        ↓
Promoted to copair-skills
        ↓
Released
```

See [Promoting a Skill](docs/promoting-a-skill.md) for the current promotion process.

## What is a CoPAIR skill?

A CoPAIR skill is a reusable set of instructions, and optionally supporting scripts and reference material, that helps an AI agent carry out a specific research task in a consistent and transparent way.

A skill does **not** need to contain code. Many useful skills consist entirely of carefully written instructions, examples, references, and evaluation cases.

CoPAIR skills should follow the open Agent Skills format wherever practical so that they can be used across compatible AI agents rather than being tied to a single platform.

## Skill areas

Skills are organized into five broad areas:

- `general/`
- `genomics/`
- `proteomics-metabolomics/`
- `imaging/`
- `structural-biology/`

## Skill maturity

CoPAIR uses the following maturity levels:

**Experimental → Candidate → Validated → Released → Deprecated**

Most new skills in this repository should begin as:

```text
Experimental
```

A skill may become a **Candidate** once its author believes it is ready for independent testing and review.

Validated and Released skills normally belong in the curated `copair-skills` repository.

## Getting started

If you want to create a skill:

1. Read [Creating a CoPAIR Skill](docs/creating-a-skill.md).
2. Copy the template in:

   ```text
   templates/skill-template/
   ```

3. Place the copied folder under the appropriate area in `skills/`.
4. Set the skill status to:

   ```yaml
   status: experimental
   ```

5. Develop and test the skill on a branch.
6. Open a pull request when you want feedback, collaboration, or review.

Useful documentation includes:

- [Creating a CoPAIR Skill](docs/creating-a-skill.md)
- [Testing a Skill](docs/testing-a-skill.md)
- [Data Safety](docs/data-safety.md)
- [Review Checklist](docs/review-checklist.md)
- [Promoting a Skill](docs/promoting-a-skill.md)

## Incomplete work is expected

The incubator is intentionally a development environment.

It is acceptable for a skill here to have:

- incomplete documentation;
- unfinished evaluations;
- open scientific questions;
- scripts under active development;
- known limitations that still need to be addressed.

The purpose of review in this repository is often to **help improve the skill**, not merely to approve or reject it.

## Questions and support

CoPAIR fellows should ask their focus-group leads, domain reviewers, other fellows, or BioHPC staff for help with:

- narrowing a research task into a skill;
- writing or restructuring `SKILL.md`;
- creating evaluation cases;
- using GitHub;
- writing scripts;
- BioHPC or BioSlurm;
- data safety;
- scientific review; or
- preparing a skill for promotion.
