# WORKSHOP 11 - MCP-CLIENT-REISASSISTENT-01

Chat-agent die zijn tools niet zelf heeft, maar ze via **MCP** ophaalt bij WORKSHOP 10.

**Trigger → stappen → output**

`Chatbericht ontvangen` (Chat Trigger, streaming) → `Reisassistent (MCP-client)` (AI Agent v3.1, max. 8 iteraties) met:
- `Gratis LLM (OpenRouter)`: `nvidia/nemotron-3-ultra-550b-a55b:free`, temperature 0.2 (moet tool calling ondersteunen)
- `Kortetermijngeheugen`: Simple Memory, 10 berichten
- `MCP Reisinfo`: MCP Client Tool → `https://JOUW-N8N-HOST/mcp/workshop-mcp-reisinfo-01`, HTTP Streamable, Bearer auth
- `MCP Kennisbank (WORKSHOP 12)`: staat **uit** (oefening na WORKSHOP 12)

→ gestreamd antwoord in de chat, met vermelding van de gebruikte tools.

**Credentials:** `OpenRouter account`, `MCP-WORKSHOP-AUTH` (zelfde token als de server).

**Testvragen**
- *Wat voor weer is het nu in Lissabon?*
- *Welke feestdagen heeft Japan in 2027?*
- *Hoeveel yen is 250 euro?*
- *Ik ga in mei naar Kopenhagen met 800 euro: weer, feestdagen en hoeveel kronen is dat?* (meerdere tools)
- *Wat voor weer is het in Xyzzy?* (foutafhandeling)

**Leerpunten**
- De agent ontdekt de tools zelf bij de server (`tools/list`): voeg je op de server een tool toe, dan ziet de client die meteen.
- Bekijk de **Logs**: per vraag zie je de MCP-toolcall en het antwoord van de sub-workflow.
- Rate limits van `:free`-modellen: kies bij problemen een ander gratis model of een eigen key.
