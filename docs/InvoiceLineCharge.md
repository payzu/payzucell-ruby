# PayzuCell::InvoiceLineCharge

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da cobrança. | [optional] |
| **type** | **String** | Tipo da cobrança. | [optional] |
| **status** | **String** | Situação da cobrança agora. | [optional] |
| **billable** | **Boolean** | Indica se a cobrança entra no total da fatura, por estar pendente ou paga no fechamento. | [optional] |
| **amount** | **String** | Valor da cobrança no fechamento. | [optional] |
| **plan** | [**LinePlan**](LinePlan.md) | Plano da cobrança; nulo sem plano. | [optional] |
| **due_date** | **String** | Vencimento da cobrança. | [optional] |
| **paid_at** | **String** | Pagamento da cobrança em UTC; nulo se não paga. | [optional] |
| **issued_at** | **String** | Emissão da cobrança em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::InvoiceLineCharge.new(
  id: null,
  type: null,
  status: null,
  billable: null,
  amount: null,
  plan: null,
  due_date: null,
  paid_at: null,
  issued_at: null
)
```

