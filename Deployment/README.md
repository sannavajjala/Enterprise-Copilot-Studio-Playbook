# ALM guide: moving agents from development to production

How to promote a Copilot Studio agent without editing it in each environment. The two parts that go wrong most often, connection references and environment variables, get their own sections.

Last checked: December 2026. Scope: standard harness.

## The model

```mermaid
flowchart LR
  D[Development<br/>unmanaged] -->|export managed| T[Test<br/>managed]
  T -->|same artifact| P[Production<br/>managed]
```

1. Use at least three environments, and make changes only in development.
2. Build in a custom solution with your own publisher and prefix. Set it as the preferred solution.
3. Deploy managed solutions everywhere except development.
4. Promote the same file from test to production. Don't rebuild in between.
5. Keep everything that differs by environment outside the agent.

| What differs | Where it belongs |
| --- | --- |
| Which account or connection a tool uses | Connection reference |
| URLs, IDs, site addresses, mailbox names | Environment variable |
| Passwords, keys, client secrets | Secret environment variable backed by Azure Key Vault |
| Authentication, channels, sharing, Application Insights | Configured by hand after import |

## Connection references

A connection reference is a solution component that points to a connection. The tool or flow uses the reference, so each environment can supply its own connection without anyone editing the agent.

**Do**

- Name them by system and purpose, such as `HR SharePoint, read`. (Recommendation)
- Reuse one reference for each connector and access level. (Recommendation) There is no longer a limit on how many flows can share a reference.
- Use a dedicated service identity for production connections where the connector supports it, not a maker's account. (Recommendation)
- Import custom connectors first, then the connection references with the agent solution.

**Watch for**

- Pipelines can't update a connection reference during deployment when it has no value in the solution or the target. Set the value once and later deployments can update it.
- Deploying as the pipeline stage owner doesn't work for solutions with connection references for OAuth connections.
- A service principal that owns flows is subject to non-licensed user limits. Check volume before you switch.

## Environment variables

**How values resolve:** the current value wins. The default value is used only when there is no current value.

**Do**

- Remove the current value from the solution before export: select the variable, then under **Current Value** select **...** > **Remove from this solution**. The value stays in development, and the target asks for its own.
- Leave the default empty when a wrong value would be harmful. The import then prompts for one. (Recommendation)
- Use the **Secret** type with Azure Key Vault for anything confidential. The vault must be in the same tenant.

**Watch for**

- Values are limited to 2,000 characters.
- Canvas apps and cloud flows can take up to an hour to pick up a changed value.
- Dataverse doesn't validate values, so a typo in an automated deployment reaches the target environment.
- A value shipped inside a managed solution can be removed only with a new version imported as an **upgrade**, not an update.

## Deployment settings file

For automated deployments, store each target's values in a JSON file. Generate it from the exported solution:

```shell
pac solution create-settings --solution-zip ./MyAgent_managed.zip --settings-file ./settings.test.json
```

Fill in the values, then pass the file to the import step:

```shell
pac solution import --path ./MyAgent_managed.zip --settings-file ./settings.test.json
```

[deployment-settings.template.json](deployment-settings.template.json) shows the format. Keep one file per target, and never commit a secret value. Connection IDs come from the target environment, so create the connections there first.

## Release steps

### Before export

- [ ] In the solution, open the agent's menu and select **Advanced** > **Add required objects**. Do the same for flows.
- [ ] Add environment variables and connection references to the solution.
- [ ] Remove current values from environment variables.
- [ ] Check that no topic name contains a period. A solution with one can't be exported.
- [ ] Edit topics only in Copilot Studio, not directly in the solution.
- [ ] Raise the solution version and record what changed, including any model change.

### Deploy to test

- [ ] Import custom connectors, then the agent solution.
- [ ] Supply connections and environment variable values.
- [ ] Complete the post-import steps below.
- [ ] Run your evaluation set as a user with the same access as real users.
- [ ] Export the evaluation results and store them with the release. Copilot Studio keeps them for 89 days.

### Deploy to production

- [ ] Complete the [release gate](../Governance/README.md#4-release-gate).
- [ ] Import the same managed file that passed in test.
- [ ] Complete the post-import steps, then run a short smoke test.

### Post-import steps

These don't travel with the solution:

- [ ] Configure user authentication again.
- [ ] Check channel settings, web channel security, and Application Insights.
- [ ] Confirm that knowledge sources arrived and return results.
- [ ] Publish the agent. It can't be shared until you do.
- [ ] Share it with the right security group.
- [ ] Check the icon, which can take up to 24 hours to appear.

## Choosing a deployment tool

| Tool | Setup effort | Good fit |
| --- | --- | --- |
| Pipelines in Power Platform | Low | Makers who need a safe, approved path |
| GitHub Actions for Power Platform | Moderate | Teams already on GitHub |
| Azure DevOps with Power Platform Build Tools | High | Full control over build and release |

### Pipeline targets must be managed

Developer environments and the pipelines host don't have to be managed. All other environments used in a pipeline do. Enforcement began rolling out in October 2026. For each unmanaged pipeline target:

1. The first deployment after enforcement starts a 30-day grace period.
2. Deployments then pause until a maker or admin acknowledges a prompt, which gives one 30-day extension.
3. After that, new deployments are blocked until an admin enables Managed Environments. Apps and agents already deployed keep running.

Review license coverage first, then convert targets on your own schedule.

## Rollback

- Keep every released managed file, along with its settings file and test results.
- Decide in advance who can call a rollback, and rehearse it once in test.
- With pipelines, turn on **Allow redeployments of older versions** in the pipeline settings. You can then [redeploy a past version](https://learn.microsoft.com/en-us/power-platform/alm/redeploy-past-solution-versions) from the run history. While the setting is off, only a higher version can be deployed.
  **Warning:** redeploying overwrites the newer version, removes anything added since (including new tables), and loses the data in it. This can't be undone. Back up the environment first.
- Without pipelines, revert in development and ship a higher version.

Pipelines store the managed and unmanaged solution for every deployment. The first two items are recommendations.

## Common failures

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Import fails | A required component is missing | Download the log file, then add required objects and export again |
| Expression or reference error on publish | A flow, variable, or connection reference isn't in the solution | Add it in development and redeploy |
| Agent calls the development system from test | The current value was exported with the solution | Remove it from the solution and ship an upgrade |
| Users can't sign in after import | Authentication wasn't configured in the target | Configure it, then publish again |

## Sources

- [Establish an ALM strategy for Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/alm)
- [Export and import agents using solutions](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-solutions-import-export)
- [Environment variables overview](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/environmentvariables)
- [Environment variables for Azure Key Vault secrets](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/environmentvariables-azure-key-vault-secrets)
- [Connection references](https://learn.microsoft.com/en-us/power-apps/maker/data-platform/create-connection-reference)
- [Pre-populate settings for automated deployments](https://learn.microsoft.com/en-us/power-platform/alm/conn-ref-env-variables-build-tools)
- [Pipelines in Power Platform](https://learn.microsoft.com/en-us/power-platform/alm/pipelines)
- [Deploy as a service principal or pipeline owner](https://learn.microsoft.com/en-us/power-platform/alm/delegated-deployments-setup)
- [Admin deployment page](https://learn.microsoft.com/en-us/power-platform/alm/admin-deployment-hub)
- [Troubleshoot missing dependencies on publish](https://learn.microsoft.com/en-us/troubleshoot/power-platform/copilot-studio/lifecycle-management/agent-publish-missing-dependencies)
