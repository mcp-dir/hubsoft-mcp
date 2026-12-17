# HubSoft

### HubSoft for Claude, ChatGPT and AI agents

Your internet provider's HubSoft ERP through the official integration API. You provide the provider's API URL, the client_id and client_secret created by the administrator and the API user, and the platform reads your data. Read-only: customers and plans filtered by status and date (new, cancelled, suspended), lookup by CPF or CNPJ, open, overdue and paid invoices by period, and daily receipts with cash account and payment method to reconcile with the bank statement. Customer passwords, PPPoE login, IP and MAC are never returned.

- 📊 **5 tools**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `HubSoft` and **URL** `https://api.mcp.ai/p_hubsoft`.

### Cursor

[➕ Install HubSoft in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=hubsoft&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9odWJzb2Z0In0=)

### VS Code (Copilot Chat)

[➕ Install HubSoft in VS Code](vscode:mcp/install?name=hubsoft&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_hubsoft%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_hubsoft
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
Which invoices are overdue today and how much is outstanding?
List today's receipts by payment method to reconcile with the bank statement
Which customers were cancelled or suspended this week?
```

---

## 5 tools available

| Tool | Description |
|---|---|
| `hubsoft_list_accounts` | Lista os provedores HubSoft conectados, com id e label (host e usuário de API). |
| `hubsoft_clientes` | Lista clientes e seus serviços (planos) do HubSoft, com filtros por status do serviço e por data. |
| `hubsoft_consultar_cliente` | Consulta um cliente do HubSoft por CPF/CNPJ (ou por código, nome, telefone), com os serviços e o status de cada um. |
| `hubsoft_faturas` | Lista faturas do HubSoft por período e situação, com resumo de valores da página. |
| `hubsoft_recebimentos` | Lista os recebimentos (baixas) do HubSoft por período, inclusive parciais, para conciliar com o extrato bancário. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Plans start at a free tier. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Read-only**, no tool changes data at the source.
- **Sub-processors**: HubSoft, the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.

**Can I use it with my own agent (not Claude/Cursor)?**
Yes, any client that speaks MCP over HTTP. URL: `https://api.mcp.ai/p_hubsoft`.


---

## Support

- 📧 [hubsoft@mcp.ai](mailto:hubsoft@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/hubsoft-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_hubsoft` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
