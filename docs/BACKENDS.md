# oracle-mcp — outside backends

Tiered backlog of every outside source or service this project talks to (rule: every project with outside sources keeps this file).
Status: live · planned · idea. Account/plan: what it needs. Caveats: rights/terms. Token: the credential the call needs (name the vault item or the kind, never a value). Token-less by: a route that needs no credential, or "unclear".

| tier | backend | what for | account / plan | caveats | status | Token | Token-less by |
|---|---|---|---|---|---|---|---|
| real API | Azure AI serverless models (grok, DeepSeek-R1, Meta-Llama, Phi and similar) via the cloud-chat-assistant sibling project | chat with these models (`chat_*` tools) | Azure AI endpoint (entered in the UI as "Azure AI — Chat Endpoint"); plan unclear | rights/terms unclear; billing unclear | live | Azure AI endpoint plus API key (kind only; entered in the UI or set in cloud-chat-assistant; vault item unclear) | unclear |
| real API | Google Gemini via Vertex AI (`gemini-2.5-flash`, `gemini-2.5-pro`, `gemini-3.1-pro-preview`) via cloud-chat-assistant | chat with Gemini models | GCP project unclear | rights/terms unclear; billing unclear | live | Google API key field in the UI (kind only; vault item unclear) | unclear |
| real API | AWS Bedrock (Claude, Nova, Llama) via cloud-chat-assistant | chat with Bedrock-hosted models | AWS account unclear | rights/terms unclear; billing unclear | live | AWS credentials (kind only; vault item unclear) | unclear |
| real API | puter.com API (free tier, Claude models) via cloud-chat-assistant | chat with the free-tier Claude models | puter.com account unclear | "free tier" per CLAUDE.md; terms unclear | live | unclear | unclear |
| real API | Azure Speech services (STT and TTS) via the speech-to-cli sibling project | speech recognition and text-to-speech (`speech_*` tools, VU progress) | Azure Speech resource unclear | rights/terms unclear | live | Azure Speech API key (kind only; entered in the UI "Azure Speech" fields or set in speech-to-cli; vault item unclear) | unclear |

Sibling projects (cloud-chat-assistant, speech-to-cli) are local stdio MCP servers, not network services; the outside calls above are made by them.

## Where this came from

- Sibling projects named: `README.md:12`, `README.md:13`, `CLAUDE.md:24`, `CLAUDE.md:25`, `README.md:59` (cloud-chat-assistant is the "Multi-cloud LLM provider").
- Azure AI serverless: `server.py:43` (`SERVERLESS_MODELS`), `CLAUDE.md:46`; endpoint and key fields: `index.html:914`, `index.html:917`, `index.html:921`; Google key field: `index.html:940`.
- Vertex AI Gemini: `server.py:51` (`GOOGLE_MODELS`), `CLAUDE.md:47`.
- AWS Bedrock: `server.py:52` (`BEDROCK_MODELS`), `CLAUDE.md:48`.
- puter.com free tier: `server.py:58` (`PUTER_MODELS`), `CLAUDE.md:49`.
- Routing of model names to backends: `server.py:68` through `server.py:75`.
- Azure Speech STT and TTS: `README.md:6`, `CLAUDE.md:4`, `index.html:873`, `index.html:893`; key field: `index.html:889`; "Azure Speech key configured" for speech-to-cli: `README.md:13`.
- Credential update over the WebSocket (`configure_chat` / `configure_speech`): `CLAUDE.md:57`.

Not a row: the Google Fonts stylesheet loaded by the page (`index.html:8`) is a browser font request, not a backend this project calls.

Skeleton written 2026-12-10 from the repo's own files only; unclear cells are for the owner.
