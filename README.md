# Skills

Skills from [Operate](https://operate.so) for running sales with coding agents like Claude Code. They work with whatever CRM your agent can reach.

## Examples

Ask your agent:

```text
update Acme's status after Tuesday's call
write a status for Globex
what's the status on Initech after this morning's demo?
```

And get a two-sentence status anyone can read at a glance, ready to copy or saved to your CRM:

```text
Dec 8: Sam met Jordan Lee (VP Sales) and Priya at Acme in person and demoed the product; they want to explore a design partnership. Next: nothing booked with Acme yet; Sam to introduce Alex by Dec 13 to scope it.
```

## Update deal status

Writes a deal's status: what happened last and what happens next, in two sentences, pulled from your call notes, meetings and open tasks. Dated, named, under 40 words, and never a vague "keep pushing". It always gives you copyable text and saves it to your CRM when it can: Operate, HubSpot, Salesforce, Attio, Pipedrive or any CRM your agent has tools for. It can also move a deal to a new stage or close it with a reason.

```sh
npx skills add operatehq/skills --skill update-deal-status
```

[Read the skill](update-deal-status/SKILL.md)
