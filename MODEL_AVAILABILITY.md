# Model availability — local owner-managed snapshot

Catalog checked: 2026-12-05. Personal quota snapshot: not yet checked. Record quota observation times per provider or pool in the quota log below.

Scope: text/code generation, reasoning, planning and review. This file is local, mutable and Git-ignored. It describes available options, not permission to launch another agent or disclose data. Additional AI spending: **$0** (existing ChatGPT Plus subscription and authorized free tiers only).

## 1. Current availability

Update `Status`, remaining quotas and reset times before a work session. `READY` = confirmed usable; `LIMITED` = usable with scarce capacity; `EXHAUSTED` = quota depleted; `UNAVAILABLE` = no access; `UNKNOWN` = not checked. Catalog inclusion does not establish account access. UNKNOWN is neutral: it means availability or quota has not been checked, not that the model is unavailable. UNKNOWN models remain eligible for recommendations under the normal selection rules, but actual access and capacity are unconfirmed.

### Codex — ChatGPT Plus

| Shared allowance | Remaining | Reset |
| --- | --- | --- |
| 5-hour usage | UNKNOWN | UNKNOWN |
| Weekly usage | UNKNOWN | UNKNOWN |
| Other model-specific limits, if displayed | UNKNOWN | UNKNOWN |

| Model | Model ID | Reasoning effort | Status | Typical use |
| --- | --- | --- | --- | --- |
| GPT-6.2 Astra | `gpt-6.2-astra` | low, medium, high, xhigh; max/ultra if offered | UNKNOWN | Difficult architecture, debugging, high-risk analysis |
| GPT-6.2 Sol | `gpt-6.2-sol` | low, medium, high, xhigh; max/ultra if offered | UNKNOWN | Default engineering, implementation, review |
| GPT-6.1 Terra | `gpt-6.1-terra` | low, medium, high, xhigh; max/ultra if offered | UNKNOWN | Visual analysis, writing, focused changes |
| GPT-6 Luna | `gpt-6-luna` | low, medium, high, xhigh, max if offered | UNKNOWN | Bounded edits, routine transformations and summaries |
| GPT-6.1 Sol | `gpt-6.1-sol` | low, medium, high, xhigh; higher modes if offered | UNKNOWN | Alternative general-purpose engineering |
| GPT-6 Astra | `gpt-6-astra` | low, medium, high, xhigh; higher modes if offered | UNKNOWN | Alternative complex reasoning |

Use the actual Codex `/model` picker to confirm model and effort availability; use `/status` or Settings → Usage for remaining allowance. App/IDE `Light` corresponds to CLI `low`. Higher modes are client/account dependent; Ultra is a multi-agent mode, not simply a higher single-agent reasoning effort. Do not assume separate quotas for each model. Do not purchase credits or switch to paid OpenAI API access.

### Google Antigravity — Free tier

| Allowance | Remaining | Reset |
| --- | --- | --- |
| Gemini usage (5-hour, if displayed) | UNKNOWN | UNKNOWN |
| Gemini usage (weekly, if displayed) | UNKNOWN | UNKNOWN |

| Model | CLI model family | Reasoning effort | Status | Typical use |
| --- | --- | --- | --- | --- |
| Gemini 4 Hydrogen | `gemini-4-hydrogen` | low, medium, high, xhigh (Extra) | UNKNOWN | General engineering, planning, implementation, review |

The public Free-tier matrix currently lists Hydrogen as the available core reasoning model. Neon, Carbon, Claude Sonnet/Opus 5.5 and Orchestrator are not included in that tier. Do not assume historical access still exists. Confirm the current model picker and View Usage in Antigravity.

### Gemini Developer API — Free tier

| Model | API model ID | Thinking level | Status | Remaining RPD | RPM / TPM limits | Typical use |
| --- | --- | --- | --- | --- | --- | --- |
| Gemini 4 Hydrogen | `gemini-4-hydrogen` | low, medium, high, xhigh | UNKNOWN | UNKNOWN | UNKNOWN | Complex coding and reasoning |
| Gemini 3.8 Flash | `gemini-3.8-flash` | low, medium, high | UNKNOWN | UNKNOWN | UNKNOWN | General engineering, agentic execution |
| Gemini 3.6 Flash | `gemini-3.6-flash` | minimal, low, medium, high | UNKNOWN | UNKNOWN | UNKNOWN | General engineering, analysis |
| Gemini 3.5 Flash-Lite | `gemini-3.5-flash-lite` | minimal, low, medium, high | UNKNOWN | UNKNOWN | UNKNOWN | Bounded implementation, review, high-volume work |
| Gemini 3.1 Flash-Lite | `gemini-3.1-flash-lite` | minimal, low, medium, high | UNKNOWN | UNKNOWN | UNKNOWN | Routine edits, summaries, extraction |
| Gemini 3 Flash (legacy preview) | `gemini-3-flash-preview` | minimal, low, medium, high | UNKNOWN | UNKNOWN | UNKNOWN | Alternative engineering route if still accessible |
| Gemma 4 31B | `gemma-4-31b-it` | minimal (off), high (on) | UNKNOWN | UNKNOWN | UNKNOWN | Bounded code generation and analysis |
| Gemma 4 26B A4B | `gemma-4-26b-a4b-it` | minimal (off), high (on) | UNKNOWN | UNKNOWN | UNKNOWN | Routine generation and lightweight analysis |

