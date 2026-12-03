# anyllm.pro: 100M free tokens, and how not to waste them

Signing up on [anyllm.pro](https://anyllm.pro) gets you **100 million tokens** as a promo bonus. Type `HAPPY` in the promo field when you register, and the tokens show up on your balance.

That's genuinely a lot — enough to build something real instead of poking at a demo for ten minutes and closing the tab. So this guide is mostly about two things: getting your first request working, and not burning the whole bonus in a week because of some silly loop you left running.

One thing worth saying out loud, because it's the most common way people lose these accounts: the promo is **one per person**. Registering again with a different inbox to grab it a second time is the fastest way to get the balance wiped and every key on the account killed. You get one shot. Spend it well.

---

## Getting a key

Sign up, enter `HAPPY`, then go to the API keys page and create a key. You'll see it once — copy it somewhere safe right then, because the dashboard won't show it again.

While you're in the docs, grab two things you'll need constantly:

- the **base URL** — the endpoint your requests go to, usually something ending in `/v1`
- the exact **model IDs** — copy them character for character, they're not guessable

Then set a spending cap before your first call. Not because you'll do something dumb, but because a `while True` with a bug in it will do something dumb for you.

Keep the key out of your code:

```bash
export ANYLLM_API_KEY="sk-..."
export ANYLLM_BASE_URL="https://<your-base-url>/v1"
```

```powershell
$env:ANYLLM_API_KEY  = "sk-..."
$env:ANYLLM_BASE_URL = "https://<your-base-url>/v1"
```

---

## First request

The gateway speaks the usual OpenAI-compatible dialect, so anything that talks to OpenAI will talk to it — you just point it somewhere else.

```bash
curl "$ANYLLM_BASE_URL/chat/completions" \
  -H "Authorization: Bearer $ANYLLM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<model-id>",
    "messages": [{ "role": "user", "content": "Say hello in five words." }],
    "max_tokens": 64
  }'
```

Or in Python, if that's more your thing:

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
print(resp.usage)  # this is your fuel gauge, watch it
```

If you get an answer, you're done with setup. If it errors, the codes are pretty honest about themselves:

- `401` — the key is wrong or has a stray space at the end
- `403` — the key is disabled, or your region is blocked
- `404` — you got the path wrong; check `/v1` and the `/chat/completions` suffix
- `429` — you're going too fast, slow down or ask for a higher tier
- `insufficient_quota` — the balance is empty

---

## Not losing the tokens

This is the part people skip, and then wonder where 40 million tokens went.

The bill isn't really about how many messages you send. It's about how much text goes into the model each time — and the entire conversation gets resent on every single request. Ten turns in, you're paying for ten turns every turn. A long chat is expensive in a way that's easy to miss.

So:

**Always set `max_tokens`.** It's the difference between "a sentence" and "a page and a half of enthusiastic preamble".

**Cut your history down.** You almost never need the whole conversation. Keep the system prompt and the last handful of turns, and summarise the rest:

```python
def trim(history, keep=8):
    if len(history) <= keep:
        return history
    return [history[0]] + history[-keep:]
```

**Use the cheap model for cheap work.** Sorting, extracting, rewriting, translating — that's not frontier-model work. Save the expensive one for things that actually need thinking.

**Log `usage` from the start.** You can't fix a number you're not looking at, and it's one line of code.

**Send one request with ten items, not ten requests.** Ten calls that each repeat the same instructions cost ten times more than one call that does all ten.

**Stop streaming when you've got enough.** If you only need the first part of an answer, cut the connection instead of paying for the rest.

---

## Spending the bonus on purpose

Treat the 100 million like a budget, not a jackpot.

Decide up front roughly how it splits — some for experimenting, most for building the thing you actually came to build, a bit held back for demos. Then do the boring arithmetic once: send one realistic request, look at `usage.total_tokens`, and multiply by how many you expect to make. If the number looks wrong for your budget, you found that out for the price of one call instead of the price of the whole project.

Also, set up a top-up route before the bonus runs out. The worst version of this story is a working product that dies on a Thursday because the free tokens quietly hit zero.

---

## Before you push this to GitHub

- Never commit a real key, not even "just for a moment" — use `sk-REPLACE_ME`
- Put `.env` in `.gitignore` before your first commit, not after
- If a key ever landed in a commit, a log or a screenshot, rotate it
- Use a separate key per project so one leak isn't your whole balance
- Mention that the gateway is a third party, and that the model provider's own terms may have opinions about proxying

---

## License

MIT. Fork it, change it, make it yours.
