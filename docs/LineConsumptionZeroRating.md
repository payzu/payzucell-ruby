# PayzuCell::LineConsumptionZeroRating

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **app** | **String** | App sem desconto da franquia. | [optional] |
| **bytes** | **Integer** | Bytes do app no mês. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::LineConsumptionZeroRating.new(
  app: null,
  bytes: null
)
```

