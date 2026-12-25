---
name: set-up-store
description: Set up email and SMS marketing for a Shopify store with Amy, from a new install to live. Use when the merchant wants to start email or text marketing, finish setting Amy up, connect a sending domain, turn automations on, or move from another email platform.
---

# Set up a store

Walk the store from where it is to live, one step at a time.

## Before the first change

1. `get_store_status`. Say the store's name and web address and check it is the right store.
2. If the set-up tools are missing, the connection was allowed only to view or approve. The merchant connects again and picks **View, approve and set up**.

## The loop

Call `get_setup_steps`. For the first step that is not done:

- **It names a tool**: gather what the tool needs, say what will change, and use it.
- **It gives a link**: only the merchant can do this one. Send the link and say in a sentence what to press.

Then call `get_setup_steps` again. Repeat until nothing is left. Ask for one thing at a time.

## What each tool is for

| Step | Tool |
|---|---|
| Store name, mailing address, reply-to | `set_business_details` |
| Discounts Amy may use | `set_offers` |
| Sending domain and its DNS records | `add_email_domain`, `check_email_domain` |
| Automations | `list_automations`, `get_automation`, `switch_automation`, `edit_automation` |
| Logo, color and voice | `get_brand`, `set_brand` |
| Signup popup | `get_signup_popup`, `edit_signup_popup`, `switch_signup_popup` |

## Take care with

- **Facts**: ask for the mailing address, offers and domain. Do not guess them.
- **The sending domain**: use a subdomain that nothing else sends from. DNS changes can take a few hours, so carry on with other steps while waiting.
- **How the list was collected**: the merchant confirms this in Amy. It is their word, so nobody can answer it for them.
- **Edits to automations, store credit, the brand and the popup**: the first call only shows a preview. Show it, get a yes, then save with the code it gave.

## Going live

When every step is done, say what will start: which automations are on, and that they reach real shoppers. Ask for a clear yes, then `start_sending`. Finish with what happens next and where to see it.
