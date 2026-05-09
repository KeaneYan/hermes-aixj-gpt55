---
name: hermes-aixj-gpt55
description: Use when configuring or troubleshooting Hermes Agent with Aixj.vip GPT-5.5/custom OpenAI-compatible relay. Covers required config, code compatibility patches, credential pitfalls, context/compression settings, and smoke tests.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [hermes, aixj, gpt-5.5, custom-provider, relay, responses-api]
    related_skills: [hermes-agent, patch-hermes-gpt-relay]
---

# Hermes + Aixj.vip GPT-5.5

## Overview

Use this skill when Hermes needs to run `gpt-5.5` through the Aixj.vip OpenAI-compatible relay (`https://aixj.vip/v1`). It is public-safe: no real keys, user IDs, or machine-private paths are embedded. Aixj behaves like a GPT-5.x relay, so the important parts are:

- route `gpt-5.5` through the **Responses API** (`api_mode: codex_responses`), not plain chat-completions;
- inject a neutral User-Agent (`Mozilla/5.0 HermesCompat`) for custom endpoints that block the OpenAI Python SDK default UA;
- store the real key in `.env` / credential pool, not masked `config.yaml` values;
- set the real context length (`1050000`) for both main agent and compression;
- validate with actual inference calls, not only `/models`.

## When to Use

- User says Hermes should use `custom:Aixj.vip` / Aixj / `gpt-5.5`.
- `hermes doctor` complains about a key but the user says the `.env` key is correct.
- `/v1/models` works but Hermes calls fail with 502, timeout, EOF, or wrong API path.
- Context/compression warnings show `128000` instead of the expected ~1M context.
- Auxiliary compression/vision/session summary falls back unexpectedly from Aixj to another provider.

Don't use this as a generic OpenRouter/Nous setup guide. It is specifically for named custom providers and GPT-5.x relay behavior.

## Target Runtime Shape

Expected runtime for Aixj GPT-5.5:

```text
provider      = custom
requested     = custom:Aixj.vip
model         = gpt-5.5
base_url      = https://aixj.vip/v1
api_mode      = codex_responses
context       = 1050000
compression   = auto / main model, context_length 1050000
```

Config intent:

```yaml
model:
  default: gpt-5.5
  provider: custom:Aixj.vip

custom_providers:
  - name: Aixj.vip
    base_url: https://aixj.vip/v1
    key_env: AIXJ_API_KEY   # name of your local env var; do not publish the value
    api_key: ''
    model: gpt-5.5
    api_mode: codex_responses
    models:
      gpt-5.5:
        context_length: 1050000

auxiliary:
  compression:
    provider: auto
    model: ''
    base_url: ''
    api_key: ''
    context_length: 1050000
```

Configure the real Aixj credential in your local secret store and reference it from config via `key_env` (for example, an `AIXJ_API_KEY` environment variable). Do **not** paste real keys into published docs, logs, or `config.yaml`. Hermes may mask/truncate keys when saving config, and some tool outputs redact keys. Use `key_env` or a verified credential pool entry.

## Code Requirements

Before patching, compare local code with upstream; don't reapply patches already absorbed:

```bash
cd ~/.hermes/hermes-agent
git status --short --branch
git fetch origin
git diff HEAD..origin/main -- run_agent.py agent/auxiliary_client.py hermes_cli/runtime_provider.py
```

### 1. Main agent must send custom relay neutral UA

`run_agent.py` should contain:

```python
_CUSTOM_ENDPOINT_COMPAT_UA = "Mozilla/5.0 HermesCompat"

def _custom_endpoint_headers() -> dict:
    return {"User-Agent": _CUSTOM_ENDPOINT_COMPAT_UA}
```

Main OpenAI client construction must handle named custom providers:

```python
elif self.provider and self.provider.startswith("custom"):
    client_kwargs["default_headers"] = _custom_endpoint_headers()
```

Also check any rebuilt/reapplied client header path (often `_apply_client_headers_for_base_url`) for the same `startswith("custom")` behavior.

