# WORKSHOP 12 - MCP-SERVER-KENNISBANK-01

Een RAG-kennisbank als **MCP-tool**: elke MCP-client kan in je documenten zoeken zonder Qdrant of het embeddingmodel te kennen.

**Trigger → tool**

`MCP Server – Kennisbank` (MCP Server Trigger v2.1, path `workshop-mcp-kennisbank-01`, Bearer auth) → `zoek_in_kennisbank` (Qdrant Vector Store, *retrieve-as-tool*) met `Embeddings – Cloudflare bge-m3`.

**RAG-gegevens**

| | Waarde |
|---|---|
| Collectie | `Human_Resources` (1024 dim, Cosine) – gevuld door de upsert-flow van de workshop *RAG met n8n en Qdrant* |
| Embeddingmodel | `@cf/baai/bge-m3` via een OpenAI-compatibele credential naar Cloudflare Workers AI, **Encoding Format = float** |
| Chunking | bepaald door de upsert-flow (800 tekens, overlap 150) |
| Metadata (payload) | o.a. `bestandsnaam`, `bestandstype`, `geupload_op` |
| Top K | 5, metadata mee |
| Chatmodel | geen: dat zit bij de **client** |

**Credentials:** `MCP-WORKSHOP-AUTH`, `QdrantApi account`, `Cloudfare`.

**Let op**
- Gebruik **exact hetzelfde embeddingmodel** als de upsert-flow, anders krijg je een dimensiefout of zinloze resultaten.
- Zonder `encodingFormat: float` geeft Cloudflare nulvectoren terug.
- De server is **alleen-lezen**: hij kan de collectie niet wijzigen.

**Testen:** publiceer de flow en zet in WORKSHOP 11 de node *MCP Kennisbank* aan, of koppel hem in Claude Desktop (zie [`docs/koppelen-externe-clients.md`](../../docs/koppelen-externe-clients.md)).
