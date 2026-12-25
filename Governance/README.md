# Governance checklist: data policies and Managed Environments

Use this before you open an environment to agent makers, and again before a production release. Items marked **Recommendation** are this playbook's advice. The rest reflects documented product behavior, linked under Sources.

Last checked: December 2026. Scope: standard harness.

## 1. Decide before you configure

- [ ] Name an owner for data policies and an owner for each environment.
- [ ] List the connectors, channels, and knowledge sources that approved agents need.
- [ ] Decide which environments may host agents that reach people outside the organization.
- [ ] Agree on how makers request an exception, and who approves it.

## 2. Data policies

### Baseline

- [ ] Create a tenant-wide baseline policy, with narrower policies for environments that need them. (Recommendation)
- [ ] Set the default group for new connectors on purpose. Connectors nobody has classified fall into that group.
- [ ] Put connectors that must work together in the same data group. Data can't be shared across Business and Non-business.
- [ ] Remove any process that relies on an agent enforcement exemption. Exemptions are no longer supported.

### Copilot Studio connectors to classify

These appear in the Power Platform admin center next to ordinary connectors. The starting position is a recommendation for an internal-only environment. Adjust it to your needs.

| Connector | Blocking it prevents | Starting position |
| --- | --- | --- |
| Chat without Microsoft Entra ID authentication in Copilot Studio | Publishing agents that aren't configured for authentication | Block |
| Direct Line channels in Copilot Studio | Publishing to demo sites, custom websites, mobile apps, and other Direct Line channels | Block |
| Facebook channel in Copilot Studio | Publishing to Facebook | Block |
| WhatsApp channel in Copilot Studio | Publishing to WhatsApp | Block |
| Omnichannel in Copilot Studio | Publishing to the Dynamics 365 Customer Service channel | Block unless used |
| SharePoint channel in Copilot Studio | Publishing to SharePoint | Allow if approved |
| Microsoft Teams + Microsoft 365 Channel in Copilot Studio | Publishing to Teams and Microsoft 365 | Allow |
| HTTP | Publishing agents that make HTTP requests | Block, or allow named endpoints only |
| Skills with Copilot Studio | Using Azure Bot Service skills | Block unless used |
| Microsoft Copilot Studio | Adding event triggers, and running automated evaluations with authenticated accounts | Block until autonomous agents are approved |
| Application Insights in Copilot Studio | Connecting agents to Application Insights | Allow |

Two side effects to plan for:

- Blocking **Microsoft Copilot Studio** also stops automated evaluations that use authenticated accounts. If your release process depends on those, scope the block so it leaves the test environment out.
- Blocking a Power Platform connector also blocks its tools in connected MCP servers.

### Endpoints and knowledge

- [ ] Use endpoint filtering for HTTP, and for SharePoint and public websites used as knowledge sources.
- [ ] Review the allowed endpoints on a schedule. (Recommendation: quarterly)

### Prove it works

- [ ] In a test environment, build an agent that breaks each rule and confirm that **Publish** is unavailable.
- [ ] Set the error contact so makers know whom to ask. Use `Set-PowerAppDlpErrorSettings`, which applies tenant-wide.
- [ ] Before tightening a policy, test the effect on an agent that is already published. Microsoft's data policy page doesn't spell out that case.

## 3. Managed Environments

### Licensing first

- [ ] Confirm that every active user in the environment is covered. Managed Environments require a qualifying standalone license or a pay-as-you-go meter, and the Developer Plan doesn't cover people running assets there.
- [ ] Have your licensing contact confirm the position in writing. (Recommendation)

### Enable and configure

- [ ] Enable Managed Environments for test and production.
- [ ] Check pipeline targets now. From October 2026, Microsoft began enforcing managed targets for pipelines. See [the deployment guide](../Deployment/README.md#pipeline-targets-must-be-managed).
- [ ] Use environment groups to apply rules in bulk instead of one environment at a time.
- [ ] Set agent sharing limits for the **Editor** and **Viewer** roles. They cover only agents that require authentication, and they don't remove access that was already granted, so review existing sharing too.
- [ ] Review **Sharing agents with embedded maker credentials**. Choose **Safe sharing enforced** to block unsafe sharing. Otherwise another user could trigger an action that runs with the maker's access.
- [ ] Turn on solution checker enforcement.
- [ ] Add maker welcome content that links to your policy and exception process.
- [ ] Name someone to read the weekly usage insights.
- [ ] Assess IP firewall, Virtual Network support, customer-managed keys, and Lockbox against your security requirements.

## 4. Release gate

An agent moves to production only when every answer is yes.

| Question | Owner | Yes or no | Evidence |
| --- | --- | --- | --- |
| Does the agent have a named business owner and a technical owner? | | | |
| Does it require sign-in, or is there an approved exception? | | | |
| Are all connectors and channels allowed by policy? | | | |
| Do connections avoid the maker's personal credentials? | | | |
| Do knowledge sources respect each user's own permissions? | | | |
| Did the agreed test set pass in the test environment? | | | |
| Is there a cost estimate and a monthly credit limit? | | | |
| Is there a rollback plan? | | | |

## Sources

- [Configure data policies for agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)
- [Managed environments overview](https://learn.microsoft.com/en-us/power-platform/admin/managed-environment-overview)
- [Licensing for managed environments](https://learn.microsoft.com/en-us/power-platform/admin/managed-environment-licensing)
- [Control how agents are shared](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-sharing-controls-limits)
- [Sharing agents with embedded maker credentials](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-sharing-agents-embedded-maker-credentials)
- [Admin deployment page](https://learn.microsoft.com/en-us/power-platform/alm/admin-deployment-hub)
