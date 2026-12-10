# Je n8n-MCP-server koppelen aan externe AI-tools

Een MCP-server in n8n (WORKSHOP 10 en 12) is niet alleen voor n8n-agents. Elke client die MCP spreekt, kan je tools gebruiken. In deze handleiding koppel je de server **Reisinfo** aan Claude (web en app), Claude Desktop, Claude Code, Cursor en VS Code.

## Wat heb je nodig?

| | Waarde |
|---|---|
| Endpoint (productie) | `https://JOUW-N8N-HOST/mcp/workshop-mcp-reisinfo-01` |
| Transport | HTTP Streamable |
| Authenticatie | Bearer token, zelfde waarde als de credential `MCP-WORKSHOP-AUTH` |
| Voorwaarde | De server-flow is **gepubliceerd** |

> Zet het token nooit in een gedeeld bestand of in Git. Gebruik waar het kan een omgevingsvariabele of een invoerprompt.

## 1. Eerst testen met MCP Inspector

De MCP Inspector toont welke tools je server aanbiedt en laat je ze los aanroepen, zonder taalmodel.

```bash
npx @modelcontextprotocol/inspector
```

Kies *Transport: Streamable HTTP*, vul de URL in, voeg de header `Authorization: Bearer <token>` toe en klik *Connect* → *List Tools*. Probeer `get_weather` met `{"plaats": "Gent"}`.

## 2. Claude Desktop

Claude Desktop praat lokaal via stdio. De brug naar een externe HTTP-server is `mcp-remote` (vereist Node.js).

Open *Settings → Developer → Edit Config* en voeg toe aan `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "n8n-reisinfo": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://JOUW-N8N-HOST/mcp/workshop-mcp-reisinfo-01",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Bearer <JOUW_TOKEN>"
      }
    }
  }
}
```

Herstart Claude Desktop. De tools verschijnen onder het tools-icoon in het invoerveld.

Tip: zet de spatie in de env-variabele (`Bearer <token>`) en niet in de argumenten. Op Windows breekt een spatie in de args soms het commando.

## 3. Claude Code

```bash
claude mcp add --transport http n8n-reisinfo \
  https://JOUW-N8N-HOST/mcp/workshop-mcp-reisinfo-01 \
  --header "Authorization: Bearer <JOUW_TOKEN>"
```

Controleer met `claude mcp list` en gebruik `/mcp` in een sessie.

## 4. Cursor

Bestand `~/.cursor/mcp.json` (globaal) of `.cursor/mcp.json` (per project):

```json
{
  "mcpServers": {
    "n8n-reisinfo": {
      "url": "https://JOUW-N8N-HOST/mcp/workshop-mcp-reisinfo-01",
      "headers": {
        "Authorization": "Bearer <JOUW_TOKEN>"
      }
    }
  }
}
```

## 5. VS Code (GitHub Copilot, agent mode)

Bestand `.vscode/mcp.json`. Het token wordt bij de eerste start gevraagd en niet in het bestand bewaard:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "n8n-token",
      "description": "Bearer token van de n8n MCP-server",
      "password": true
    }
  ],
  "servers": {
    "n8n-reisinfo": {
      "type": "http",
      "url": "https://JOUW-N8N-HOST/mcp/workshop-mcp-reisinfo-01",
      "headers": {
        "Authorization": "Bearer ${input:n8n-token}"
      }
    }
  }
}
```

## 6. Claude (web en app): custom connector

Werkt zonder `mcp-remote` of Node.js. Claude verbindt vanuit de cloud, dus je n8n-host moet publiek bereikbaar zijn.

1. Ga naar *Customize → Connectors* (of *Plugins*) → **Add** → **Custom** → **Web**.
2. Geef een naam (bv. `n8n Reisinfo`) en de **Server URL** `https://JOUW-N8N-HOST/mcp/workshop-mcp-reisinfo-01` → *Continue*.
3. Kies bij de authenticatie **API key**. Staat die optie er niet, kies dan **No sign-in**.
4. Voeg onder **Request headers** toe: naam `Authorization`, waarde `Bearer <JOUW_TOKEN>`.
5. *Add*, en zet de connector daarna aan in een chat.

Let op: iedereen die deze connector gebruikt, deelt hetzelfde token. Vervang het token na de workshop.

Bron: [Claude Help Center – Custom connectors](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)

## Oefeningen

1. Stel in Claude Desktop en in de n8n-client (WORKSHOP 11) dezelfde vraag: *"Ik ga 3 dagen naar Kopenhagen in mei met 600 euro. Welk weer, welke feestdagen en hoeveel kronen is dat?"* Vergelijk de toolcalls.
2. Voeg in WORKSHOP 10 een vierde tool toe. Moet je de client opnieuw configureren? (Nee: de client vraagt de toollijst bij elke verbinding opnieuw op.)
3. Koppel ook de **Kennisbank**-server (WORKSHOP 12) in Claude Desktop met een tweede entry onder `mcpServers`.
4. Zet het token op de server fout en kijk welke foutmelding elke client geeft.

## Problemen oplossen

| Symptoom | Oorzaak / oplossing |
|---|---|
| 404 op `/mcp/...` | Flow niet gepubliceerd, of verkeerd path. |
| 401 / 403 | Token verschilt van de credential op de server, of `Bearer ` ontbreekt. |
| Tools verschijnen niet in Claude Desktop | Config-JSON ongeldig (komma's!), Node.js niet geïnstalleerd, of Claude Desktop niet herstart. Kijk in de MCP-logs van Claude Desktop. |
| *Workflow is not active and cannot be executed.* | De sub-workflow achter de tool (WORKSHOP 09) is niet gepubliceerd. Publiceer ook de tool-flows. |
| *Rate limit exceeded: free-models-per-day* (WORKSHOP 11) | De daglimiet van gratis OpenRouter-modellen geldt per account. Gebruik per deelnemer een eigen OpenRouter-key, zet credits op het account of kies een Ollama-model. |
| Tool geeft `fout` terug | Dat is gewenst gedrag: de tool meldt een ongeldige plaats, landcode of munt. |
| Werkt in test, niet in productie | Je gebruikte de test-URL (`/mcp-test/`). Gebruik `/mcp/` na publiceren. |
| Queue mode met meerdere webhook-replica's | MCP-verbindingen moeten bij dezelfde replica blijven; zie de n8n-documentatie van de MCP Server Trigger. |

## Bronnen

- [n8n – MCP Server Trigger](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcptrigger/)
- [mcp-remote (npm)](https://www.npmjs.com/package/mcp-remote)
- [Model Context Protocol](https://modelcontextprotocol.io)
