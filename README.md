# AI-Workshop-n8n-mcp

Voorbeeldflows voor de workshop **"MCP met n8n"** van [i-LUDUS](https://i-ludus.net).

Je bouwt in drie lagen een **Model Context Protocol**-opstelling (MCP) in n8n:

```
 WORKSHOP 09 – tools          WORKSHOP 10 – server            WORKSHOP 11 – client
 ┌──────────────────────┐    ┌──────────────────────────┐    ┌───────────────────────────┐
 │ get_weather          │◄───┤                          │    │ Chat → AI Agent            │
 │ get_public_holidays  │◄───┤  MCP Server Trigger      │◄───┤   └─ MCP Client Tool       │
 │ convert_currency     │◄───┤  /mcp/workshop-mcp-...   │    │      (Bearer auth)         │
 └──────────────────────┘    └──────────────────────────┘    └───────────────────────────┘
                                         ▲
                                         │  ook bruikbaar vanuit Claude Desktop,
                                         │  Claude Code, Cursor, VS Code … (docs/)
 WORKSHOP 12 – RAG als MCP-tool
 ┌───────────────────────────────────────────────────────────┐
 │ MCP Server Trigger → zoek_in_kennisbank (Qdrant, bge-m3)   │
 └───────────────────────────────────────────────────────────┘
```

Alle tools gebruiken **gratis API's zonder sleutel** (Open-Meteo, Nager.Date, Frankfurter). De client gebruikt een gratis model via OpenRouter.

## Inhoud

| Map | Flow | Wat leer je? |
|---|---|---|
| [`workflows/09-mcp-tool-01-get-weather`](workflows/09-mcp-tool-01-get-weather) | WORKSHOP 09 - MCP-TOOL-01-get_weather | Een sub-workflow als herbruikbare tool, met duidelijke foutmelding |
| [`workflows/09-mcp-tool-02-get-public-holidays`](workflows/09-mcp-tool-02-get-public-holidays) | WORKSHOP 09 - MCP-TOOL-02-get_public_holidays | HTTP-fouten opvangen (*Full Response* + *Never Error*) |
| [`workflows/09-mcp-tool-03-convert-currency`](workflows/09-mcp-tool-03-convert-currency) | WORKSHOP 09 - MCP-TOOL-03-convert_currency | De API laten rekenen in plaats van het taalmodel |
| [`workflows/10-mcp-server-reisinfo`](workflows/10-mcp-server-reisinfo) | WORKSHOP 10 - MCP-SERVER-REISINFO-01 | MCP Server Trigger, tooldescriptions, server-instructions, Bearer auth |
| [`workflows/11-mcp-client-reisassistent`](workflows/11-mcp-client-reisassistent) | WORKSHOP 11 - MCP-CLIENT-REISASSISTENT-01 | Een AI Agent die zijn tools via MCP ophaalt |
| [`workflows/12-mcp-server-kennisbank`](workflows/12-mcp-server-kennisbank) | WORKSHOP 12 - MCP-SERVER-KENNISBANK-01 | Een RAG-kennisbank (Qdrant) als MCP-tool aanbieden |
| [`docs/koppelen-externe-clients.md`](docs/koppelen-externe-clients.md) | – | Je n8n-MCP-server gebruiken vanuit Claude (web/app), Claude Desktop, Claude Code, Cursor en VS Code |

## Importeren: in deze volgorde

1. **Credentials aanmaken** in n8n (*Credentials → Add credential*):
   - `MCP-WORKSHOP-AUTH` – type *Bearer Auth*, met een zelfgekozen lang token (bv. `openssl rand -hex 32`)
   - `OpenRouter account` – type *OpenRouter*, met je (gratis) OpenRouter-key
   - Alleen voor WORKSHOP 12: `QdrantApi account` (Qdrant) en `Cloudfare` (type *OpenAI*, base URL van Cloudflare Workers AI, voor het embeddingmodel `@cf/baai/bge-m3`)
2. **WORKSHOP 09** – importeer de drie tool-flows (*Workflows → Import from file*) en **publiceer** ze. Een sub-workflow die door een gepubliceerde MCP-server wordt aangeroepen, moet zelf ook gepubliceerd zijn, anders krijgt de client de fout *"Workflow is not active and cannot be executed."* Noteer van elke flow de **workflow-ID** (staat in de URL: `/workflow/<ID>`).
3. **WORKSHOP 10** – importeer de server. Open elke tool-node (`get_weather`, `get_public_holidays`, `convert_currency`) en kies bij *Workflow* de juiste sub-workflow (de export bevat een placeholder `VERVANG_DOOR_ID_VAN: …`). Kies de credential `MCP-WORKSHOP-AUTH` en geef de trigger een **eigen path**. **Publiceer** de flow.
4. **WORKSHOP 11** – importeer de client. Vervang in de MCP Client Tool-node `https://JOUW-N8N-HOST` door je eigen n8n-adres en kies de credentials. Klik *Open chat*.
5. **WORKSHOP 12** (optioneel) – vereist een gevulde Qdrant-collectie `Human_Resources` (zie de workshop *RAG met n8n en Qdrant*). Importeer, kies de credentials, publiceer, en zet in WORKSHOP 11 de node *MCP Kennisbank* aan.

> **Let op:** de productie-URL van een MCP Server Trigger (`/mcp/<path>`) werkt pas als de flow **gepubliceerd** is. De test-URL (`/mcp-test/<path>`) werkt alleen zolang je in de editor op *Listen for test event* klikt.

## Veiligheid

- Er staan **geen tokens, API-keys of credential-ID's** in deze repository. Elke credential verwijst naar een naam die je zelf aanmaakt.
- Bescherm elke MCP-server met authenticatie: wie de URL en het token heeft, kan je tools gebruiken.
- Tools die **schrijven** (mails, records, betalingen) laat je pas uitvoeren na expliciete bevestiging van de gebruiker. Zet die regel in de server-*instructions* en in de system message van de client.

## Licentie en gebruik

Vrij te gebruiken voor leerdoeleinden. Vragen of een workshop op maat: [i-ludus.net](https://i-ludus.net).
