# WORKSHOP 10 - MCP-SERVER-REISINFO-01

MCP-server die de drie WORKSHOP 09-flows aanbiedt als tools.

**Trigger → tools**

`MCP Server – Reisinfo` (MCP Server Trigger v2.1, path `workshop-mcp-reisinfo-01`, Bearer auth) met drie *Call n8n Workflow Tool*-nodes:

| Tool | Sub-workflow | Parameters (via fromAI) |
|---|---|---|
| `get_weather` | WORKSHOP 09 - MCP-TOOL-01-get_weather | `plaats` |
| `get_public_holidays` | WORKSHOP 09 - MCP-TOOL-02-get_public_holidays | `landcode`, `jaar` |
| `convert_currency` | WORKSHOP 09 - MCP-TOOL-03-convert_currency | `bedrag`, `van_munt`, `naar_munt` |

**Server-instructions:** regels die over alle tools gaan (altijd tools gebruiken, niet zelf rekenen, fouten uitleggen, bron vermelden). MCP-clients voegen die toe aan de system prompt van hun model.

**Credentials:** `MCP-WORKSHOP-AUTH` (Bearer Auth).

**Na import**
1. Kies bij elke tool-node de juiste sub-workflow (de export bevat een placeholder).
2. Kies de credential en geef de trigger een eigen **path** (uniek per deelnemer).
3. **Publiceer** de flow. Endpoint: `https://JOUW-N8N-HOST/mcp/<path>`.

**Testen:** met MCP Inspector of een client, zie [`docs/koppelen-externe-clients.md`](../../docs/koppelen-externe-clients.md), of met WORKSHOP 11.
