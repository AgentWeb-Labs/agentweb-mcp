# Examples

Prompts a user can give an agent that has the AgentWeb connector attached, the tools the agent calls, and what comes back. Which sites and actions are available changes over time; `list_actions` returns the current catalog.

## 1. Search a store

> Find IKEA desks under $300.

- `find_actions` with the task in plain words returns the matching site and action, its parameters and a ready `execute` call.
- `execute` runs it.

Result: a typed list of products with name, price, link and image, plus the action's verification state. Nothing is purchased; this is a read.

## 2. Read a public page

> Summarize https://example.com/pricing for me.

- `read_page` with the URL.

Result: clean page text, links, forms and metadata the agent can summarize from. No account on the site is needed.

## 3. Act on the user's own account

> Reply to my most recent LinkedIn conversation and say I'm free on Thursday.

- `agentweb_connection_status` checks whether the user's LinkedIn account is connected. If not, `agentweb_start_connection` returns a link for the user to open, and `agentweb_poll_connection` waits for them to finish.
- The agent summarizes what it is about to send and asks the user to confirm.
- `run` (or `find_actions` then `execute`) sends the reply.

Result: status, verification state and a receipt for the sent message. This is a write: the agent confirms with the user first and calls the action once.

## 4. Ask for a site that is not supported yet

> Check availability at my local climbing gym's booking site.

- `find_actions` finds no supported action for that site.
- `request_map` with the domain and what the user wants to do there returns a request id.
- `agentweb_map_status` reports progress; the user is also emailed when the site is live.

Result: the agent tells the user plainly that the site is not supported yet and that it has been requested. A requested site is not guaranteed.

## 5. Check balance and add credits

> How many AgentWeb credits do I have left?

- `get_usage` returns the balance and the price of one completed action.
- If the user wants more, `agentweb_create_checkout_session` returns a link to add a credit block. The tool hands over a link and never charges anything itself.

Result: the balance in credits and dollars, and, if asked for, a top-up link the user opens.
