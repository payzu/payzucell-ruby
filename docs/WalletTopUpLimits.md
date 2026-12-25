# PayzuCell::WalletTopUpLimits

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **min** | **String** | Menor valor de uma recarga. | [optional] |
| **max** | **String** | Maior valor de uma recarga. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::WalletTopUpLimits.new(
  min: null,
  max: null
)
```