### 2. Auxiliary client must also send neutral UA

`agent/auxiliary_client.py` should define the same neutral UA helper and pass it in every custom OpenAI client path, including:

- explicit custom endpoint;
- named custom provider (`custom:Aixj.vip`);
- `codex_responses` wrapper path;
- fallback custom endpoint path.

Look for `default_headers=_custom_endpoint_headers(...)` or equivalent near custom endpoint construction.

### 3. GPT-5.x must upgrade to Responses API

`gpt-5.5` should resolve to `api_mode == "codex_responses"` for both main and auxiliary routes.

**Current safe baseline:** explicitly set `api_mode: codex_responses` in the `custom_providers` entry. Do not assume Hermes will infer Responses API from `gpt-5.5` everywhere. In some versions, main `run_agent.py` can upgrade by model name, but `hermes_cli/runtime_provider.py` / auxiliary resolution may only detect Responses API from certain base URLs and will otherwise fall back to `chat_completions` unless config says otherwise.

If you want this to be automatic rather than config-dependent, `hermes_cli/runtime_provider.py` should have logic equivalent to:

```python
def _model_requires_responses_api(model: str) -> bool:
    normalized = (model or "").strip().lower()
    if "/" in normalized:
        normalized = normalized.rsplit("/", 1)[-1]
    return normalized.startswith("gpt-5")


def _maybe_upgrade_api_mode_for_model(api_mode, model):
    if api_mode not in (None, "chat_completions"):
        return api_mode
    if _model_requires_responses_api(model):
        return "codex_responses"
    return api_mode
```

This upgrade must apply in both:

- normal named custom provider resolution;
- credential-pool resolution for `custom:aixj.vip`.

If config explicitly sets `api_mode: codex_responses`, that is still good; the code path matters because stale pool entries may otherwise carry `chat_completions`.

### 4. Context length must survive init and switch_model

`gpt-5.5` should use `1050000`, not fallback `128000`. Verify both main context and compression threshold:

```bash
cd ~/.hermes/hermes-agent
venv/bin/python - <<'PY'
from pathlib import Path
from dotenv import load_dotenv
load_dotenv(Path.home()/'.hermes/.env')
from hermes_cli.runtime_provider import resolve_runtime_provider
from run_agent import AIAgent
r = resolve_runtime_provider(requested='custom:Aixj.vip')
a = AIAgent(model=r.get('model') or 'gpt-5.5', provider=r.get('provider'), api_key=r.get('api_key'), base_url=r.get('base_url'), api_mode=r.get('api_mode'), quiet_mode=True, skip_memory=True)
print('provider=', r.get('provider'))
print('model=', a.model)
print('base_url=', a.base_url)
print('api_mode=', a.api_mode)
print('context=', a.context_compressor.context_length)
print('threshold=', a.context_compressor.threshold_tokens)
print('_config_ctx=', getattr(a, '_config_context_length', None))
PY
```

Expected:

```text
provider= custom
model= gpt-5.5
base_url= https://aixj.vip/v1
api_mode= codex_responses
context= 1050000
threshold= 525000
_config_ctx= 1050000
```

## Credential Hygiene

Runtime may prefer credential pool before `.env`. A stale pool entry from old `config.yaml` can override a correct `AIXJ_API_KEY`.

Inspect without printing secrets:

- List credential-pool entries for `custom:aixj.vip`.
- Compare sources and priorities.
- If fingerprints are needed, hash keys locally and print only short hashes; never print raw keys.
- If a stale `source: config:Aixj.vip` or masked key is ahead of the real env/manual credential, backup `auth.json`, remove the stale entry, then re-resolve.

Avoid publishing scripts that read and transmit local credential files. Keep credential inspection local-only.

## Direct Relay Smoke Tests

`GET /v1/models` is not enough. Test real inference.

### Responses API path

Use `stream: true` and neutral UA when hand-testing Aixj. Set your local `key_env` variable in the shell first; do not paste real keys into published docs or logs.

