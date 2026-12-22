---
name: account-setup
description: "Give the user an AgentWeb account through a one-link sign-in the agent polls. Use the first time an AgentWeb tool answers with sign-up guidance or the session is not authenticated."
---

# AgentWeb Skill: Account Setup

Use this skill to give the user an AgentWeb account from inside the agent conversation. The user opens one link and signs in once; the agent resumes by polling.

## When to use

Use this skill the first time an AgentWeb tool answers with sign-up guidance, or when `agentweb_auth_status` reports the session is not authenticated.

## When not to use

Do not create an account from an email address alone, and do not ask the user for a password. Do not use this skill to connect a target website account; that is `agentweb_start_connection`.

## Steps

1. Show the user https://www.agentweb.us/terms and https://www.agentweb.us/privacy.
2. Call `agentweb_start_claim_link_signup` and put only `verification_uri_complete` in your reply.
3. Call `agentweb_poll_claim_link_signup` with `deviceCode` until it completes. Never ask the user to say when they are done.
4. Follow the result:
   - For a session claim that authorizes the existing MCP/OAuth session, send `welcome_message` in the original conversation and confirm with `agentweb_auth_status`.
   - For a result that provides an API key, treat the key as a credential for a manually configured MCP client. Do not print, log, screenshot, or ask the user to paste it into chat. Follow the MCP client's supported secure credential/configuration flow, then reconnect outside the tool-call conversation and confirm with `agentweb_auth_status`.
   - Do not claim that MCP tools can change the current HTTP `Authorization` header or that an agent can reconnect the MCP client itself.

If the claim link is unavailable, fall back to `agentweb_start_api_key_signup` and `agentweb_complete_api_key_signup` with the emailed code.

## Outputs

- Normally, account setup should complete through the authenticated MCP session. If the supported API-key flow returns an `aw_` key, the credential must remain outside chat, logs, screenshots, and source code.

## Boundaries

Creating an account is free. Actions run once credits are added in the dashboard; `agentweb_create_checkout_session` hands the user a top-up link and never charges anything itself.
