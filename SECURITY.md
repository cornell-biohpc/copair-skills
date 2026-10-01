# Security and Responsible Data Handling

CoPAIR skills may include instructions, scripts, external tools, and AI-agent behavior. Treat a skill as executable research infrastructure, not merely as documentation.

## Do not commit secrets

Never commit:

- passwords;
- API keys;
- personal access tokens;
- SSH private keys;
- cloud credentials;
- database credentials; or
- other authentication material.

If a secret is committed accidentally, assume it has been exposed and follow the appropriate credential-revocation process.

## Research data

Do not place restricted, confidential, regulated, or otherwise inappropriate research data in this repository.

Examples that generally should not be committed include:

- protected health information;
- controlled human genomic data;
- confidential collaborator data;
- unpublished data that have not been approved for sharing; and
- large raw research datasets such as FASTQ, BAM, raw mass-spectrometry, or microscopy datasets.

Prefer public data, synthetic examples, or small approved test fixtures.

See [docs/data-safety.md](docs/data-safety.md).

## Skills that execute actions

Extra review is appropriate for skills that can:

- run shell commands;
- modify or delete files;
- install software;
- access external networks;
- submit jobs;
- invoke containers;
- download files; or
- transmit research data to an external service.

Such skills should document the actions they may perform and should avoid destructive behavior by default.

## Reporting a security problem

Do not open a public issue containing credentials, sensitive data, or details that would create an immediate security risk.

Contact the CoPAIR/BioHPC repository maintainers through the program's established internal communication channel. A dedicated security-reporting address or GitHub private vulnerability-reporting process can be added here once established.

## Institutional requirements

This repository guidance does not replace Cornell University, Biotechnology Resource Center, BioHPC, sponsor, IRB, data-use-agreement, or other applicable policies. When requirements conflict or are unclear, follow the authoritative institutional or project-specific policy and ask the appropriate data/security contact before proceeding.
