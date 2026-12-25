# PayzuCell::LineConsumption

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **msisdn** | **String** | Número da linha, com DDI e DDD. | [optional] |
| **reference_month** | **String** | Mês do consumo. | [optional] |
| **data_bytes** | **Integer** | Dados consumidos em bytes. | [optional] |
| **zero_rating_bytes** | **Integer** | Dados de apps sem desconto da franquia, em bytes. | [optional] |
| **voice_seconds** | **Integer** | Voz em segundos. | [optional] |
| **sms_count** | **Integer** | SMS enviados. | [optional] |
| **zero_rating** | [**Array&lt;LineConsumptionZeroRating&gt;**](LineConsumptionZeroRating.md) | Dados sem desconto por app. | [optional] |
| **days** | [**Array&lt;LineConsumptionDay&gt;**](LineConsumptionDay.md) | Consumo de cada dia do mês. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::LineConsumption.new(
  msisdn: null,
  reference_month: null,
  data_bytes: null,
  zero_rating_bytes: null,
  voice_seconds: null,
  sms_count: null,
  zero_rating: null,
  days: null
)
```

