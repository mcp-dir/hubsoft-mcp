# Ferramentas

HubSoft expõe 5 ferramentas (todas somente leitura).

### 1. `hubsoft_list_accounts`
**Input**: `account` (opcional)

Lista os provedores HubSoft conectados, com id e label (host e usuário de API).

### 2. `hubsoft_clientes`
**Input**: `servico_status` (opcional), `tipo_data_servico` (opcional), `data_inicio_servico` (opcional), `data_fim_servico` (opcional), `tipo_data_cliente` (opcional), `data_inicio` (opcional), `data_fim` (opcional), `incluir_cancelados` (opcional), `cancelado_com_fatura_em_aberto_desde` (opcional), `grupo_cliente_servico` (opcional), `pagina` (opcional), `itens_por_pagina` (opcional), `account` (opcional)

Lista clientes e seus serviços (planos) do HubSoft, com filtros por status do serviço e por data.

### 3. `hubsoft_consultar_cliente`
**Input**: `cpf_cnpj` (opcional), `busca` (opcional), `termo` (opcional), `incluir_cancelados` (opcional), `limit` (opcional), `account` (opcional)

Consulta um cliente do HubSoft por CPF/CNPJ (ou por código, nome, telefone), com os serviços e o status de cada um.

### 4. `hubsoft_faturas`
**Input**: `situacao` (opcional), `tipo_data` (opcional), `data_inicio` (opcional), `data_fim` (opcional), `cpf_cnpj` (opcional), `id_cliente` (opcional), `codigo_cliente` (opcional), `cnpj_empresa` (opcional), `detalhado` (opcional), `pagina` (opcional), `itens_por_pagina` (opcional), `account` (opcional)

Lista faturas do HubSoft por período e situação, com resumo de valores da página.

### 5. `hubsoft_recebimentos`
**Input**: `tipo_data` (opcional), `data_inicio` (opcional), `data_fim` (opcional), `cpf_cnpj` (opcional), `id_cliente` (opcional), `id_fatura` (opcional), `pagina` (opcional), `itens_por_pagina` (opcional), `account` (opcional)

Lista os recebimentos (baixas) do HubSoft por período, inclusive parciais, para conciliar com o extrato bancário.

## Prompts de exemplo

```
Quais faturas estão vencidas hoje e quanto soma a inadimplência?
Liste os recebimentos de hoje por meio de pagamento para conciliar com o extrato
Quais clientes foram cancelados ou suspensos esta semana?
```
