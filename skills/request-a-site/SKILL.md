---
name: request-a-site
description: "Ask AgentWeb to learn a website it does not support yet and follow the request to deployment. Use when find_actions or list_actions finds no supported site or action for the task."
---

# AgentWeb Skill: Request a Site

Use this skill when the user needs a website AgentWeb does not support yet. AgentWeb learns the site and publishes its actions, usually within minutes.

## When to use

Use this skill when `find_actions` or `list_actions` finds no supported site or action for the user's task.

## When not to use

Do not request a site the user has no right to use, and do not fall back to browser automation while the request is pending.

## Steps

1. Call `request_map` with the domain and what the user wants to do there. Tell the user plainly that the site is not supported yet and that you asked for it.
2. Poll `agentweb_map_status` with the returned request id. The user is also emailed when the site is live.
3. When the status is deployed, call `find_actions` again and continue the task.

## Outputs

- A request id, and per request its status with a one-line next step. Deployed means the site's actions are live.

## Boundaries

A requested site is not guaranteed. If a request fails, explain the limitation instead of improvising another route.
