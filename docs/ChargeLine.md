# PayzuCell::ChargeLine

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da linha; abre GET /v1/lines/{lineId}. | [optional] |
| **msisdn** | **String** | Número da linha; nulo antes da ativação. | [optional] |
| **iccid** | **String** | ICCID do chip; nulo antes de o chip ser escolhido. | [optional] |
| **status** | **String** | Situação da linha. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::ChargeLine.new(
  id: null,
  msisdn: null,
  iccid: null,
  status: null
)
```

