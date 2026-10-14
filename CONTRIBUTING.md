# Contributing to CoPAIR Skills

Thank you for contributing to the CoPAIR skill collection.

This repository is the **curated** CoPAIR collection. New or highly experimental skills should normally begin in the `copair-skills-incubator` repository and be promoted here after appropriate testing and review.

## Before contributing

Please read:

1. [Creating a CoPAIR Skill](docs/creating-a-skill.md)
2. [Testing a Skill](docs/testing-a-skill.md)
3. [Data Safety](docs/data-safety.md)
4. [Review Checklist](docs/review-checklist.md)
5. [Governance](GOVERNANCE.md)

## Contributions that are welcome

Contributions may include:

- new validated skills;
- improvements to existing skills;
- new evaluation cases;
- corrections to scientific or technical guidance;
- improved documentation;
- new references;
- maintenance of scripts or dependencies; and
- deprecation or replacement of outdated skills.

## Contribution workflow

For most changes:

1. Create a branch from `main`.
2. Make the change on your branch.
3. Test the change.
4. Open a pull request.
5. Complete the pull-request checklist.
6. Respond to reviewer comments.
7. A maintainer merges the pull request after required review.

Do not push directly to `main` unless repository maintainers explicitly establish a different policy.

## Adding a skill

A new skill should be created from:

```text
templates/skill-template/
```

Place the copied directory in the appropriate scientific area:

```text
skills/general/
skills/genomics/
skills/proteomics-metabolomics/
skills/imaging/
skills/structural-biology/
```

At minimum, a submitted skill should contain:

```text
SKILL.md
README.md
copair.yaml
```

Evaluation material should be included before a skill is considered for validation or release.

## Scope

Prefer skills that perform a **specific, repeatable task**.

A skill such as:

```text
rnaseq-qc
```

is usually easier to understand, evaluate, and reuse than:

```text
analyze-my-entire-rnaseq-project
```

Large workflows can often be represented as several smaller skills.

## Scientific responsibility

Contributors are responsible for ensuring that:

- scientific guidance is appropriate for the stated scope;
- observations are distinguished from interpretations;
- known limitations are documented;
- human-review points are explicit;
- references are provided when important to the workflow; and
- claims are not presented as validated beyond the available evidence.

## Data and credentials

Never commit:

- passwords;
- API keys;
- access tokens;
- protected health information;
- restricted human-subject data;
- confidential research data;
- unapproved unpublished datasets; or
- large raw research datasets that do not belong in Git.

See [Data Safety](docs/data-safety.md).

## Scripts

Code is optional. If a skill includes scripts:

- explain why each script is needed;
- document software dependencies;
- make behavior reproducible;
- avoid destructive actions by default;
- do not embed credentials;
- include test cases when practical; and
- obtain appropriate technical review before release.

## Review

Scientific skills should be reviewed by someone with relevant domain expertise. Skills involving BioHPC, BioSlurm, external services, code execution, or security-sensitive behavior may also require technical review by BioHPC staff.

See [GOVERNANCE.md](GOVERNANCE.md) for roles and maturity levels.
