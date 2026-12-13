# Skills

Skills from [Operate](https://operate.so) for running sales with coding agents like Claude Code. They work with whatever CRM your agent can reach.

## Examples

Ask your agent:

```text
update Acme's status after Tuesday's call
move Acme to Proposal
Globex is closed won
mark Initech lost, they went with HubSpot
```

And get a status anyone can read at a glance, ready to copy or saved to your CRM:

```text
Dec 8: Sam met Jordan Lee (VP Sales) and Priya at Acme in person and demoed the product; they want to explore a design partnership. Next: nothing booked with Acme yet; Sam to introduce Alex by Dec 13 to scope it.
```

## Update deal status

Moves a deal to a new stage, closes it as won or lost with a real reason, or writes its Deal status: two sentences on what happened last and what happens next, pulled from your call notes. Works with Operate, HubSpot, Salesforce, Attio, Pipedrive or any CRM your agent has tools for. It always gives you the status as copyable text and writes it to the CRM when it can.

```sh
npx skills add operatehq/skills --skill update-deal-status
```

[Read the skill](update-deal-status/SKILL.md)
