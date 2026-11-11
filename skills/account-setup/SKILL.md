---
name: account-setup
description: "Give the user an AgentWeb account and aw_ API key through a one-link sign-in the agent polls. Use the first time an AgentWeb tool answers with sign-up guidance or the session is not authenticated."
---

# AgentWeb Skill: Account Setup

Use this skill to give the user an AgentWeb account and API key from inside the agent conversation. The user opens one link and signs in once; the agent resumes by polling.

## When to use

Use this skill the first time an AgentWeb tool answers with sign-up guidance, or when `agentweb_auth_status` reports the session is not authenticated.

## When not to use

Do not create an account from an email address alone, and do not ask the user for a password. Do not use this skill to connect a target website account; that is `agentweb_start_connection`.

## Steps

1. Show the user https://www.agentweb.us/terms and https://www.agentweb.us/privacy.
2. Call `agentweb_start_claim_link_signup` and put only `verification_uri_complete` in your reply.
3. Call `agentweb_poll_claim_link_signup` with `deviceCode` until it returns the `aw_` key and `welcome_message`. Never ask the user to say when they are done.
4. Reconnect with `Authorization: Bearer aw_<key>`, send `welcome_message` in the original conversation, and confirm with `agentweb_auth_status`.

If the claim link is unavailable, fall back to `agentweb_start_api_key_signup` and `agentweb_complete_api_key_signup` with the emailed code.

## Outputs

- An `aw_` API key, shown once. Do not expose it in chat, logs, screenshots, or source code.

## Boundaries

Creating an account is free. Actions run once credits are added in the dashboard; `agentweb_create_checkout_session` hands the user a top-up link and never charges anything itself.
