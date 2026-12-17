---
name: hubsoft-mcp
description: Skill da REST API do HubSoft na MCP.AI: 5 endpoints em /api/hubsoft. ERP HubSoft do seu provedor de internet pela API oficial de integração. Você informa a URL da API do provedor, o client_id e o client_secret criados pelo administrador e o usuário de API, e a plataforma lê os seus dados. Somente leitura: clientes e planos com filtro de status e data (novos, cancelados, suspensos), consulta por CPF ou CNPJ, faturas em aberto, vencidas e pagas por período, e recebimentos do dia com caixa e meio de pagamento para conciliar com o extrato bancário. Senhas, login PPPoE, IP e MAC dos clientes nunca são retornados. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# HubSoft — REST API skill

Você tem acesso à **HubSoft** REST API na MCP.AI.

> ERP HubSoft do seu provedor de internet pela API oficial de integração. Você informa a URL da API do provedor, o client_id e o client_secret criados pelo administrador e o usuário de API, e a plataforma lê os seus dados. Somente leitura: clientes e planos com filtro de status e data (novos, cancelados, suspensos), consulta por CPF ou CNPJ, faturas em aberto, vencidas e pagas por período, e recebimentos do dia com caixa e meio de pagamento para conciliar com o extrato bancário. Senhas, login PPPoE, IP e MAC dos clientes nunca são retornados.

## Base URL