```bash
curl -sS https://aixj.vip/v1/responses \
  -H "Authorization: Bearer $AIXJ_API_KEY" \
  -H "Content-Type: application/json" \
  -H "User-Agent: Mozilla/5.0 HermesCompat" \
  -d '{"model":"gpt-5.5","input":"Reply exactly OK.","stream":true}' \
  | head -c 500
```

If this passes but Hermes fails, suspect Hermes client construction/header/api_mode, not the key.

### Hermes runtime smoke test

```bash
cd ~/.hermes/hermes-agent
hermes chat --provider custom:Aixj.vip -m gpt-5.5 -q 'Reply exactly OK.'
```

If you need a Python-level smoke test, load credentials locally and avoid printing the key or committing the script.


## Compression / Auxiliary Behavior

If user wants compression to use the main model, keep:

```yaml
auxiliary:
  compression:
    provider: auto
    model: ''
    context_length: 1050000
```

`provider: auto` means compression first tries the main runtime. If main Aixj times out and fallback providers are configured, auxiliary code may try fallback provider/model combos. Therefore:

- keep only trusted fallback providers configured;
- health-check fallback provider/model combinations, not just provider credentials;
- remove OpenRouter/Nous credentials if user does not want them used;
- watch logs for `Auxiliary compression:` lines.

Log triage:

```bash
python3 - <<'PY'
from pathlib import Path
for name in ['agent.log', 'gateway.log', 'errors.log']:
    p = Path.home()/'.hermes/logs'/name
    if not p.exists():
        continue
    print('\n###', name)
    for line in p.read_text(errors='ignore').splitlines():
        if 'Auxiliary compression:' in line or 'Preflight compression:' in line or 'Compression summary failed' in line:
            print(line[-1000:])
PY
```

## Apply / Restart Sequence

After config/code/auth changes:

```bash
cd ~/.hermes/hermes-agent
venv/bin/python -m py_compile run_agent.py agent/auxiliary_client.py hermes_cli/runtime_provider.py
hermes config check
hermes gateway restart
```

Start a new gateway/CLI session before judging model/context behavior. Old sessions may retain a fallback model or cached runtime.

## Common Pitfalls

1. **Trusting `/models` too much.** `/models` can pass while `/responses` fails.
2. **Leaving `api_mode` implicit.** For `gpt-5.5`, ensure runtime resolves `codex_responses`.
3. **Only patching main agent.** Auxiliary compression can still use a separate custom client path and fail without the neutral UA.
4. **Forgetting named providers.** Checks like `provider == "custom"` miss `custom:Aixj.vip` unless the resolver normalizes before that path.
5. **Using masked config keys.** `config.yaml` may contain `sk-xxx...yyy`; that's not necessarily the real key.
6. **Stale credential pool.** Pool entries can override `.env` and keep using an old/bad key.
7. **Old gateway process.** Source/config changes require restart; existing sessions can also keep a fallback model until reset/new session.
8. **Confusing compression threshold with model context.** `128000` in an old warning may come from an old/cached agent, not the current Aixj config.
9. **Fallback providers with bad model defaults.** If auxiliary `auto` falls to a provider/model unavailable in region, compression can fail even though Aixj config is correct.

## Verification Checklist

- [ ] `resolve_runtime_provider(requested='custom:Aixj.vip')` returns base URL `https://aixj.vip/v1` and `api_mode=codex_responses`.
- [ ] Real credential source is env/manual/pool with a full key, not a masked config value.
- [ ] `run_agent.py` has neutral UA helper and `startswith("custom")` header injection.
- [ ] `agent/auxiliary_client.py` injects neutral UA for custom/named custom/codex wrapper paths.
- [ ] `gpt-5.5` context resolves to `1050000`; threshold at default 0.5 is `525000`.
- [ ] Direct `/v1/responses` smoke test passes with `stream:true` and neutral UA.
- [ ] Hermes `AIAgent.chat('Reply exactly OK.')` works.
- [ ] `hermes config check` passes.
- [ ] Gateway restarted and a new session confirms `/status`/logs show the intended provider/model.
