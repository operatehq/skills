# Skills

Skills from [Operate](https://operate.so) for running sales with coding agents like Claude Code. They work with whatever CRM your agent can reach.

## Update deal status

Writes a deal's status: what happened last and what happens next, in two sentences, pulled from your call notes, meetings and open tasks. Dated, named, 30 to 40 words, and never a vague "keep pushing". It always gives you copyable text and saves it to your CRM when it can: Operate, HubSpot, Salesforce, Attio, Pipedrive or any CRM your agent has tools for. It can also move a deal to a new stage or close it with a reason.

Ask your agent:

```text
update Acme's status after Tuesday's call
write a status for Globex
what's the status on Initech after this morning's demo?
```

And get a two-sentence status anyone can read at a glance:

```text
Dec 8: Sam met Jordan Lee (VP Sales) and Priya at Acme in person and demoed the product; they want to explore a design partnership. Next: nothing booked with Acme yet; Sam to introduce Alex by Dec 13 to scope it.
```

### What a good status looks like

Two sentences, about 30 to 40 words. Anything longer goes in notes.

**Template**

> [Date]: [what happened, with whom, and what changed or was decided]. Next: [customer step, owner, date] *or* Nothing scheduled; [what it takes to get one].

**Good**

> Dec 9: Priya (VP Ops) confirmed the POC met their routing goal and asked for pricing for 40 seats. Next: pricing review with Priya and their CFO on Dec 16.

> Nov 28: demo to the support team went well, but no economic buyer has been identified. Nothing scheduled; need Dan to ask Marco who signs off on tooling spend.

**Bad**

> Deal is progressing well. Sent follow-up email and deck. Will continue to engage stakeholders and drive toward close this quarter.

The bad one is all seller activity and judgment. It has no date, no customer decision and no agreed next step.

### Install

```sh
npx skills add operatehq/skills --skill update-deal-status
```

[Read the skill](update-deal-status/SKILL.md)
