# WORKSHOP 09 - MCP-TOOL-02-get_public_holidays

Sub-workflow die door de MCP-server (WORKSHOP 10) als tool **`get_public_holidays`** wordt aangeboden.

**Trigger → stappen → output**

`Tool-aanroep (landcode, jaar)` → `Feestdagen ophalen (Nager.Date)` (*Full Response* + *Never Error*) → `Antwoord voor de agent`: landcode, jaar, gevonden, aantal, `feestdagen` (datum, naam, engelse_naam), `fout`, bron.

**Credentials:** geen. Nager.Date is gratis en zonder API-key.

**Testen:** pin data op de trigger, bv. `{"landcode": "BE", "jaar": 2027}` of een ongeldige code `{"landcode": "XX", "jaar": 2027}`.

**Leerpunten**
- Een 404 laat de flow niet crashen: de statuscode wordt een leesbare foutmelding voor de agent.
- De lijst van de API wordt één compact item: minder tokens, makkelijker voor het model.

**Publiceren verplicht:** deze flow wordt aangeroepen door een gepubliceerde MCP-server en moet daarom zelf ook gepubliceerd zijn. Anders krijgt de client de fout *"Workflow is not active and cannot be executed."*
