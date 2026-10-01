# CoPAIR Skills

This repository contains the curated collection of reusable AI-enabled research skills developed through **CoPAIR (Communities of Practice for AI-enabled Research)**.

CoPAIR is a program for exploring how artificial intelligence can help address real research problems. A pilot program is being run by the Biotechnology Resource Center (BRC), with an initial focus on research in the life sciences.

## Repository purpose

This repository is intended for skills that have progressed beyond early experimentation and are suitable for broader reuse.

Early-stage development should normally take place in the companion repository:

- **CoPAIR Skills Incubator** — experimental skills, prototypes, and work in progress
- **CoPAIR Skills** — reviewed, documented, and reusable skills

The overall development model is:

> **Experiment → Evaluate → Peer Test → Curate → Publish**

## What is a CoPAIR skill?

A CoPAIR skill is a reusable set of instructions, and optionally supporting scripts and reference material, that helps an AI agent carry out a specific research task in a consistent and transparent way.

A skill does **not** need to contain code. Many useful skills can consist entirely of carefully written instructions, examples, references, and evaluation cases.

Each skill should clearly document:

- its scientific purpose;
- required inputs;
- the workflow it follows;
- expected outputs;
- important limitations;
- points requiring human scientific review; and
- evidence used to evaluate the skill.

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

Presence in a repository does not by itself imply scientific validation. Check the status recorded in each skill's `copair.yaml` file.

## Getting started

If you want to create a skill, start here:

- [Creating a CoPAIR Skill](docs/creating-a-skill.md)
- [Testing a Skill](docs/testing-a-skill.md)
- [Data Safety](docs/data-safety.md)
- [Review Checklist](docs/review-checklist.md)

A reusable starter structure is provided in:

```text
templates/skill-template/
```

## Repository structure

```text
copair-skills/
├── README.md
├── CONTRIBUTING.md
├── GOVERNANCE.md
├── SECURITY.md
├── LICENSE
├── docs/
├── templates/
│   └── skill-template/
├── skills/
│   ├── general/
│   ├── genomics/
│   ├── proteomics-metabolomics/
│   ├── imaging/
│   └── structural-biology/
├── schemas/
└── .github/
```

## Questions and support

CoPAIR fellows should ask their focus-group leads, domain reviewers, or BioHPC staff for help when they are unsure about scientific scope, computing requirements, data safety, GitHub, or skill design.
