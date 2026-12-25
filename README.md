# Enterprise Copilot Studio Playbook

Practical guidance and reusable assets for running Microsoft Copilot Studio agents in an enterprise: governance, deployment, agent instructions, and cost.

> **Status: in progress.** This playbook is being built in the open. Only the sections marked Available have content today. Product details were last checked against Microsoft documentation in December 2026.

## Why this repository?

Building an agent is easy. Running one safely across environments, teams, and budgets is where architecture, governance, and operations matter. This playbook focuses on that second part.

## Contents

| Section | Status | What it covers |
| --- | --- | --- |
| [Governance](Governance/README.md) | Available | Checklist for data policies and Managed Environments |
| [Deployment](Deployment/README.md) | Available | ALM guide covering connection references and environment variables, with a settings file template |
| [Instructions](Instructions/README.md) | Available, live test results pending | Four agent instruction examples, each with test cases |
| [AI Cost Estimator](AI-Cost-Estimator/README.md) | Available | Browser calculator for Copilot Credits and monthly cost |
| Architecture | Planned | Reference architectures and solution designs |
| Prompts | Planned | Reusable prompt templates |
| Topics | Planned | Topic design guidance |
| Figma | Planned | Editable architecture diagrams with exported images |
| Examples | Planned | Sample solutions, including Power Automate integration |

A planned section gets a folder when it has something in it.

## Where to start

1. Admins: work through the [Governance checklist](Governance/README.md) before opening an environment to makers.
2. Makers and ALM leads: follow the [Deployment guide](Deployment/README.md) before the first move out of development.
3. Budget owners: run the [cost estimator](AI-Cost-Estimator/README.md) before approving a production rollout.

## Scope

Unless a page says otherwise, the guidance applies to agents on the **standard harness** in Copilot Studio. Agents on the Microsoft Copilot harness are billed differently and behave differently after deployment. See Microsoft's [harnesses overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/harnesses-overview).

Copilot Studio changes often. Confirm limits, rates, and licensing in the linked Microsoft pages before you rely on them. This is a community project, not official Microsoft guidance.

## Contributions

Suggestions, corrections, and community contributions are welcome. Open an issue or a pull request, and link the Microsoft source for any product claim. See [CONTRIBUTING.md](CONTRIBUTING.md).

Using something from this playbook? [Tell us what worked and what didn't](https://github.com/sannavajjala/Enterprise-Copilot-Studio-Playbook/issues/new?template=used-the-playbook.yml).

## How this was made

The first release was drafted with AI assistance (Claude) and checked against Microsoft documentation. The instruction examples have not been run in a live environment yet. The [test log](Instructions/README.md#test-log) will show results as they are recorded.

## Author

Manoj Annavajjala, Power Platform Architect and Microsoft Certified Trainer (MCT)

[PowerPlatformEngineer.com](https://powerplatformengineer.com)

## License

[MIT](LICENSE)
