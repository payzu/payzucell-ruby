# PayzuCell::PaymentCharge

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da cobrança; abre GET /v1/charges/{chargeId}. | [optional] |
| **type** | **String** | Tipo da cobrança. | [optional] |
| **status** | **String** | Situação da cobrança. | [optional] |
| **amount** | **String** | Valor da cobrança, em reais. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::PaymentCharge.new(
  id: null,
  type: null,
  status: null,
  amount: null
)
```

