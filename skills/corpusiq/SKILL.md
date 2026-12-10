---
name: corpusiq
description: Answer business questions from connected tools with cited sources.
---

# CorpusIQ

CorpusIQ answers one business question using the tools the user has already connected, and
cites the source behind every number. Retrieval is read-only: CorpusIQ reads from a service and
never writes to it. Nothing is stored beyond the answer.

## When to use it

Reach for these tools when the question spans more than one system, or when the user needs a
number they can defend:

- "How did revenue and ad spend move last month, and which channel paid back?"
- "Which pages earn traffic but no signups?"
- "What is our cash position after open invoices and refunds?"
- "Summarise customer health before a renewal call."

Do not reach for it when the user asks for one obvious lookup in one system that its own tool
already answers directly.

## How to call it

1. Start with `ask_corpusiq` for anything financial or cross-source. It selects a supported
   runbook, checks prerequisites, then executes a fixed read-only allowlist and returns the
   answer, the evidence and warnings.
2. Use `get_connector_status` or `resolve_connector` when the user needs to know what is
   connected before trusting an answer.
3. Use a connector tool directly (`quickbooks_connector`, `stripe_connector`, `ga4_connector`,
   `search_console_connector`, `shopify_dashboard`, and similar) for a single-source question.
4. Use `list_runbooks` and `run_runbook` for a named, repeatable analysis.
5. `dashboard_render` and `chart_render` turn the result into a visual the user can screenshot.

## Rules that keep answers trustworthy

- Report the answer with its citations. If a source is missing or a connector is not authorised,
  say which one, and do not estimate around it.
- Never present a number the tools did not return. No interpolation, no plausible fill.
- If two sources disagree, show both values and both sources rather than picking one.
- A failed connector is a fact to report, not a gap to paper over.

## Setup the user may need

- An account at https://www.corpusiq.io (30-day trial, no credit card).
- Authorising each connector once, through the provider's own read-only OAuth screen.
- An MCP client token, issued from the CorpusIQ MCP page and presented to the server as a
  bearer token. The server publishes OAuth metadata at
  `https://mcp2.corpusiq.io/.well-known/oauth-protected-resource`.

## Scope

CorpusIQ is not an accounting, tax or legal adviser. It retrieves and explains what the
connected systems hold. Decisions remain with the user.