```
https://api.mcp.ai/api/hubsoft
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/hubsoft/clientes \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/hubsoft/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (5)

#### `hubsoft_clientes`

Lista clientes e seus serviços (planos) do HubSoft, com filtros por status do serviço e por data. _(POST /api/hubsoft/clientes)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `servico_status` | string | Não | Só clientes com algum serviço neste status. (agendado_para_instalacao, aguardando_assinatura_contrato, aguardando_configuracao, aguardando_instalacao, aguardando_liberacao_ti, aguardando_migracao, cancelado, franquia_excedida, inativo, servico_habilitado, suspenso_debito, suspenso_parcialmente, suspenso_pedido_cliente) |
| `tipo_data_servico` | string | Não | Qual data do SERVIÇO os filtros data_inicio_servico/data_fim_servico usam (default data_cadastro). (data_cadastro, data_cancelamento, data_habilitacao, data_venda, data_atualizacao) |
| `data_inicio_servico` | string | Não | Início do período, na data do serviço escolhida em tipo_data_servico (AAAA-MM-DD). |
| `data_fim_servico` | string | Não | Fim do período, na data do serviço escolhida em tipo_data_servico (AAAA-MM-DD). |
| `tipo_data_cliente` | string | Não | Qual data do CLIENTE os filtros data_inicio/data_fim usam (default data_cadastro). (data_cadastro, data_nascimento, data_atualizacao) |
| `data_inicio` | string | Não | Início do período, na data do cliente escolhida em tipo_data_cliente (AAAA-MM-DD). |
| `data_fim` | string | Não | Fim do período, na data do cliente escolhida em tipo_data_cliente (AAAA-MM-DD). |
| `incluir_cancelados` | boolean | Não | Inclui serviços cancelados (default: não, exceto ao filtrar por cancelamento). |
| `cancelado_com_fatura_em_aberto_desde` | string | Não | Só cancelados que ainda têm fatura em aberto com vencimento a partir desta data (AAAA-MM-DD). |
| `grupo_cliente_servico` | string | Não | IDs de grupo de serviço do cliente, separados por vírgula. |
| `pagina` | integer | Não | Página, começando em 0 (default 0). Siga `paginacao.proxima_pagina` da resposta até ficar null. |
| `itens_por_pagina` | integer | Não | Itens por página (default 50, máximo 500). |
| `account` | string | Não | Quando há mais de um provedor HubSoft conectado: id/label da conexão. Veja hubsoft_list_accounts. |

#### `hubsoft_consultar_cliente`

Consulta um cliente do HubSoft por CPF/CNPJ (ou por código, nome, telefone), com os serviços e o status de cada um. _(POST /api/hubsoft/consultar/cliente)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `cpf_cnpj` | string | Não | CPF ou CNPJ do cliente (com ou sem pontuação). |
| `busca` | string | Não | Critério de busca quando não for CPF/CNPJ (use junto com `termo`). (cpf_cnpj, codigo_cliente, id_cliente, nome_razaosocial, nome_fantasia, telefone) |
| `termo` | string | Não | Valor buscado no critério `busca`. |
| `incluir_cancelados` | boolean | Não | Default true. Com false, oculta serviços cancelados. |
| `limit` | integer | Não | Máximo de clientes (default 5, máximo 100). |
| `account` | string | Não | Quando há mais de um provedor HubSoft conectado: id/label da conexão. Veja hubsoft_list_accounts. |

#### `hubsoft_faturas`

Lista faturas do HubSoft por período e situação, com resumo de valores da página. _(POST /api/hubsoft/faturas)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `situacao` | string | Não | Default todas. (aberta, vencida, paga, todas) |
| `tipo_data` | string | Não | Data usada no período (default data_vencimento; data_pagamento quando situacao=paga). (data_vencimento, data_pagamento, data_cadastro, data_cancelamento) |
| `data_inicio` | string | Não | Início do período. Sem período o HubSoft usa os últimos 10 dias (AAAA-MM-DD). |
| `data_fim` | string | Não | Fim do período (AAAA-MM-DD). |
| `cpf_cnpj` | string | Não | CPF ou CNPJ do cliente (com ou sem pontuação). |
| `id_cliente` | integer | Não | ID do cliente no HubSoft. |
| `codigo_cliente` | integer | Não | Código do cliente no HubSoft. |
| `cnpj_empresa` | string | Não | CNPJ da empresa emissora, para provedores com mais de uma empresa. |
| `detalhado` | boolean | Não | Com true, inclui o plano e o status do serviço de cada fatura (resposta maior). |
| `pagina` | integer | Não | Página, começando em 0 (default 0). Siga `paginacao.proxima_pagina` da resposta até ficar null. |
| `itens_por_pagina` | integer | Não | Itens por página (default 50, máximo 500). |
| `account` | string | Não | Quando há mais de um provedor HubSoft conectado: id/label da conexão. Veja hubsoft_list_accounts. |

#### `hubsoft_list_accounts`

Lista os provedores HubSoft conectados, com id e label (host e usuário de API). _(POST /api/hubsoft/list/accounts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | Quando há mais de um provedor HubSoft conectado: id/label da conexão. Veja hubsoft_list_accounts. |

#### `hubsoft_recebimentos`

Lista os recebimentos (baixas) do HubSoft por período, inclusive parciais, para conciliar com o extrato bancário. _(POST /api/hubsoft/recebimentos)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `tipo_data` | string | Não | Data usada no período (default data_pagamento; use data_credito para bater com o extrato). (data_pagamento, data_credito, data_cadastro) |
| `data_inicio` | string | Não | Início do período. Sem período o HubSoft usa os últimos 10 dias (AAAA-MM-DD). |
| `data_fim` | string | Não | Fim do período (AAAA-MM-DD). |
| `cpf_cnpj` | string | Não | CPF ou CNPJ do cliente (com ou sem pontuação). |
| `id_cliente` | integer | Não | ID do cliente no HubSoft. |
| `id_fatura` | integer | Não | Recibos de uma fatura específica. |
| `pagina` | integer | Não | Página, começando em 0 (default 0). Siga `paginacao.proxima_pagina` da resposta até ficar null. |
| `itens_por_pagina` | integer | Não | Itens por página (default 50, máximo 500). |
| `account` | string | Não | Quando há mais de um provedor HubSoft conectado: id/label da conexão. Veja hubsoft_list_accounts. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_hubsoft` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
