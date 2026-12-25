---
name: plan-campaign
description: Plan, write, check and book an email or SMS campaign for a Shopify store with Amy. Use when the merchant wants to send a campaign, promote a sale or product, win back past buyers, change what is on the calendar, or approve what Amy has written.
---

# Plan a campaign

Take a campaign from an idea to a booked send, with the merchant's yes before anything is booked.

## 1. See what is already planned

Call `get_calendar` for the month. If a send already covers the idea, work on that one instead of adding another. Point out a marketing email already booked for the day before or after, so the merchant can decide whether two in a row is too many.

## 2. Settle who and what

- **Who**: `count_campaign_audience` gives the size of a group before anything is written. Say the number. If it is zero, stop and say why.
- **What**: one message and one reason to click. Ask about the offer when the merchant has not named one. Never make up a discount, a deadline or a product.

## 3. Write it

- For a send on the calendar: `write_calendar_draft`, then `get_calendar_send`.
- For a day with nothing on it: `plan_calendar_send`, then `direct_calendar_send` with what it is about.
- For a new campaign: `draft_campaign` with the goal. Pass `body` only when the merchant has given exact words.
- For changes: `revise_draft` with the merchant's own instruction, or `change_draft` for the subject line or audience. `change_send_options` changes the offer, look, products or picture.
- For a different idea on the same day: `rethink_calendar_send` with notes on what was wrong.

## 4. Show it, then ask

Show the subject line, the copy, who it reaches and when it goes out. `email_me_this_draft` puts it in the owner's own inbox if they want to see it there. Then ask for a yes. Approval of one send is not approval of the next.

## 5. Book it

- A calendar send: `approve_calendar_send`.
- A new draft: `approve_draft`, then `schedule_campaign` with the day and time in the store's own time zone.

Finish by saying what is booked, for when, and that `cancel_campaign` can still stop it until it goes out.

## When Amy says no

Amy checks every campaign for false claims, offers that do not match, consent and texting hours. Pass her reason on in her words, fix what she names, and try again. Do not look for a way around it.
