# Contributing to the CoPAIR Skills Incubator

The CoPAIR Skills Incubator is a collaborative development space for experimental and in-progress Agent Skills.

You do **not** need to have a finished or validated skill before contributing.

## Before starting

Please read:

1. [Creating a CoPAIR Skill](docs/creating-a-skill.md)
2. [Testing a Skill](docs/testing-a-skill.md)
3. [Data Safety](docs/data-safety.md)

When you begin a new skill, use:

```text
templates/skill-template/
```

## Typical workflow

A simple development workflow is:

```text
Identify research problem
        ↓
Create skill from template
        ↓
Develop on a branch
        ↓
Test and revise
        ↓
Open pull request
        ↓
Get feedback / peer testing
        ↓
Candidate review
        ↓
Domain and technical review
        ↓
Promotion when ready
```

## Step 1: Define the research problem

Before writing the skill, be able to explain:

- What research problem are you trying to solve?
- Who would use the skill?
- What inputs are needed?
- What should the skill produce?
- How is the task currently done?
- Which decisions require scientific judgment?
- How could you tell whether the skill is working correctly?

The scientific workflow is more important than the AI terminology.

## Step 2: Create the skill

Copy:

```text
templates/skill-template/
```

into the appropriate area:

```text
skills/general/
skills/genomics/
skills/proteomics-metabolomics/
skills/imaging/
skills/structural-biology/
```

Rename the copied folder using a short lowercase, hyphen-separated skill name.

For example:

```text
skills/genomics/sequencing-qc-interpreter/
```

New skills should normally begin with:

```yaml
status: experimental
```

## Step 3: Develop on a branch

Create a branch for your work rather than editing `main` directly.

A branch name might be:

```text
add-sequencing-qc-skill
```

or:

```text
update-fasta-summary-evals
```

If you are unfamiliar with Git branches or pull requests, ask for help. Git expertise is not a prerequisite for contributing to CoPAIR.

## Step 4: Test as you develop

You do not need to wait until the skill is complete before testing it.

Try:

- a straightforward case;
- a case containing an important problem;
- an ambiguous or difficult case.

Record what failed and revise the skill.

See [Testing a Skill](docs/testing-a-skill.md).

## Step 5: Open a pull request

A pull request in the incubator can be used for more than final approval.

Open one when you want:

- scientific feedback;
- technical help;
- evaluation help;
- help with repository structure;
- another fellow to try the skill;
- review for Candidate status.

The pull-request template asks what kind of help you want.

## What is acceptable in the incubator?

Incomplete work is expected.

A skill may still have:

- unfinished documentation;
- incomplete evaluation cases;
- open scientific questions;
- prototype scripts;
- known limitations.

However, even experimental skills must follow repository security and data-safety rules.

## Scientific responsibility

Contributors should:

- distinguish observations from interpretations;
- document important assumptions;
- identify known limitations;
- make human-review points explicit;
- avoid overstating validation; and
- seek domain review when scientific judgment is central to the skill.

## Data and credentials

Never commit:

- passwords;
- API keys;
- access tokens;
- protected health information;
- restricted human-subject data;
- confidential research data;
- unapproved unpublished datasets.

See [Data Safety](docs/data-safety.md).

## Scripts

Scripts are optional.

If your skill includes code:

- explain what the script does;
- document dependencies;
- avoid destructive actions by default;
- do not embed secrets;
- test it when practical;
- ask for technical review before promotion.

You do not need to be a programmer to define a useful skill. If the workflow would benefit from a script, another fellow, BioHPC staff member, or an AI coding agent may be able to help implement it.

## Becoming a Candidate

A skill may be ready for **Candidate** status when:

- the task and scope are clear;
- `SKILL.md` contains a usable workflow;
- required inputs and expected outputs are defined;
- important limitations are documented;
- human-review points are identified;
- the author has tested the skill on representative cases.

Candidate does **not** mean released or validated. It means the skill is ready for independent testing and review.

## Promotion to `copair-skills`

When a Candidate skill has received appropriate peer, domain, and technical review, it may be considered for promotion to the curated repository.

See [Promoting a Skill](docs/promoting-a-skill.md).
