# WORKSHOP 09 - MCP-TOOL-01-get_weather

Sub-workflow die door de MCP-server (WORKSHOP 10) als tool **`get_weather`** wordt aangeboden.

**Trigger → stappen → output**

`Tool-aanroep (plaats)` (Execute Workflow Trigger, input `plaats`) → `Plaats opzoeken (Open-Meteo Geocoding)` → `Plaats gevonden?`
- ja → `Weer ophalen (Open-Meteo Forecast)` → `Antwoord voor de agent`: plaats, tijdstip, temperatuur, gevoelstemperatuur, neerslag, wind, WMO-weercode, min/max en neerslagkans van vandaag, bron
- nee → `Foutmelding: plaats niet gevonden` (veld `fout`)

**Credentials:** geen. Open-Meteo is gratis en zonder API-key.

**Testen:** zet pin data op de trigger, bv. `{"plaats": "Brugge"}` of `{"plaats": "Xyzzy"}`, en klik *Execute workflow*.

**Leerpunten**
- De tool zoekt zelf de coördinaten op: het model hoeft geen latitude/longitude te gokken.
- Een duidelijke `fout` is beter dan een lege respons: de agent kan bijsturen.
- HTTP-nodes: retry 3× met 2 s wachttijd.

**Publiceren verplicht:** deze flow wordt aangeroepen door een gepubliceerde MCP-server en moet daarom zelf ook gepubliceerd zijn. Anders krijgt de client de fout *"Workflow is not active and cannot be executed."*
