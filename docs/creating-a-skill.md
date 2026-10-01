# Creating a CoPAIR Skill

This guide explains how to create a reusable AI Agent Skill for the CoPAIR program. It is written for researchers in the life sciences and assumes **no previous experience creating AI agents, writing software, or working with GitHub**.

The most important idea is simple:

> **A skill is a set of reusable instructions that teaches an AI agent how to carry out a specific task in a consistent way.**

A skill does **not** need to contain code. Many useful skills consist only of clear written instructions, examples, reference material, and tests.

CoPAIR skills should be designed so that another researcher—not just the original author—can understand what the skill does, test it, and use it appropriately.

---

## Contents

1. [What is an Agent Skill?](#1-what-is-an-agent-skill)
2. [What makes a good CoPAIR skill?](#2-what-makes-a-good-copair-skill)
3. [Before you start](#3-before-you-start)
4. [Start from the CoPAIR skill template](#4-start-from-the-copair-skill-template)
5. [Name your skill](#5-name-your-skill)
6. [Write the `SKILL.md` file](#6-write-the-skillmd-file)
7. [Add CoPAIR metadata in `copair.yaml`](#7-add-copair-metadata-in-copairyaml)
8. [Write the `README.md`](#8-write-the-readmemd)
9. [Add examples](#9-add-examples)
10. [Add evaluation cases](#10-add-evaluation-cases)
11. [Add references when needed](#11-add-references-when-needed)
12. [Add scripts only when they are useful](#12-add-scripts-only-when-they-are-useful)
13. [Identify where human scientific judgment is required](#13-identify-where-human-scientific-judgment-is-required)
14. [Check data safety](#14-check-data-safety)
15. [Test the skill yourself](#15-test-the-skill-yourself)
16. [Ask someone else to test it](#16-ask-someone-else-to-test-it)
17. [Skill maturity levels](#17-skill-maturity-levels)
18. [Final checklist](#18-final-checklist)
19. [A complete small example](#19-a-complete-small-example)
20. [Where to get help](#20-where-to-get-help)

---

## 1. What is an Agent Skill?

An AI agent is an AI system that can follow a sequence of instructions and, depending on the environment, may also be able to work with files, run software, search resources, or use other tools.

A **skill** gives the agent a reusable procedure for a particular task.

For example, instead of repeatedly telling an AI system:

> Look at my sequencing QC results, check for common problems, explain what each problem might mean, and tell me which findings require human review.

we could create a reusable skill called:

```text
sequencing-qc-interpreter
```

The skill would contain the instructions for performing that task consistently.

Skills are useful because they can capture:

- a repeatable workflow;
- scientific best practices;
- required inputs;
- expected outputs;
- important limitations;
- checks that should always be performed;
- situations that require human judgment; and
- examples or tests showing how the workflow should behave.

The core of an Agent Skill is a file named:

```text
SKILL.md
```

`SKILL.md` is a plain-text Markdown file. Markdown is simply a way of adding headings, lists, links, and other formatting to text. You do not need to know a programming language to write it.

---

## 2. What makes a good CoPAIR skill?

A good skill performs a **specific, repeatable task**.

Good examples include:

- interpreting FastQC or MultiQC results;
- building an appropriate BioSlurm job specification;
- reviewing an RNA-seq experimental design;
- checking whether a microscopy segmentation result has been adequately validated;
- recording the software, parameters, and commands used in an analysis;
- reviewing AlphaFold results and identifying conclusions that are or are not supported by the predictions.

A skill that tries to do everything is usually harder to test and reuse.

For example:

```text
analyze-my-rna-seq-experiment
```

is probably too broad for one skill.

It might be better represented by several skills such as:

```text
rnaseq-experimental-design-review
rnaseq-qc
rnaseq-reference-selection
rnaseq-differential-expression
rnaseq-results-review
```

When choosing a skill, ask:

1. **Is this a task researchers perform more than once?**
2. **Can I describe the task clearly?**
3. **Can I identify the information needed to perform it?**
4. **Can I describe what a useful result should look like?**
5. **Can I test whether the skill behaved appropriately?**

If the answer to most of these questions is yes, the task may be a good candidate for a skill.

---

## 3. Before you start

Before writing anything, describe your proposed skill in plain language.

Try completing the following statements:

```text
The problem I want to solve is:

The people who would use this skill are:

The information or files the skill needs are:

The result the skill should produce is:

A researcher currently performs this task by:

The parts of the task that require scientific judgment are:

I would know the skill worked correctly if:
```

Do not worry about AI terminology at this stage. Start with the scientific workflow you already understand.

### Start with the current workflow, not the AI

A useful approach is to imagine that you are training a new graduate student or research assistant.

Ask yourself:

> What would I need to tell a careful researcher so that they could perform this task correctly?

Those instructions are often the starting point for a good skill.

---

## 4. Start from the CoPAIR skill template

CoPAIR provides a template in:

```text
templates/skill-template/
```

Copy this template into the appropriate section of the `skills/` directory and rename the copied folder for your skill.

For example, a genomics skill might be placed at:

```text
skills/genomics/sequencing-qc-interpreter/
```

The template contains:

```text
skill-name/
├── SKILL.md
├── README.md
├── copair.yaml
├── examples/
├── evals/
├── scripts/
└── references/
```

Not every skill will need every folder. For example, an instruction-only skill may not need anything in `scripts/`.

### What the files are for

| File or folder | Purpose |
|---|---|
| `SKILL.md` | The actual instructions the AI agent follows. **Required.** |
| `README.md` | Human-readable overview of the skill. |
| `copair.yaml` | CoPAIR metadata such as domain, maturity status, maintainers, and validation date. |
| `examples/` | Example requests and outputs showing how the skill is intended to be used. |
| `evals/` | Test cases used to evaluate whether the skill behaves correctly. |
| `scripts/` | Optional code used by the skill. Many skills will not need this. |
| `references/` | Supporting scientific or technical information the skill may need. |

---

## 5. Name your skill

Use a short name that describes the task.

CoPAIR skill folder names should normally:

- use lowercase letters;
- use hyphens between words;
- avoid spaces;
- describe a task rather than a project or person.

Good examples:

```text
sequencing-qc-interpreter
bioslurm-job-builder
workflow-debugger
alphafold-result-reviewer
microscopy-segmentation-qc
```

Avoid names such as:

```text
pauls-skill
my-ai-tool
project-2
awesome-genomics-agent
```

The name should help another researcher understand what the skill is for.

---

## 6. Write the `SKILL.md` file

`SKILL.md` is the most important file in the skill.

It has two parts:

1. a small metadata section at the top; and
2. the instructions for the AI agent.

### 6.1 Add the required metadata

A `SKILL.md` file begins with a small block called **YAML front matter**.

For example:

```markdown
---
name: sequencing-qc-interpreter
description: Review sequencing QC results, identify important quality problems, explain possible causes, and identify findings that require human review.
---
```

You do not need to understand YAML in detail. For a basic skill, simply remember:

- the block begins and ends with `---`;
- `name:` contains the skill name;
- `description:` explains what the skill does **and when it should be used**.

The description is important because AI systems may use it to decide whether the skill is relevant to a request.

A vague description such as:

```text
Helps with sequencing.
```

is less useful than:

```text
Review sequencing QC results, identify important quality problems, explain possible causes, and identify findings that require human review.
```

### 6.2 Describe when the skill should be used

Near the beginning of the instructions, state clearly when the skill applies.

For example:

```markdown
# Purpose

Use this skill when a researcher asks for help interpreting sequencing
quality-control results from tools such as FastQC or MultiQC.

Do not use this skill to make an automatic decision to discard a sample.
Sample exclusion requires review of the experimental design and scientific context.
```

This helps define the boundaries of the skill.

### 6.3 Define the required inputs

Tell the agent what information it needs.

For example:

```markdown
## Required inputs

Ask for the following when they are available:

- FastQC or MultiQC output;
- sequencing technology;
- library type;
- organism;
- read type and read length;
- experimental design;
- any known library-preparation details.

If important information is missing, identify what is missing before drawing strong conclusions.
```

Do not assume information that a researcher has not provided.

### 6.4 Write the workflow as clear steps

Numbered steps are often easiest for both humans and AI agents to follow.

For example:

```markdown
## Workflow

1. Identify the sequencing and library information provided by the researcher.
2. Review the available QC metrics.
3. Separate expected patterns from potentially problematic patterns.
4. For each potential problem, explain:
   - what was observed;
   - why it may matter;
   - possible technical or biological explanations;
   - what additional information would help distinguish among those explanations.
5. Identify any conclusions that require human scientific review.
6. Summarize the most important findings and recommended next checks.
```

Try to describe the process you want followed rather than simply saying "analyze the data carefully."

### 6.5 Define the output

Tell the skill what a useful answer should contain.

For example:

```markdown
## Output format

Return:

1. **Overall assessment** – a short summary of the QC results.
2. **Important findings** – each major issue and the evidence supporting it.
3. **Possible explanations** – technical and biological possibilities.
4. **Recommended checks** – additional information or analyses that would help.
5. **Human-review points** – decisions that should not be made automatically.
```

### 6.6 Add final checks

Tell the agent what to verify before finishing.

For example:

```markdown
## Final checks

Before returning the result:

- do not invent QC values that were not provided;
- distinguish observations from interpretations;
- do not recommend discarding a sample solely because FastQC marks a module as failed;
- identify missing experimental information that limits interpretation;
- clearly identify decisions requiring researcher review.
```

These checks can be extremely valuable for scientific workflows.

---

## 7. Add CoPAIR metadata in `copair.yaml`

`copair.yaml` contains information used to manage the CoPAIR skill collection. It is separate from the portable instructions in `SKILL.md`.

A new skill might begin with metadata similar to:

```yaml
name: sequencing-qc-interpreter
domain: genomics
status: experimental
version: 0.1.0

maintainers:
  - your-github-username

tested_with:
  - ChatGPT
  - Claude

environments: []

dependencies: []

data_policy:
  allowed_test_data: public-or-synthetic

last_validated: null
```

For a new skill, set:

```yaml
status: experimental
```

The status can change later as the skill is tested and reviewed.

If you are unsure how to complete a field, leave the template value in place and ask a CoPAIR maintainer for help rather than guessing.

---

## 8. Write the `README.md`

`README.md` is for **people**, while `SKILL.md` is primarily the operational instruction set for the AI agent.

The README should make it possible for another CoPAIR fellow to quickly understand the skill.

At minimum, describe:

- what the skill does;
- who it is intended for;
- what information or files it needs;
- what it produces;
- important limitations;
- whether it runs code or external software;
- where human review is required;
- its current maturity status.

A researcher should be able to read the README and decide whether the skill is relevant to their problem.

---

## 9. Add examples

The `examples/` folder contains examples of how the skill is intended to be used.

For a simple skill, you might include:

```text
examples/
├── example-request.md
└── example-output.md
```

An example request could contain something such as:

```markdown
I have paired-end RNA-seq data from an Illumina experiment. MultiQC reports
high duplication in three samples and adapter content in one sample. Help me
interpret which findings are concerning and what I should investigate next.
```

Examples are useful because they show both people and AI systems what successful use of the skill looks like.

Do **not** put confidential, restricted, or unpublished research data into example files unless the data have been specifically approved for that purpose.

---

## 10. Add evaluation cases

Examples demonstrate use. **Evaluations test behavior.**

The `evals/` folder should contain several small cases that help answer:

> Does this skill actually improve the reliability or usefulness of the AI workflow?

For an initial CoPAIR skill, aim for at least **three representative evaluation cases** when practical.

For example:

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

An `expected-behavior.md` file does not necessarily need to prescribe the exact wording of the answer. Instead, it can list the important things a scientifically appropriate response should do.

For example:

```markdown
# Expected behavior

The skill should:

- identify the adapter-content finding;
- recommend checking whether adapter trimming is appropriate;
- recognize that high duplication can have biological as well as technical causes;
- avoid automatically recommending removal of the duplicated samples;
- request relevant library and experimental information before drawing a strong conclusion.
```

Evaluation cases should preferably use:

- public data;
- synthetic data;
- small fabricated examples designed to test reasoning; or
- data specifically approved for testing.

More detailed guidance will be provided in `docs/testing-a-skill.md`.

---

## 11. Add references when needed

The `references/` folder contains material the skill may consult when performing its task.

Examples include:

- a laboratory's approved workflow;
- BioHPC documentation;
- software documentation;
- a short methodological guide;
- terminology definitions;
- decision rules developed by domain experts.

For example:

```text
references/
├── qc-interpretation-notes.md
└── approved-tools.md
```

Keep references focused. Do not copy large amounts of information into the skill simply because they might be useful someday.

When possible, document the source of scientific guidance so that future maintainers can verify or update it.

---

## 12. Add scripts only when they are useful

The `scripts/` folder is optional.

**You do not need to write code to create a CoPAIR skill.**

Many valuable skills will consist entirely of instructions and reference material.

Add a script when a task is better handled by deterministic computation or automation than by language-model reasoning.

Examples might include:

- parsing a MultiQC table;
- checking that required files exist;
- extracting software versions;
- validating a metadata file;
- performing a reproducible calculation.

If you think your skill would benefit from a script but you do not know how to program, discuss the requirement with another CoPAIR fellow or BioHPC staff member. The scientific workflow you define is still the most important contribution.

All scripts must be reviewed before a skill is promoted to a validated or released status.

---

## 13. Identify where human scientific judgment is required

CoPAIR skills are intended to assist researchers, not eliminate scientific responsibility.

Every scientific skill should explicitly identify decisions that should remain under human review.

Include a section similar to:

```markdown
## Human review required

A researcher must review:

- whether the experimental design supports the proposed analysis;
- whether unusual QC results reflect technical failure or expected biology;
- whether sample exclusion is justified;
- whether statistical assumptions are appropriate;
- whether the biological interpretation is supported by the evidence.
```

This section should be specific to your task.

A useful question is:

> What decisions would I be uncomfortable allowing an AI system to make without a knowledgeable researcher checking them?

Those decisions should be stated explicitly.

---

## 14. Check data safety

Before adding examples, data, scripts, or references to the repository, consider whether they are appropriate to share.

As a general rule, do **not** commit the following to the CoPAIR repository:

- passwords;
- API keys or access tokens;
- confidential credentials;
- protected health information (PHI);
- restricted human-subject data;
- confidential collaborator data;
- unpublished datasets that have not been approved for sharing;
- very large research files such as FASTQ, BAM, raw mass-spectrometry, or microscopy datasets.

Prefer:

- public datasets;
- synthetic test data;
- small reduced examples;
- scripts that download permitted public datasets; or
- instructions explaining where authorized users should obtain the data.

Also remember that some AI systems send information to external services. Whether research data may be submitted to such a service depends on the data and applicable institutional requirements.

See:

```text
docs/data-safety.md
```

for the current CoPAIR data-safety guidance.

When unsure, **do not upload the data**. Ask a CoPAIR or BioHPC maintainer first.

---

## 15. Test the skill yourself

Before asking for review, use the skill on several realistic cases.

Try to include:

1. a normal or straightforward case;
2. a case containing a meaningful problem;
3. a difficult or ambiguous case.

Ask questions such as:

- Did the skill request the information it needed?
- Did it follow the intended workflow?
- Did it invent information?
- Did it distinguish evidence from interpretation?
- Did it respect the limits you defined?
- Did it identify decisions requiring human review?
- Was the output useful to a researcher?

When something goes wrong, improve the instructions and test again.

Skill development is normally iterative:

```text
Draft → Test → Identify problems → Revise → Test again
```

Do not try to make the first version perfect.

---

## 16. Ask someone else to test it

A skill is intended to be reusable by people other than its author.

Before a skill becomes **Validated**, another person should try it.

Ideally, give the tester the skill and its README without explaining every detail yourself.

This helps reveal problems such as:

- unclear instructions;
- assumptions that only the author knew;
- missing inputs;
- unexplained terminology;
- fragile workflows;
- output that is difficult to interpret.

Record important findings from peer testing in the pull request or evaluation material.

---

## 17. Skill maturity levels

CoPAIR uses maturity levels to distinguish early experiments from reviewed resources.

### Experimental

The skill is actively being developed. It may be incomplete and should not be assumed to be reliable.

### Candidate

The author has tested the skill and believes it is ready for independent evaluation.

### Validated

The skill has been independently tested and reviewed by appropriate CoPAIR/domain reviewers.

### Released

The skill has been accepted into the curated CoPAIR collection for broader reuse.

### Deprecated

The skill should no longer be used, usually because it is outdated, has known problems, or has been replaced by another skill.

New skills should begin as:

```text
Experimental
```

Simply being present in the repository does **not** mean that a skill has been scientifically validated.

---

## 18. Final checklist

Before submitting a new skill for review, check the following.

### Purpose and scope

- [ ] The skill performs a specific, reusable task.
- [ ] The intended user is clear.
- [ ] The skill's boundaries are clear.
- [ ] The skill does not try to solve an unnecessarily large problem.

### `SKILL.md`

- [ ] `SKILL.md` exists.
- [ ] It contains a clear `name` and `description` in the YAML front matter.
- [ ] Required inputs are described.
- [ ] The workflow is described as clear steps.
- [ ] The expected output is defined.
- [ ] Important final checks are included.
- [ ] Human-review points are identified.

### Documentation

- [ ] `README.md` explains the skill to another researcher.
- [ ] `copair.yaml` contains the appropriate metadata.
- [ ] The maturity status is `experimental` for a new skill.

### Testing

- [ ] At least one example is included when useful.
- [ ] Evaluation cases are included when practical.
- [ ] The skill has been tested on more than one scenario.
- [ ] Known limitations are documented.

### Safety and reproducibility

- [ ] No passwords, API keys, or credentials are present.
- [ ] No restricted or inappropriate research data are included.
- [ ] External software or dependencies are documented.
- [ ] Scripts, if present, have a clear purpose.
- [ ] Important scientific decisions are not silently delegated to the AI.

---

## 19. A complete small example

Below is a deliberately simple example of an instruction-only skill.

Folder:

```text
skills/genomics/sequencing-qc-interpreter/
```

Example `SKILL.md`:

```markdown
---
name: sequencing-qc-interpreter
description: Review sequencing quality-control results, identify important findings, explain possible causes, and identify decisions that require researcher review. Use when interpreting FastQC, MultiQC, or similar sequencing QC output.
---

# Purpose

Use this skill to help a researcher interpret sequencing QC results.

Do not automatically decide that a sample should be discarded. Sample exclusion requires scientific review and consideration of the experimental design.

## Required inputs

Use the QC output provided by the researcher.

When available, also use:

- sequencing platform;
- read type and length;
- library type;
- organism;
- experimental design;
- library-preparation information.

If important context is missing, state what is missing.

## Workflow

1. Summarize the available experimental and sequencing context.
2. Review the reported QC findings.
3. Separate expected patterns from potentially concerning patterns.
4. For each important finding, explain:
   - what was observed;
   - why it may matter;
   - plausible technical explanations;
   - plausible biological explanations when appropriate;
   - additional information that would help resolve the interpretation.
5. Identify decisions that require human review.
6. Summarize the recommended next checks.

## Output format

Return:

1. **Overall assessment**
2. **Important findings**
3. **Possible explanations**
4. **Recommended checks**
5. **Human-review points**

## Human review required

A researcher must review decisions involving:

- sample exclusion;
- whether unusual metrics are expected for the library type;
- whether a technical issue materially affects the scientific question;
- whether additional processing is appropriate.

## Final checks

Before returning the result:

- do not invent QC values;
- distinguish observations from interpretations;
- do not equate a FastQC warning or failure with automatic sample failure;
- identify missing information that limits interpretation;
- clearly identify decisions requiring researcher review.
```

This is already a valid starting skill. It contains no code.

It could later be improved by adding:

```text
references/
examples/
evals/
```

and, only if genuinely useful, scripts for extracting or summarizing QC metrics.

---

## 20. Where to get help

You are **not expected to know how to build an AI agent or write software before participating in CoPAIR**.

If you know the scientific task you want to improve, that is enough to begin.

Ask for help when you need assistance with:

- deciding whether a task should become a skill;
- narrowing the scope of a skill;
- writing or restructuring `SKILL.md`;
- creating evaluation cases;
- using GitHub;
- writing scripts;
- using BioHPC or BioSlurm;
- checking data-security requirements;
- deciding what requires domain-expert review.

A useful first step is often to describe your current workflow to an AI assistant and ask it to help turn that workflow into a draft `SKILL.md`. **Treat that draft as a starting point, not an authoritative description of the science.** Review every instruction and revise it to reflect the actual workflow and appropriate scientific practice.

---

## Additional resources

The CoPAIR approach is designed to remain compatible where practical with the open Agent Skills format used by current AI-agent platforms. For additional background, see:

- OpenAI, **Using skills**: <https://openai.com/academy/skills/>
- OpenAI Developers, **Skills**: <https://developers.openai.com/api/docs/guides/tools-skills>
- Anthropic, **Equipping agents for the real world with Agent Skills**: <https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills>

These external systems will continue to evolve. CoPAIR-specific requirements in this repository should be treated as the primary guidance for CoPAIR contributions.
