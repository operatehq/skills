---
name: update-deal-status
description: Move one of my deals to a new stage, close it as won, lost or canceled with a reason, or write its Deal status (the two-sentence "what happened last, what's next" update), in whatever CRM is connected (Operate, HubSpot, Salesforce, Attio, Pipedrive or another). Use when I say a deal moved, advanced, slipped, closed, was won or lost, or ask to "update the status", "write a status" or "move" a deal, e.g. "move Acme to Proposal", "Globex is closed won", "mark Initech lost, they went with HubSpot", "update Umbrella's status after Tuesday's call".
---

# Update deal status

Two jobs. A **stage change** moves the deal through the pipeline. A **Deal status** is the short written update a rep or manager reads on the deal. "Update the status" can mean either: if I named a stage or an outcome, change the stage; if I described a call or what's next, write the Deal status; if both, do both.

## 0. Pick the CRM

Work in the CRM where the deal lives. Find which CRM tools this session has (ToolSearch with the CRM's name, e.g. "operate deal", "hubspot crm", "salesforce opportunity", "attio record", "pipedrive deal") and load what you need in one call.

- One CRM connected: use it.
- Several: use the one I named, else the one where the deal search finds it. If it's in more than one, ask which is the source of truth.
- None: say which CRMs you looked for and stop. Don't fall back to the browser.

Map each step below to that CRM's own tools and fields. The concepts are the same everywhere:

| Concept | Operate | HubSpot | Salesforce | Attio | Pipedrive |
| --- | --- | --- | --- | --- | --- |
| Find deal | `search_deals`, `get_deal` | `search_crm_objects` on deals | Opportunity query by Name or Account | search the Deals object | deal search |
| Stages | `list_deal_stages` | the pipeline's stages (`dealstage`) | `StageName` picklist | the Deals `stage` status values | the pipeline's stages (`stage_id`) |
| Close won/lost | `close_deal` with `reason` (leave `open_next_steps` at `keep`) | closed won/lost `dealstage` + `closed_won_reason` / `closed_lost_reason` | Closed Won/Lost stage + the team's loss reason field | won/lost stage + the team's reason attribute | `status` won/lost + `lost_reason` |
| Deal status | plan Status (`current_focus`), then Post update | `hs_next_step` or the team's status property | `NextStep` (255 chars) or the team's status field | the team's status or next step attribute | the team's status field, else a pinned note |
| Note, follow-up | `create_comment`, `create_task` with `deal_id` | note, task (`manage_crm_objects`) | Task, Chatter post | note, task | note, activity |
| Conflict guard | `expected_revision` = `updated_at` | re-read before writing | re-read `LastModifiedDate` | re-read before writing | re-read `update_time` |

Any other CRM (Close, Copper, Zoho, a custom one): find the same six things in its tools before you write anything. Field names above are the usual defaults; teams rename and add their own, so read the deal's fields or the properties list once and prefer what the team actually fills in.

If the CRM has no obvious status field, ask me once which field the team uses. Never create a new field or property.

## 1. Find the deal

1. Identify me in the CRM (Operate `get_me`, the HubSpot owner, the Salesforce user) so "my deals" resolves.
2. Search by the company or deal name I gave.
   - One match: use it.
   - Several: prefer the one I own. If still more than one, list them (name or id, company, owner, amount) and ask.
   - None: say so and ask. Never create a deal here.
3. Read the deal. Keep its stage, owner and last-modified value.

## 2. Change the stage

Read the stage list every time; never hardcode stage ids. Match what I said, case-insensitive: won, closed, signed → closed won; lost, dead → closed lost; canceled → canceled, if the CRM has it. If it doesn't clearly match one stage, list them and ask. If the deal is already there, say so and stop.

- **Won or lost:** use the CRM's close action or closed stage, with a reason that says what decided it, and for a loss who or what it went to (a named competitor, doing nothing, poor fit, timing). "Lost" or "went dark" is too thin. If I gave no reason, ask before closing; don't invent one. Set amount only if I gave one. On a loss to timing where they said when to come back, offer a dated revisit task.
- **Any other stage (including reopening a closed deal):** change only the stage, guarded by the last-modified value. On a conflict, re-read, tell me what changed, and retry only if the move is still needed. Record a reason I gave as a note; if I gave none, offer once to add a note and a dated follow-up. Don't create either without my yes.

Confirm in one or two lines: deal, old stage → new stage, notes or tasks created, and the deal link.

Several deals at once ("Acme to Demo, Globex lost to Salesforce"): resolve all of them, show the planned moves in a short table, and apply them after one confirmation.

## 3. Write the Deal status

The test: someone glancing at the pipeline learns what happened last and what happens next, in two sentences, without opening the deal.

### Gather

1. The current status field and, where the CRM keeps them, earlier status posts.
2. The latest customer interaction: what I told you, then whichever call notes or transcript tool is connected (Granola, Gong, the CRM's own meetings), then open tasks on the deal.
3. Who was there. Call notes can miss people; the calendar invite usually doesn't.
4. Today's date, before calling anything overdue or upcoming.

If a recording stops before the wrap-up, say so: there may be an agreed next step it missed. If nothing has changed since the last status, say so and don't write a new one.

### Rules

- **Sentence 1, what happened last.** The most recent customer event, its date and who was there, e.g. "Dec 8: Sam met Jordan and Priya in person and demoed the product."
- **Sentence 2, what's next.** A step the customer agreed to, with an owner and a date, e.g. "Next: scope call with Jordan on Dec 18." If nothing is booked, say so: "Nothing booked yet; Sam to introduce Alex by Dec 13." Never leave the next step implied.
- **Customer actions, not internal intent.** "Check follow-ups", "keep pushing", "coordinating" aren't next steps. Interest and internal targets aren't commitments.
- **Absolute dates.** "Dec 18", never "Fri", "next week" or "by Fri, 18". Weekdays go stale the moment the week turns.
- **Name people**, with their role when you know it, and the decision or blocker if there is one.
- **Health must match the words**, if the CRM tracks health. At risk or Off track says why (no next step, a slipped date, a missing buyer).
- **Short.** 30 to 40 words, 60 at most. Respect the field's own limit (Salesforce `NextStep` is 255 characters). History and caveats go in notes.
- **Plain text.** No interpuncts or symbol separators, no internal shorthand the customer wouldn't use.

### Bad and good

Bad: "Pilot invoice paid. Chris helping coordinate Taylor for scope chat by Fri, 18." No date on the payment, "by Fri, 18" is ambiguous, and coordinating isn't a booked step.

Good: "Dec 8: Sam met Jordan Lee (VP Sales) and Priya at Acme in person and demoed the product; they want to explore a design partnership. Next: nothing booked with Acme yet; Sam to introduce Alex by Dec 13 to scope it."

### Save and confirm

1. Show me the draft, the health you'd pick if the CRM has one, and anything you couldn't verify. Point out mismatches you spot on the record (wrong owner, stale plan text) without fixing them.
2. Always give the final status as copyable text: the status alone in a fenced code block, nothing else in it, followed by the deal link. Do this whether or not the CRM write works, so I can paste it anywhere.
3. On my yes, also write it to the status field if the CRM's tools can, guarded by the last-modified value. If they can't, say so in one line and stop at the copyable text; don't try another route (browser, raw API). Operate can't today: its MCP has no tool to publish a status post or edit an existing shared deal plan, so for Operate always hand me the text to paste into Status and Post update.
4. When I say it's done, or after a write you made, re-read the deal and confirm exactly what's there: the text, health, who saved it and when. If the CRM separates a saved field from a published post (Operate's plan Status vs Post update), say which one happened.

Don't change health, confidence, owner or other fields without my yes.
