# PayzuCell::PaymentOrder

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID do pedido de pagamento. | [optional] |
| **type** | **String** | O que o pedido paga. | [optional] |
| **status** | **String** | Situação do pedido. | [optional] |
| **amount** | **String** | Valor do pedido, em reais. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::PaymentOrder.new(
  id: null,
  type: null,
  status: null,
  amount: null
)
```

