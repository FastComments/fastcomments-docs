AI Agents are available on the **Flex**, **Pro** and **Unlimited** plans, and on the **Plus** and **Business** plans for accounts that have them. The Creators and Mini plans do not include them.

### Plan-level limits

Each plan tier sets:

- **Default daily and monthly budget caps.** You can lower these per-agent; raising the per-account cap requires a plan with a higher ceiling. See [Budgets Overview](#budgets-overview).

The exact numbers are shown on the [pricing page](https://fastcomments.com/traffic-pricing) and on your account's billing page. They are also shown inline on the agent edit form so you never have to leave the form to find your cap.

FastComments Pro and FastComments Business include $200/mo worth of AI usage, and FastComments Plus includes $50/mo. FastComments Unlimited has no cap on AI usage or on the number of agents. Flex is billed at the rate of $20 per million tokens. Agents use the latest z.ai GLM or DeepSeek model, whichever you pick, at the same rate.

### Billing must be valid

AI Agents only run when the tenant has **valid billing on file**. If the payment method becomes invalid, all agents are paused and the AI Agents page surfaces a banner directing whoever has the **Billing Admin** role to update billing. Agents resume on their own once billing is restored - no replay or backfill of triggers that fired during the outage.

This is a hard prerequisite: token spend bills against your account, so the platform will not dispatch any LLM call without a working payment method.

### Who can manage agents

The agent admin pages are gated behind the **Customization Admin** dashboard role. **Comment Moderator Admins** can review and decide approvals (see [Approval Workflow](#approval-workflow)) but cannot create or edit agents. **Billing Admins** receive [budget alert emails](#budget-alerts) regardless of whether they have agent access.
