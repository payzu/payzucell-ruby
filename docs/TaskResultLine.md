# PayzuCell::TaskResultLine

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da linha. | [optional] |
| **msisdn** | **String** | Número da linha; nulo antes da ativação. | [optional] |
| **iccid** | **String** | ICCID do chip da linha. | [optional] |
| **status** | **String** | Situação da linha agora. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::TaskResultLine.new(
  id: null,
  msisdn: null,
  iccid: null,
  status: null
)
```

