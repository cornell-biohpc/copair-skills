# Data Safety for CoPAIR Skills

AI-enabled research workflows may interact with research data, external AI services, local computing systems, and third-party software. Data handling must therefore be considered during skill design and testing.

This guide provides general CoPAIR repository practices. It does **not** replace Cornell University policy, BRC/BioHPC guidance, IRB requirements, data-use agreements, sponsor requirements, or project-specific restrictions.

## Default principle

Before providing data to an AI system or committing data to GitHub, ask:

> **Am I authorized to put these data here and to send them to this service?**

If the answer is unclear, do not proceed until the appropriate requirement has been checked.

## Do not commit credentials

Never commit:

- passwords;
- API keys;
- access tokens;
- SSH private keys;
- database credentials;
- cloud credentials; or
- authentication files.

Use approved secret-management mechanisms instead.

## Avoid sensitive or restricted research data

Do not use the CoPAIR repositories as storage for:

- protected health information;
- controlled human genomic data;
- personally identifiable information;
- confidential collaborator data;
- data restricted by a data-use agreement;
- unpublished data not approved for sharing; or
- other regulated or sensitive information.

## Prefer safe test material

For examples and evaluations, prefer:

- public datasets;
- synthetic data;
- small fabricated examples;
- de-identified data that are explicitly approved for the intended use;
- small derived test fixtures; or
- scripts/instructions that retrieve an approved public dataset.

## Large files

Git repositories are not intended to hold large scientific datasets.

Avoid committing large files such as:

- FASTQ;
- BAM/CRAM;
- raw microscopy stacks;
- raw mass-spectrometry files;
- large model files; or
- large intermediate analysis outputs.

Store research data in the appropriate research-computing or data-management environment and reference their expected location in documentation.

## External AI services

Some AI systems transmit prompts, files, or tool outputs to externally operated services.

Before a skill instructs an agent to send research data to an external service, document:

- what information would be transmitted;
- why transmission is required;
- what service receives it; and
- what authorization or data classification is required.

Do not assume that because an AI tool is available, every type of research data may be submitted to it.

## Scripts and network access

If a skill includes scripts that download, upload, or transmit data:

- document the network destination;
- avoid hidden or unnecessary network access;
- do not embed credentials;
- make uploads explicit;
- avoid transmitting research data unless required and authorized.

## Repository examples

Example requests and outputs should be safe to publish if the repository is public.

Before committing an example, verify that it does not reveal:

- participant information;
- confidential sample identifiers;
- unpublished findings;
- internal credentials;
- confidential filesystem paths or tokens; or
- collaborator information that should not be public.

## When unsure

Stop and ask the appropriate CoPAIR/BioHPC maintainer or institutional data/security contact.

It is much easier to delay an upload than to recover information after it has been committed or transmitted.