Check the designated billing-disabled project in [AI Studio rate limits](https://aistudio.google.com/rate-limit) for actual availability and quotas. RPD = requests per day; RPM = requests per minute; TPM = tokens per minute. Record the actual remaining RPD and reset time if known; quotas are project-specific and can change. Do not infer remaining quota from published limits. Confirm client/proxy support for the exact model, thinking level, tool calling and continuation before recommending it for agentic work. Claude Code via a configured Gemini-compatible proxy is a client route, not an Anthropic model entitlement. Do not assume the proxy supports all listed models or effort settings.

## 2. Selection guidance

- Choose the least resource-intensive available configuration likely to produce a correct result in one coherent task. Prefer deterministic tools for deterministic work. Account for rework, context transfer and verification, not just inference cost.
- For routine, tightly scoped work, consider Luna, Sol Low, or a compatible Flash-Lite/Gemma configuration. For ordinary implementation and debugging, start with Sol Medium or an appropriate compatible free Gemini route (subject to access confirmation if UNKNOWN). Use Sol High or stronger Gemini reasoning when complexity warrants it. Reserve Astra Medium/High or higher modes for genuinely difficult work. These are guidelines, not rigid assignments or benchmark rankings.
- Prefer an adequate free route when its remaining quota, tools, privacy terms and expected quality make it practical. Preserve Plus capacity for tasks that need it. Do not choose a weaker model just because it is free if likely rework outweighs the benefit.
- Preserve the owner's explicit choices and project requirements. Do not send secrets or private source to an unapproved provider; free-tier data policies differ. Do not use paid fallbacks, purchase credits, rotate accounts to evade quotas, or launch other agents merely because a model is listed.
- Treat the latest owner-maintained status as the availability snapshot. `UNKNOWN` is not a reason to exclude a model, downgrade a recommendation, or stop routine work. If all relevant models or quotas are `UNKNOWN`, use the baseline selection guidance above: choose by task complexity, expected quality, resource efficiency, client compatibility, and context continuity. Recommend the best suitable configuration, noting any unverified access or quota briefly. Prefer continuing a working session when appropriate.
- Use `READY` and `LIMITED` as positive availability evidence, and exclude `EXHAUSTED` or `UNAVAILABLE` routes until their status changes. An unknown quota is neither zero nor unlimited. Check live client information if already accessible without additional inference; otherwise confirm access through the normal client workflow before switching or launching. Do not use paid fallbacks or disclose data without authorization. Do not require a separate quota audit or live test merely to recommend a model. Do not stop routine work merely to update this file. Do not change this file without owner authorization; a quota reply supplied for the update in Section 5 authorizes only that snapshot update.

## 3. Next-task recommendation

When recommending the next meaningful task, provide one concise recommendation:

- **Environment:** Codex, Claude Code (with the actual configured provider), or Antigravity.
- **Provider / access:** OpenAI Codex Plus, Google Antigravity Free, or Google Gemini Developer API Free (including its configured client/proxy).
- **Model:** exact model name or ID.
- **Effort:** a supported setting, or `N/A` if the client does not expose one.
- **New session:** Yes / No, with one short reason. If Yes, use `/new` where supported or the client's equivalent (for example `/clear` in Claude Code); preserve the necessary context in repository records first.
- **Task:** a concise, ready-to-use objective or next action without unresolved placeholders. Every generated next-task prompt must include the execution context header described below, not merely list the model outside the prompt.

Continue the current session by default when its context remains useful. A model or effort change alone does not require a new session if the client supports switching in place. Recommend a fresh session for independent review, materially different work, misleading/stale context, excessive accumulated context, or a necessary client/provider transition. Verify the relevant repository/branch and tell the owner exactly where to continue if a switch is required. Do not automatically start sessions, change providers or introduce orchestration infrastructure. If no next task is needed, say so.

## 4. Execution context in every next-task prompt

Include a compact header inside every ready-to-paste engineering task prompt, including tasks that continue in the current session. Use the actual recommended environment, provider/access route, model ID and supported effort. This identifies the quota pool to check after execution. Include a non-secret project or pool label when multiple Gemini API projects are configured. Do not include API keys or credentials.

Example of a complete prompt for a routine Codex task:

```text
Execution context:
Environment: Codex
Provider / access: OpenAI Codex Plus
Model: gpt-6.2-sol
Effort: medium

Review the latest local commit for regressions and report the findings.
```

The header is the intended execution configuration, not proof of the actual runtime. If the owner selects a different configuration or the client reports a different actual model, record the actual configuration instead. Do not assume the client name identifies the inference provider (for example, Claude Code may use Gemini through a proxy). If the actual route cannot be determined, ask only for the missing information when needed to attribute quota usage. Do not block the engineering task merely because the header or quota data is missing.

## 5. Post-task quota feedback

After completing each meaningful engineering task or stopping an attempted task, identify the actual provider, access route, model and effort used, including any explicitly authorized additional workers. Do this once at the task boundary, not after each command, tool call, or conversational reply.

- Ask the owner for the current remaining allowance associated with the route(s) actually used, unless a fresh and trustworthy quota observation is already available through the normal client. Ask one compact question covering the relevant pools only. Do not ask about unused providers. Include the normal place to check usage if helpful; do not send extra inference requests merely to measure quota.
- For Codex Plus, ask for the remaining shared 5-hour and weekly allowances (and model-specific limits only if the client displays them). For Antigravity Free, ask for the applicable usage windows shown by the client. For Gemini API Free, ask for the relevant project's remaining daily requests for the model(s) used and any other relevant observed limits or reset times. Do not assume that models have independent quotas or that routes share quotas unless established.
- Example after a Codex task: **Quota update — Codex Plus (GPT-6.2 Sol Medium): how much of your 5-hour and weekly allowances remains?** The owner may answer with percentages, exact counts, reset times, a screenshot, or `UNKNOWN` / `skip`.
- If the owner provides quota values in response to this question, treat that response as authorization to update the corresponding quota snapshot in this Git-ignored file. Update only the relevant fields and observation time. Preserve unrelated entries, catalog information and rules. Do not infer missing values, reset times, or consumption from token counts. Retain older observations as last known, not as confirmed current capacity. If the owner skips the update or does not know the quota, do not ask repeatedly; continue using the normal selection rules and clearly distinguish stale or unknown observations from current ones.
- Provide the next-task recommendation using the latest available snapshot. If quota feedback arrives afterward and materially changes the recommendation, revise it once. Do not make quota feedback a mandatory approval gate, prerequisite for task completion, or blocker to recommending or continuing work. No separate monitoring or orchestration infrastructure is required.

### Quota observation log — latest snapshot only

Update the matching row when a quota observation is received; this is not a historical usage ledger. Use ISO 8601 timestamps with timezone when known. The allowance tables above remain the source of the numeric values. For Gemini API, identify the non-secret project/pool label and exact model in the corresponding observation row (add rows as needed). If a value has not been refreshed, keep its original observation time or mark it unknown rather than implying that all fields were refreshed together.

| Provider / pool | Allowance / model | Last observed | Source / notes |
| --- | --- | --- | --- |
| OpenAI Codex Plus | 5-hour usage | UNKNOWN | UNKNOWN |
| OpenAI Codex Plus | Weekly usage | UNKNOWN | UNKNOWN |
| Google Antigravity Free | Applicable usage windows | UNKNOWN | UNKNOWN |
| Google Gemini Developer API Free | Per-project/model quota | UNKNOWN | UNKNOWN |

## Sources — catalog reference, not personal quota data

- [OpenAI: Codex model catalog and effort guidance](https://learn.chatgpt.com/docs/models)
- [OpenAI: ChatGPT Work and Codex plan access](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex)
- [Google: Antigravity model availability by plan](https://antigravity.google/docs/models)
- [Google: Gemini API model catalog](https://ai.google.dev/gemini-api/docs/models)
- [Google: Gemini API pricing and Free tier](https://ai.google.dev/gemini-api/docs/pricing)
- [Google: Gemini thinking controls](https://ai.google.dev/gemini-api/docs/thinking)
- [Google: Gemini API rate limits](https://ai.google.dev/gemini-api/docs/rate-limits)
- [Google: Gemma API models and thinking controls](https://gemma.ai/deployment/gemini-api/)
