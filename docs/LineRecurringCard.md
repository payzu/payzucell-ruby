# PayzuCell::LineRecurringCard

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** | Situação do cartão recorrente. Em active, a assinatura cobra o cartão todo mês. Em scheduled, o cartão está salvo e a assinatura começa no próximo vencimento, pagando a renovação dele. | [optional] |
| **brand** | **String** | Bandeira do cartão; nula quando não informada. | [optional] |
| **last_digits** | **String** | Últimos dígitos do cartão. | [optional] |
| **next_charge_date** | **String** | Dia da próxima cobrança no cartão; nulo quando não informado. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::LineRecurringCard.new(
  status: null,
  brand: null,
  last_digits: null,
  next_charge_date: null
)
```

