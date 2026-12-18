# Jira Automations

Automation rules for Jira Service Management, each documented so it can be rebuilt from the page alone. Copy [`_template.md`](./_template.md) for every new rule.

| Rule | Purpose | Status |
| --- | --- | --- |
| Auto-acknowledge new requests | Comment on the customer's request when it is created | Planned |
| Escalate unassigned requests | Notify the team lead if a request has no assignee after a set time | Planned |
| Auto-close resolved requests | Close requests that stay resolved with no customer reply | Planned |
| Review stale knowledge articles | Remind article owners to review pages that have not been updated | Planned |

Where to build a rule: project > **Space settings > Automation** (or **Jira > Settings > System > Global automation** for site-wide rules).

Status values: Planned, Built, Tested.
