# PayzuCell::LineConsumptionDay

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **String** | Dia do consumo. | [optional] |
| **data_bytes** | **Float** | Dados consumidos no dia, em bytes. | [optional] |
| **zero_rating_bytes** | **Float** | Dados sem desconto da franquia no dia, em bytes. | [optional] |
| **voice_seconds** | **Float** | Voz no dia, em segundos. | [optional] |
| **sms_count** | **Float** | SMS enviados no dia. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::LineConsumptionDay.new(
  date: null,
  data_bytes: null,
  zero_rating_bytes: null,
  voice_seconds: null,
  sms_count: null
)
```

