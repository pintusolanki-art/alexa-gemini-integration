# Alexa + Google Gemini via n8n

Step-by-step guide to connect an **Amazon Alexa custom skill** to **Google Gemini** using an **n8n** workflow (HTTPS webhook backend). Based on the community workflow by [nitefood](https://gist.github.com/nitefood/e2813b900692f0ec3ed1c42e3c3a6767), with notes from a full **India (en-IN) Echo** setup under the skill name **genius mode**.

## Architecture

```text
Echo / Alexa app / Simulator
        ↓  (speech → built interaction model)
Amazon Alexa Skills Service
        ↓  HTTPS POST (Launch / Intent / SessionEnd)
n8n Cloud — Alexa Skill Webhook → routers → AI Agent
        ↓
Google Gemini Chat Model → Alexa JSON response
```

## Quick start

| Step | Where | Action |
|------|--------|--------|
| 1 | n8n | Import workflow from [gist JSON](https://gist.github.com/nitefood/e2813b900692f0ec3ed1c42e3c3a6767#file-alexa-gemini-workflow-json), add **Google Gemini** credentials |
| 2 | n8n | Set chat model to a **current** model (e.g. **Gemini 3.5 Flash Lite** if `gemini-2.5-flash` 404s) |
| 3 | n8n | **Publish** workflow; copy **Production** webhook URL |
| 4 | Alexa Console | Custom skill, **Provision your own**, HTTPS endpoint = production URL |
| 5 | Alexa Console | Invocation name, `LLMIntent` + `gemini {question}`, slot `AMAZON.SearchQuery`, **Build skill** |
| 6 | Alexa Console | For **Echo India**: **English (India)** — clone/sync from US, build **en-IN** |
| 7 | Alexa Console | **Test** → **Development**; Echo uses **same Amazon account** + dev skill enabled |

Full instructions: [docs/SETUP.md](docs/SETUP.md)  
Problems: [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)

## Using the skill

1. **Open:** `Alexa, open <your invocation name>` (must match the **built** name for your device locale).
2. **Ask Gemini:** `Gemini, <your question>` (utterance pattern `gemini {question}`).

## Test webhook locally

Sample payloads are in [examples/alexa-requests/](examples/alexa-requests/). Replace `YOUR_PRODUCTION_WEBHOOK_URL` and your skill ID if you customize them.

```powershell
$uri = "YOUR_PRODUCTION_WEBHOOK_URL"
$body = Get-Content -Raw ".\examples\alexa-requests\launch-request.json"
Invoke-WebRequest -Uri $uri -Method POST -ContentType "application/json" -Body $body
```

Expect HTTP **200** and Alexa-shaped JSON (`outputSpeech`, `shouldEndSession`, etc.).

## Repository layout

| Path | Description |
|------|-------------|
| [docs/SETUP.md](docs/SETUP.md) | End-to-end setup (Alexa + n8n + Gemini) |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Locale, invocation, build, Echo, n8n issues |
| [examples/alexa-requests/](examples/alexa-requests/) | `LaunchRequest`, `LLMIntent`, `StopIntent` samples |

## Security

- Do **not** commit n8n credentials, Gemini API keys, or `.env` files.
- Webhook URLs are capability URLs—treat them as secrets in public repos if the workflow has no extra auth.

## Credits

- Workflow inspiration: [nitefood — Alexa Gemini gist](https://gist.github.com/nitefood/e2813b900692f0ec3ed1c42e3c3a6767)
- Documented by [pintusolanki-art](https://github.com/pintusolanki-art)

## License

MIT — see [LICENSE](LICENSE).