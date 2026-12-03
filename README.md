# anyllm.pro — Setup, Promo Code, and Token Budget

A practical guide to getting an API key on [anyllm.pro](https://anyllm.pro), activating the signup promo, and calling models from your own client while keeping token spend under control.

> **One person, one account.** A promo code is a one-time signup bonus, not a renewable resource. Creating extra accounts with throwaway emails to re-claim it violates the service terms: balances get zeroed and every linked key is banned.

---

## What you need

| Item | Notes |
|---|---|
| Account on anyllm.pro | One, on an address you actually own |
| API key | Created in the dashboard |
| Base URL | From the provider's docs |
| Model name | Exact ID from the model list |
| HTTP client | `curl`, Python, or any OpenAI-compatible SDK |

---

## Step 1 — Account and key

1. Sign up at [anyllm.pro](https://anyllm.pro) with your real email address.
2. Enter the promo code `HAPPY` in the promo/redeem field during signup or in billing settings. If the promotion is active for your region at that moment, the bonus tokens land on your balance **once**.
3. Open the API keys section and create a key. Copy it — it is shown once.
4. In the docs, note two values you will reuse everywhere:
   - **Base URL** — the API endpoint, usually ending in `/v1`;
   - **Model IDs** — copy them exactly, e.g. `claude-sonnet-4-5`, `gpt-4o-mini`.
5. Put a spend limit on the account before you make the first call.

Keep the key in an environment variable, never in a repository.

```bash
export ANYLLM_API_KEY="sk-..."
export ANYLLM_BASE_URL="https://<your-base-url>/v1"
```

```powershell
$env:ANYLLM_API_KEY  = "sk-..."
$env:ANYLLM_BASE_URL = "https://<your-base-url>/v1"
```

---

## Step 2 — First request

### curl

```bash
curl "$ANYLLM_BASE_URL/chat/completions" \
  -H "Authorization: Bearer $ANYLLM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<model-id>",
    "messages": [
      { "role": "user", "content": "Say hello in five words." }
    ],
    "max_tokens": 64
  }'
```

### Python (OpenAI-compatible SDK)

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["ANYLLM_API_KEY"],
    base_url=os.environ["ANYLLM_BASE_URL"],
)

resp = client.chat.completions.create(
    model="<model-id>",
    messages=[{"role": "user", "content": "Say hello in five words."}],
    max_tokens=64,
)
print(resp.choices[0].message.content)
print(resp.usage)   # prompt / completion / total tokens
```

If the gateway exposes the native Anthropic schema instead of the OpenAI one, the same call uses `POST /messages` with an `x-api-key` header — check which shape your docs specify and do not mix them.

---

## Step 3 — Verify the wiring

| Result | Meaning | Fix |
|---|---|---|
| Normal answer | Connected | — |
| `401` | Key rejected | Re-copy the key, check for a trailing space |
| `403` | Key disabled or region blocked | Check account status in the dashboard |
| `404` | Wrong path | Confirm `/v1` and the `/chat/completions` suffix |
| `422` / `400` | Malformed body | Validate JSON, check the model ID |
| `429` | Rate limited | Back off, or ask the provider for a higher tier |
| `insufficient_quota` | Balance empty | Top up |

---

## Step 4 — Keep tokens from evaporating

Billing is driven by prompt size, not by how many messages you send. Every request re-sends the whole conversation.

**Always set `max_tokens`.** Without it, a chatty model can burn a large chunk of balance on one reply.

**Trim history yourself.** Keep the last N turns plus a compact summary:

```python
def trim(history, keep=8):
    if len(history) <= keep:
        return history
    return [history[0]] + history[-keep:]   # keep system prompt + recent turns
```

**Use cheap models for cheap work.** Classification, extraction, translation, and formatting rarely need a frontier model. Reserve the expensive ones for reasoning-heavy tasks.

**Measure before you optimize.** Log `resp.usage` for every call. You cannot reduce a cost you are not tracking.

**Cache what is stable.** If your prompts share a long prefix (style guide, schema, few-shot examples), an explicit prompt-caching feature — where the provider supports it — costs far less than resending it.

**Batch instead of looping.** One request with ten items is cheaper than ten requests that each repeat the same instructions.

---

## Step 5 — Budgeting the promo tokens

The signup bonus is finite. Treat it as a testing budget:

- Split it mentally: exploration, development, demo.
- Run one representative request, read `usage.total_tokens`, and multiply by your expected volume before you build anything large.
- Put a hard monthly cap on the account so a runaway script cannot drain the balance overnight.
- Keep a second, paid top-up route configured so the project does not die the moment the promo is spent.

---

## Step 6 — Security checklist

- [ ] Key stored in an environment variable or secret manager, not in source
- [ ] `.env` listed in `.gitignore`
- [ ] Key rotated if it ever appeared in a commit, log, or screenshot
- [ ] Separate keys per project, so one leak is not a total leak
- [ ] Spend limit configured
- [ ] No personal or regulated data sent to a third-party gateway unless the terms allow it

---

## Before you push this repo

- Never commit a real key, even in an example. Use `sk-REPLACE_ME`.
- Note the date of any pricing or promo claim — these change.
- State clearly that the gateway is a third party and that the model provider's terms may restrict proxying.

---

## License

MIT — fork it, adapt it to your stack.
