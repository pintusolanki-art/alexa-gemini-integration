# Troubleshooting

## “I’m not quite sure…” on Echo

Alexa did **not** open your custom skill (generic fallback). n8n is usually **not** called.

Check:

1. **Invocation phrase** matches the **built** name for **English (India)** on your device—not only US simulator.
2. Alexa app → skill page → **Start by saying** (locale **English (IN)**). If it shows **open hello world**, en-IN model was never cloned; fix in [SETUP.md](SETUP.md#part-3--english-india-for-echo-devices-en-in).
3. **Test** tab → **Development** enabled.
4. Same **Amazon account** on Echo and developer account; dev skill **enabled** in Alexa app.
5. Say an exact test: open skill, then watch **n8n Executions**. No new row → skill still not launching.

---

## Intents “disappeared” in Developer Console

Intents are **per language**.

| Symptom | Cause |
|---------|--------|
| Only 5 intents (Cancel, Help, Stop, …) | Locale set to **English (India)** without `LLMIntent` |
| `LLMIntent` visible | Switch dropdown to **English (US)** (or clone US → IN) |

Navigation: **Build** → language dropdown → **Interaction model** → **Intents**.

---

## Simulator works; Echo does not

| Factor | Simulator | Echo (India) |
|--------|-----------|----------------|
| Locale | Often **en-US** | **en-IN** |
| Open phrase | Matches US build | Must match **en-IN** build |
| Skill list | Dev test | Dev skill on account |

Fix: clone interaction model to **en-IN**, set invocation, **Build skill** for India.

---

## `genius mode` vs `genie mode`

Only the **saved and built** invocation counts. Display name “genius mode” does not override a built invocation of `genie mode` or `hello world`.

After changing invocation: **Save** → confirm field after refresh → **Build skill**.

---

## Build errors

### Empty slot type for `question`

```text
Invalid custom slot type name ""
```

Set **Slot type** to **`AMAZON.SearchQuery`** on `LLMIntent` → slot `question` → Save → Build.

### Dialog prompt missing

```text
Prompt id "" for slot "question" is not present in prompts
```

On slot **Dialog**: add Alexa speech prompt **or** turn off required slot filling.

---

## n8n webhook 404

- Workflow not **published** (only saved/active editor test URL works).
- Wrong URL in Alexa endpoint (test vs production path).
- Republish after model/credential changes.

---

## Gemini / LLMIntent fails in n8n only

- **Model 404:** switch to a current Gemini model in the chat model node; republish.
- **Tool errors:** disable SearXNG / Telegram / Calendar MCP nodes without credentials.
- Check execution log on the **AI Agent** and **Respond to Webhook** nodes.

Skill opens but no answer: confirm utterance includes **`gemini`** prefix (not a free-form question without the intent).

---

## Music / JioSaavn instead of skill

Happens when Alexa never matched the skill and interpreted speech as media. Common with **wrong locale**, **wrong invocation**, or **music-like** invocation names. Use a neutral two-word invocation and fix **en-IN** build.

---

## Useful diagnostics

1. **n8n Executions** — timestamped proof Alexa hit the backend.  
2. **Alexa Test** tab — JSON request/response for Launch and LLMIntent.  
3. **curl / Invoke-WebRequest** — post files from [examples/alexa-requests](../examples/alexa-requests/) to the production webhook.