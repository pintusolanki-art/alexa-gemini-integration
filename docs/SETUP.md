# Setup: Alexa custom skill + n8n + Google Gemini

## Prerequisites

- [Amazon Developer](https://developer.amazon.com/) account
- [n8n](https://n8n.io/) (Cloud or self-hosted with a public HTTPS URL)
- **Google AI / Gemini** API access (configured as **Google Gemini** credential in n8n)
- Echo or Alexa app on the **same Amazon account** as the developer (for **development** testing)

---

## Part 1 — n8n workflow

### 1. Import the workflow

1. Open the [nitefood gist](https://gist.github.com/nitefood/e2813b900692f0ec3ed1c42e3c3a6767).
2. Download or copy **alexa-gemini-workflow.json** (name may vary in the gist).
3. In n8n: **Workflows** → **Import from file** (or paste JSON).
4. Name the workflow (e.g. `Alexa-Gemini`).

### 2. Configure Google Gemini

1. Open the **Google Gemini Chat Model** node (or equivalent in your imported graph).
2. Create/select **Google Gemini** credentials (API key from Google AI Studio / Cloud as applicable).
3. Choose a **supported** model. If builds fail with *model no longer available*, use a current flash model (e.g. **Gemini 3.5 Flash Lite**).

### 3. Optional tools (gist)

The gist may include **SearXNG**, **Telegram**, or **Calendar MCP** tools on the AI Agent. If you lack credentials or a published MCP server, **disable** those nodes so the agent does not error on every request.

### 4. Webhook URL

1. Open the **Webhook** node used for Alexa (often labeled for Alexa Skill / production path).
2. Note the **Production** URL format:  
   `https://<your-n8n-host>/webhook/<uuid>`

### 5. Publish (required)

Until the workflow is **published**, the production webhook often returns **404** and Alexa will fail silently or show generic errors.

1. **Save** the workflow.
2. Click **Publish** (n8n Cloud).
3. Confirm **Publish history** shows a version.
4. Smoke-test with a `LaunchRequest` POST (see [examples/alexa-requests](../examples/alexa-requests/)) — expect **200**.

---

## Part 2 — Alexa Developer Console

### 1. Create the skill

1. [Alexa Developer Console](https://developer.amazon.com/alexa/console/ask) → **Create Skill**.
2. **Custom** model.
3. **Provision your own** hosting (not Alexa-hosted).
4. Template: **Start from scratch** (or equivalent empty model).
5. Skill name (display): e.g. `genius mode` (any label you like).

### 2. Interaction model (English US first)

Switch locale to **English (US)** → **Build** → **Interaction model**.

#### Invocation

- **Build → Invocations → Skill invocation name**  
- Example: `genius mode` or `genie mode` (pick one spelling and keep it consistent).
- **Save** and confirm the field after refresh before building.

#### Custom intent `LLMIntent`

1. **Intents** → **Add intent** → name: `LLMIntent`.
2. **Sample utterances** (one line):  
   `gemini {question}`
3. Open slot **`question`**:
   - **Slot type:** `AMAZON.SearchQuery` (built-in).  
     Do not leave slot type empty or build will fail.
4. **Dialog** (if “slot required” is enabled):
   - Turn on **Is this slot required to fulfill the intent?** only if you add an **Alexa speech prompt** (e.g. *“What would you like to ask Gemini?”*).  
   - Missing prompt causes build error: `Prompt id "" for slot "question" is not present in prompts`.

#### Built-in intents

Keep defaults such as `AMAZON.StopIntent`, `AMAZON.HelpIntent`, `AMAZON.CancelIntent` as in the gist routing.

### 3. Endpoint

**Build → Endpoint**

| Field | Value |
|--------|--------|
| Service endpoint type | HTTPS |
| Default region | **Production webhook URL** from n8n |
| SSL certificate type | **My development endpoint is a subdomain of a domain that has a wildcard certificate from a certificate authority** (typical for n8n Cloud) |

**Save**.

### 4. Build

1. **Save** interaction model.
2. **Build skill** → wait for **successful** build in **Build history**.

### 5. Test in simulator

1. **Test** tab → set skill testing to **Development** (not Off).
2. Choose locale (e.g. **English (US)**).
3. Try: `open <invocation name>` then `gemini what is two plus two`.
4. In n8n **Executions**, confirm **LaunchRequest** and **LLMIntent** runs.

---

## Part 3 — English (India) for Echo devices (en-IN)

Echo devices in India usually use **English (India)**. Intents are **per locale**—`LLMIntent` on **en-US** does not automatically appear under **en-IN**.

### 1. Add or sync locale

**Build → Language settings**

- Add **English (India)** if missing, **or**
- Use **Sync locales** / **Clone** from **English (US)** to **English (India)**.

### 2. Verify en-IN model

Switch language dropdown to **English (India)** → **Intents**:

- You should see **`LLMIntent`** and `gemini {question}`.
- If you only see five Amazon intents and **hello world** in the Alexa app, India still has the **empty/template** model—clone again and rebuild.

### 3. Invocation for India

**English (India) → Invocations** — set the **same** invocation name you want on device. **Build skill** for India.

### 4. Device testing

- Alexa mobile app → skill **enabled** (Development).
- Say: `Alexa, open <invocation name>` using the phrase shown under **Start by saying** for **English (IN)** in the app.

---

## Part 4 — Checklist before calling it done

- [ ] n8n workflow **published**; webhook returns **200** for sample launch JSON  
- [ ] Gemini model ID valid (no API 404 on LLMIntent)  
- [ ] Alexa **Build** succeeded for **en-US** and **en-IN** (if using India Echo)  
- [ ] Invocation name **saved** and matches what you say on device  
- [ ] **Test** = **Development**  
- [ ] n8n **Executions** increment when you talk to Echo or simulator  

---

## Reference skill configuration (example)

These values are from a working development skill; replace with yours:

| Item | Example |
|------|---------|
| Display name | `genius mode` |
| Intent | `LLMIntent` |
| Utterance | `gemini {question}` |
| Slot | `question` → `AMAZON.SearchQuery` |
| Backend | n8n production webhook → AI Agent → Gemini |

Upstream gist: [https://gist.github.com/nitefood/e2813b900692f0ec3ed1c42e3c3a6767](https://gist.github.com/nitefood/e2813b900692f0ec3ed1c42e3c3a6767)