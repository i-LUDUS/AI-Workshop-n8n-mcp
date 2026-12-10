# WORKSHOP 09 - MCP-TOOL-03-convert_currency

Sub-workflow die door de MCP-server (WORKSHOP 10) als tool **`convert_currency`** wordt aangeboden.

**Trigger → stappen → output**

`Tool-aanroep (bedrag, van, naar)` → `Wisselkoers ophalen (Frankfurter)` (query `base`, `symbols`, `amount`; *Full Response* + *Never Error*) → `Antwoord voor de agent`: bedrag, van_munt, naar_munt, `resultaat`, koersdatum, `fout`, bron.

**Credentials:** geen. Frankfurter (ECB-referentiekoersen) is gratis en zonder API-key.

**Testen:** pin data op de trigger, bv. `{"bedrag": 250, "van_munt": "EUR", "naar_munt": "JPY"}`.

**Leerpunten**
- De API rekent het bedrag om (`amount`): het taalmodel hoeft niet te rekenen.
- Niet elke munt staat in de ECB-lijst: de tool geeft dan een duidelijke `fout`.

**Publiceren verplicht:** deze flow wordt aangeroepen door een gepubliceerde MCP-server en moet daarom zelf ook gepubliceerd zijn. Anders krijgt de client de fout *"Workflow is not active and cannot be executed."*
