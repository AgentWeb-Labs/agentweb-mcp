---
name: web-actions
description: "Complete a real action on a supported website with structured output and verification. Use when the user asks for something done on a website and find_actions confirms AgentWeb supports the site and action."
---

# AgentWeb Skill: Web Actions

Use AgentWeb to complete a real action on a supported website for the user: search, order, book, submit, or read their account, with structured output and verification instead of browser steps.

## When to use

Use this skill when the user asks for something done on a website and AgentWeb supports that site and action.

## When not to use

Do not use this skill for raw browser control, for sites and actions AgentWeb does not support, or where a first-party API already covers the full task. Never substitute browser automation for a failed or unsupported AgentWeb action.

## Steps

1. Call `find_actions` with the task in plain words. It returns the supported site and action, its params, and a ready `execute` call. `run` does a whole task in one call.
2. If the action runs as the user's site account, connect it with `agentweb_start_connection`, put the returned link in your reply, and poll `agentweb_poll_connection`.
3. Before a paid, irreversible, or externally visible action, summarize the inputs and get the user's approval.
4. Call `execute` once and report the returned status, verification, and receipt. Do not infer success from an accepted request.

## Inputs

- AgentWeb `aw_` API key (see the account-setup skill).
- The task in plain words, or a domain, action, and params.

## Outputs

- Typed JSON result with status, verification state, credits charged, and a support id.

## Boundaries

One completed action costs one credit ($0.01 on pay as you go); failed actions are refunded. Do not send credentials, card numbers, or unrelated private page contents to AgentWeb.
