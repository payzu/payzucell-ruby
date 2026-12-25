# PayzuCell::LineSecurityCode

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **expires_at** | **String** | Depois disso o código vence, em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::LineSecurityCode.new(
  expires_at: null
)
```

