---
name: weekly-review
description: Review how a Shopify store's email and SMS marketing did and what needs a decision, using Amy. Use when the merchant asks how their marketing is doing, what their emails or texts earned, what changed since last week, or what is waiting on them.
---

# Weekly marketing review

Give the merchant a short, honest read of the last week and the few decisions waiting on them.

## Gather

1. `get_store_status`: the store's name, whether sending is live, and anything that needs attention.
2. `get_performance` with `days: 7` and `compare_to_previous_period: true`.
3. `list_campaigns`, then `get_campaign` for the sends that went out in the week.
4. `get_calendar`: what goes out in the next seven days, and which sends are still waiting for approval.
5. `list_drafts`: drafts nobody has decided on.
6. `get_signup_sources`: what brought new subscribers.

If more than one store is connected, name the store in every call and in the answer.

## Write it up

Lead with one sentence that answers "how did we do?". Then:

- **What earned**: revenue by email and by text, against the week before. Name the best campaign and the best automation.
- **What to look at**: only things the numbers show, such as unsubscribes up or a campaign few people opened.
- **Waiting on you**: each send or draft that needs a yes, with its day and subject line.

## Keep it honest

- Quote Amy's numbers as she gives them. A figure she leaves out is "not enough data yet", not zero.
- A small number of sends proves little. Say so before drawing a conclusion from it.
- Two campaigns that differ in audience, day and offer are not a test of any one of those.
- Approve nothing during a review. Offer to open the drafts next.
