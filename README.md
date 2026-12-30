<p align="center"><img src="assets/banner.svg" alt="JAKEN CORE | Technology. Systems. Intelligence." width="900"></p>

# JAKEN CORE

I use these notes to break tasks into steps, keep track of decisions and review AI suggestions. The examples use fictional data.

**Personal notes and templates for working with AI.**

JAKEN CORE is the knowledge and workflow layer of Jakub Iwaszkiewicz's personal IT portfolio. It documents how a human operator can select tools, capture technical knowledge, review AI-generated outputs and maintain reusable procedures.

This repository contains a practical documentation kit, reusable prompts, a synthetic Obsidian vault and an illustrative automation specification. It is not an autonomous multi-agent service, a model gateway, an installed n8n workflow or a production AI application.

![Conceptual architecture](assets/architecture.svg)

## Explore

| Module | Contents | Status |
| --- | --- | --- |
| [AI workflow](docs/ai-workflow.md) | Task routing, context handoff and review | Documented |
| [Knowledge architecture](docs/knowledge-architecture.md) | Metadata, maps of content and note lifecycle | Documented; demo supplied |
| [Prompt library](prompts/README.md) | Reusable role and quality-control prompts | Templates supplied |
| [Automation design](workflows/lead-triage.md) | Human-approved handoff with synthetic example | Design only |
| [Obsidian demo](demo-vault/Start.md) | Local Markdown knowledge base | Files supplied; UI not tested |
| [Quality control](docs/quality-control.md) | Evidence, review and publication gates | Documented |
| [Security](SECURITY.md) | Privacy and responsible handling | Documented |

## Quick start

1. Clone or download this repository.
2. Read the [operating guide](docs/operating-guide.md).
3. Open the `demo-vault` directory as a separate vault in Obsidian, or read its Markdown files directly. No account, API key or paid service is required to inspect the examples.
4. Optionally enable the included CSS snippet in Obsidian's Appearance settings. It changes visual presentation only.
5. Choose a prompt from the library, supply a non-sensitive task and review the result using the quality-control checklist.

The demo vault is independent of any private knowledge base. It uses illustrative content, contains no copied private records, and does not sync with an external account.

## Related portfolio

- [JAKEN NODE](https://github.com/jakub-iwaszkiewicz-it/jaken-node) - self-hosted infrastructure and service administration.
- [JAKEN OPTIMIZE](https://github.com/jakub-iwaszkiewicz-it/jaken-optimize) - endpoint auditing and optimization.
- [JAKEN DIAGNOSTICS](https://github.com/jakub-iwaszkiewicz-it/jaken-diagnostics) - technical support and troubleshooting.
- [JAKEN STUDIO](https://github.com/jakub-iwaszkiewicz-it/jaken-studio) - application catalog.

## Evidence and authorship

The repository builds on earlier personal workflow and knowledge-management experiments, with substantial AI assistance. The public examples are newly prepared and synthetic. Historical private records, credentials and original exports are excluded. Model roles are recommendations; no automated API routing, live integrations, deployment or runtime test results are claimed.

See [provenance and limitations](docs/provenance.md) and the [changelog](CHANGELOG.md).
