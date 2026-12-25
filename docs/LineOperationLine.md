# PayzuCell::LineOperationLine

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da linha. | [optional] |
| **msisdn** | **String** | Número com DDI e DDD; nulo antes da ativação. | [optional] |
| **iccid** | **String** | ICCID do chip. | [optional] |
| **status** | **String** | Situação da linha. A compra que espera o pagamento ainda não é linha. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::LineOperationLine.new(
  id: null,
  msisdn: null,
  iccid: null,
  status: null
)
```

