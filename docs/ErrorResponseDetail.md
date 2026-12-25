# PayzuCell::ErrorResponseDetail

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **field** | **String** | Campo do corpo ou parâmetro com problema. | [optional] |
| **message** | **String** | O que está errado no campo. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::ErrorResponseDetail.new(
  field: null,
  message: null
)
```

