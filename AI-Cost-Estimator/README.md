# AI Cost Estimator

Estimates monthly Copilot Credits and list-price cost for a Copilot Studio agent on the standard harness.

![Calculator showing a worked example](ai-cost-estimator.png)

## Use it

Download [index.html](index.html) and open it in a browser. It runs locally and sends nothing anywhere.

1. Enter conversations per day and days per month.
2. Enter what happens in an average conversation. The activity map in the Copilot Studio test pane shows this for a real run.
3. Enter the share of conversations from users with a Microsoft 365 Copilot license. Count only conversations where the agent runs under that user's identity. Use 0 for autonomous agents.
4. Replace the prices with your contract prices.

## Method

```text
credits per conversation = sum of (count x rate)
billable conversations   = conversations x (1 - licensed share)
monthly credits          = credits per conversation x billable conversations
```

| Feature | Copilot Credits |
| --- | --- |
| Classic answer | 1 each |
| Generative answer | 2 each |
| Agent action | 5 each |
| Tenant graph grounding | 10 each |
| Agent flow actions | 13 per 100 |
| AI tools, basic | 0.1 per 1,000 tokens |
| AI tools, standard | 1.5 per 1,000 tokens |
| AI tools, premium, and reasoning models | 10 per 1,000 billed tokens |
| Content processing | 8 per page |

List prices used as defaults: $0.01 per credit on pay-as-you-go, or $200 per month for a pack of 25,000 credits, billed annually. At those prices a pack costs less than pay-as-you-go once it covers more than 20,000 credits a month.

## Worked example

A support agent handles 900 conversations a day. Each has four classic answers and two generative answers.

- Per conversation: (4 x 1) + (2 x 2) = 8 credits
- Per day: 8 x 900 = 7,200 credits, which matches Microsoft's published example
- Per 30-day month: 216,000 credits
- Pay-as-you-go: $2,160
- Packs only: 9 packs, $1,800
- Eight packs plus 16,000 credits on pay-as-you-go: $1,760

## What it leaves out

- Voice, which is billed per minute
- Agents on the Microsoft Copilot harness, which are billed differently
- Bring-your-own models, Azure services, Dataverse storage, and Power Automate licenses
- Taxes, regional pricing, and pre-purchase plan discounts
- Fair usage limits on licensed use, and computer-using agents, which licensed use doesn't cover

Treat the result as a planning figure. Compare it with actual consumption in the Power Platform admin center after a pilot, and set a monthly limit. Enforcement starts when a tenant reaches 125% of its prepaid capacity, and affected agents stop responding.

## Sources

Last checked: December 2026.

- [Billing rates and management](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-messages-management)
- [Copilot Studio pricing](https://www.microsoft.com/en-us/copilot/pricing/copilot-studio)
- [Copilot Studio Licensing Guide (PDF)](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/bade/documents/products-and-services/en-us/microsoft-365/Copilot-Studio-Licensing-Guide.pdf)
