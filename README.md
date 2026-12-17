# HubSoft

### HubSoft para Claude, ChatGPT e agentes de IA

ERP HubSoft do seu provedor de internet pela API oficial de integração. Você informa a URL da API do provedor, o client_id e o client_secret criados pelo administrador e o usuário de API, e a plataforma lê os seus dados. Somente leitura: clientes e planos com filtro de status e data (novos, cancelados, suspensos), consulta por CPF ou CNPJ, faturas em aberto, vencidas e pagas por período, e recebimentos do dia com caixa e meio de pagamento para conciliar com o extrato bancário. Senhas, login PPPoE, IP e MAC dos clientes nunca são retornados.

- 📊 **5 ferramentas**
- 🔒 **Somente leitura**
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Login via magic-link (sem senha)**

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `HubSoft` e **URL** `https://api.mcp.ai/p_hubsoft`.

### Cursor

[➕ Instalar HubSoft no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=hubsoft&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9odWJzb2Z0In0=)

### VS Code (Copilot Chat)

[➕ Instalar HubSoft no VS Code](vscode:mcp/install?name=hubsoft&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_hubsoft%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_hubsoft
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Quais faturas estão vencidas hoje e quanto soma a inadimplência?
Liste os recebimentos de hoje por meio de pagamento para conciliar com o extrato
Quais clientes foram cancelados ou suspensos esta semana?
```

---

## 5 ferramentas disponíveis

| Tool | Descrição |
|---|---|
| `hubsoft_list_accounts` | Lista os provedores HubSoft conectados, com id e label (host e usuário de API). |
| `hubsoft_clientes` | Lista clientes e seus serviços (planos) do HubSoft, com filtros por status do serviço e por data. |
| `hubsoft_consultar_cliente` | Consulta um cliente do HubSoft por CPF/CNPJ (ou por código, nome, telefone), com os serviços e o status de cada um. |
| `hubsoft_faturas` | Lista faturas do HubSoft por período e situação, com resumo de valores da página. |
| `hubsoft_recebimentos` | Lista os recebimentos (baixas) do HubSoft por período, inclusive parciais, para conciliar com o extrato bancário. |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Planos a partir do tier grátis. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Somente leitura**, nenhuma ferramenta altera dados na origem.
- **Sub-processadores**: HubSoft, o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills — tudo MIT.

**Posso usar com agente próprio (não Claude/Cursor)?**
Sim — qualquer cliente que suporte MCP over HTTP. URL: `https://api.mcp.ai/p_hubsoft`.


---

## Suporte

- 📧 [hubsoft@mcp.ai](mailto:hubsoft@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/hubsoft-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_hubsoft` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
