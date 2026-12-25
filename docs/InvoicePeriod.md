# PayzuCell::InvoicePeriod

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **from** | **String** | Início do mês em America/Sao_Paulo, em UTC. | [optional] |
| **to** | **String** | Início do mês seguinte em America/Sao_Paulo, em UTC; fica de fora. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::InvoicePeriod.new(
  from: null,
  to: null
)
```

