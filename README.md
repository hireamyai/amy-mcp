<!-- mcp-name: io.github.hireamyai/amy -->
![Hire Amy: run your Shopify email and SMS marketing from Claude, ChatGPT or Cursor](assets/banner.png)

# Hire Amy: email and SMS marketing for Shopify, from your AI assistant

**[Hire Amy](https://hireamy.ai) is an AI email and SMS marketer for Shopify stores.** This is her official MCP server and Claude plugin. Connect it, and Claude, ChatGPT, Cursor or any other MCP client can read your marketing results, plan and approve campaigns, edit automations, and set up email and SMS for a store from nothing.

- **Server address:** `https://app.hireamy.ai/mcp`
- **Sign-in:** OAuth. There is no API key to copy, and you pick what the assistant may do.
- **Privacy:** no tool returns a shopper's name, email address or phone number.
- **Safety:** nothing can be sent right away. Every campaign is booked, and you can cancel it until it goes out.

Amy costs $10 a month, including 2,000 emails and a sending number. After that it is $0.90 per 1,000 emails and $0.009 per text segment. Contacts are never billed. The connector is included. [Get Amy on the Shopify App Store](https://apps.shopify.com/amy).

## What can I ask?

- "How did last week's campaigns do, and what is waiting on me?"
- "Show me what goes out in the next two weeks."
- "How many people haven't ordered in 90 days? Write them an email."
- "Write everything still planned for this month so I can read it."
- "Which ads and pages are bringing new subscribers?"
- "Make Thursday's subject line shorter, then show it to me."
- "Which automations are on, and what does the cart reminder say?"
- "Set up email and SMS for my new store."

## How do I connect it?

### Claude

1. Open **Customize**, then **Connectors**, and add a custom connector.
2. Name it Amy and paste `https://app.hireamy.ai/mcp`.
3. Press **Connect**, pick your store in Shopify, and choose what Claude may do.

[Step-by-step guide for Claude](https://hireamy.ai/ai-assistants/claude/)

### Claude Code

```bash
claude mcp add --transport http amy https://app.hireamy.ai/mcp
```

Then type `/mcp` and sign in. [Guide for Claude Code](https://hireamy.ai/ai-assistants/claude-code/)

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "amy": { "url": "https://app.hireamy.ai/mcp" }
  }
}
```

### ChatGPT and other assistants

There are guides for [ChatGPT](https://hireamy.ai/ai-assistants/chatgpt/), [Cursor](https://hireamy.ai/ai-assistants/cursor/), [VS Code](https://hireamy.ai/ai-assistants/vs-code/), [Gemini CLI](https://hireamy.ai/ai-assistants/gemini-cli/), [Grok](https://hireamy.ai/ai-assistants/grok/), [Perplexity](https://hireamy.ai/ai-assistants/perplexity/) and [more assistants](https://hireamy.ai/ai-assistants/).

A store that does not have Amy yet is taken to Shopify's own install screen first, and then back to the sign-in.

## What can the assistant do?

You choose one of three permissions when you connect. You can remove the connection at any time in Amy, under Settings, then Integrations.

| Permission | What it allows |
|---|---|
| **View only** | Read results, campaigns, the calendar, drafts, automations, audience sizes, the signup popup and where signups come from |
| **View and approve** | Also plan, write and rewrite sends, and approve, move, skip, book, cancel or stop them |
| **View, approve and set up** | Also business details, offers, the sending domain, automations, store credit, the brand, the signup popup, and going live |

<details>
<summary><strong>All 57 tools</strong></summary>

| Tool | What it does | Permission |
|---|---|---|
| `get_store_status` | Whether sending is live, what needs attention, list size, daily limits and plan usage | View only |
| `get_performance` | Email and text results over 7, 30 or 90 days: revenue, orders, opens, clicks, automations, deliverability and list growth | View only |
| `list_campaigns` | Every campaign with its status, date and a one-line result | View only |
| `get_campaign` | One campaign’s copy, offer and full results | View only |
| `get_calendar` | The month’s plan: Amy’s recommended sends and your own campaigns | View only |
| `get_calendar_send` | One planned send: copy, offer, products, time and who it reaches | View only |
| `list_drafts` | Drafts waiting for a decision, with their copy | View only |
| `list_automations` | Every automated email and text, and whether it is on | View only |
| `get_automation` | One automation in full, and which settings can be changed | View only |
| `get_store_credit` | Whether buyers get store credit after an order, how much and for how long | View only |
| `get_audience` | Audience groups, what each means and its size | View only |
| `count_campaign_audience` | How many people a campaign would reach, and why anyone is left out | View only |
| `get_signup_popup_stats` | Times shown, contacts collected and rates, by page and device | View only |
| `get_setup_steps` | The setup guide: what is done and what is left | View only |
| `list_stores` | The stores this connection can work on | View only |
| `connect_store` | Add another of your stores, with a one-time code you make in Amy | View only |
| `get_signup_popup` | The signup popup in full: words, look, offer, and when and where it shows | View only |
| `get_brand` | The brand Amy writes with: voice, words to avoid, logo, color and website | View only |
| `get_signup_sources` | How many new subscribers each channel, campaign, keyword or page brought | View only |
| `list_recent_signups` | Recent signups one by one, flagged if they look fake. No name, address or number | View only |
| `draft_campaign` | Write a new email or text campaign, or use your exact words | View and approve |
| `change_draft` | Change a draft’s audience or subject line | View and approve |
| `write_calendar_draft` | Write the copy for a planned send | View and approve |
| `rethink_calendar_send` | Replace a planned send with a different idea | View and approve |
| `revise_draft` | Rewrite a draft from a plain instruction | View and approve |
| `approve_calendar_send` | Approve a planned send, which books it | View and approve |
| `approve_draft` | Approve a draft | View and approve |
| `schedule_campaign` | Book an approved campaign, or move one | View and approve |
| `move_calendar_send` | Move a planned send to another day or time | View and approve |
| `skip_calendar_send` | Skip a planned send | View and approve |
| `cancel_campaign` | Cancel a booked campaign before it goes out | View and approve |
| `plan_calendar_send` | Add an email or text to a day on the calendar | View and approve |
| `direct_calendar_send` | Tell Amy what a planned send should say, and have her write it | View and approve |
| `restore_calendar_send` | Put back a send you skipped, while its day is still ahead | View and approve |
| `write_calendar_month` | Write every unwritten send in a month, so you can read them together | View and approve |
| `change_send_options` | Change a send’s offer, look, products or picture before it is approved | View and approve |
| `dismiss_draft` | Take a draft you will not use off the list | View and approve |
| `email_me_this_draft` | Email a draft to the store owner’s own address | View and approve |
| `stop_campaign` | Stop the rest of a campaign that goes out over several days | View and approve |
| `ask_support` | Ask Hire Amy a question or report a problem | View and approve |
| `set_business_details` | Store name, mailing address, reply-to address and owner’s first name | View, approve and set up |
| `set_offers` | The discounts Amy may use | View, approve and set up |
| `add_email_domain` | Start a sending domain and get its DNS records | View, approve and set up |
| `check_email_domain` | Check whether the domain is verified | View, approve and set up |
| `switch_automation` | Turn an automation on or off | View, approve and set up |
| `edit_automation` | Change an automation’s copy or timing, with a preview first | View, approve and set up |
| `set_store_credit` | Change store credit after an order, with a preview first | View, approve and set up |
| `switch_signup_popup` | Turn the signup popup on or off | View, approve and set up |
| `start_sending` | The last setup step: switch sending on | View, approve and set up |
| `edit_signup_popup` | Change the popup’s words, look or offer, with a preview first | View, approve and set up |
| `set_popup_offer_test` | Test the popup’s offer against others you have approved | View, approve and set up |
| `set_brand` | Set the logo, color, voice and words to avoid, with a preview first | View, approve and set up |
| `remove_signups` | Stop marketing email to fake signups, with a preview first. Buyers are kept | View, approve and set up |
| `set_automation_options` | Change an automation’s offer, look and which emails it sends, with a preview first | View, approve and set up |
| `switch_back_in_stock` | Turn back-in-stock emails on or off | View, approve and set up |
| `set_full_audience` | While a domain warms up, send to engaged people or the whole list, with a preview first | View, approve and set up |
| `set_amy_emails` | Choose which emails Amy sends the store owner | View, approve and set up |
</details>

Every tool carries a title and hints that say whether it only reads or can change something, so your assistant knows when to ask you.

## What is in the Claude plugin?

The plugin adds the Amy connector and three skills. Skills are written instructions that show Claude how to do a job well.

| Skill | What it does |
|---|---|
| `weekly-review` | Reads the week's results and lists the decisions waiting on you |
| `plan-campaign` | Takes a campaign from idea to a booked send, with your yes before it is booked |
| `set-up-store` | Walks a store from a new install to live, one step at a time |

To install it in Claude Code:

```
/plugin marketplace add hireamyai/amy-mcp
/plugin install hire-amy@hire-amy
```

The plugin runs no code on your computer, has no hooks, and collects nothing. It connects to one address, `https://app.hireamy.ai/mcp`, which you sign in to yourself.

## Questions

### Is this the official Hire Amy MCP server?

Yes. It is run by Hire Amy (MissionCute, LLC) and listed in the official MCP Registry as `io.github.hireamyai/amy`.

### Do I need to host or install anything?

No. The server is hosted by Hire Amy. This repository holds the plugin, its skills and the documentation. Amy's own source code is not here.

### Can the assistant email my customers without asking me?

It has no tool that sends a campaign right away. The only instant email is a draft sent to your own address. A campaign is approved for a day and time, and can be cancelled until then. Changes to automations, store credit, the popup and the brand show a preview before they save. Turning Amy on for the first time is its own step, called `start_sending`.

### Does it work without Shopify?

Amy runs on Shopify today. Stores on other platforms can join the list at [hireamy.ai](https://hireamy.ai).

### How is it different from connecting a database or a reporting tool?

Amy does the marketing as well as reporting on it. She plans a month of campaigns, writes 12 automations from your catalog, tests subject lines and warms up your sending domain. The assistant is another way to work with her. [See how Amy compares with Klaviyo](https://hireamy.ai/alternatives/klaviyo/).

## Help and policies

- Support: [help@hireamy.ai](mailto:help@hireamy.ai)
- [Documentation](https://hireamy.ai/ai-assistants/) · [Privacy policy](https://hireamy.ai/privacy.html) · [Terms](https://hireamy.ai/terms.html) · [Data processing agreement](https://hireamy.ai/dpa.html)
- Security reports: see [SECURITY.md](SECURITY.md)
- For AI agents: [hireamy.ai/llms.txt](https://hireamy.ai/llms.txt)

The plugin and documentation in this repository are under the [MIT license](LICENSE). The Amy service is covered by its [terms](https://hireamy.ai/terms.html).
