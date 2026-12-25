# PayzuCell::AreaCodePage

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **items** | [**Array&lt;AreaCode&gt;**](AreaCode.md) | Itens da coleção. | [optional] |
| **next_cursor** | **String** | Lista sem paginação; sempre nulo. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::AreaCodePage.new(
  items: null,
  next_cursor: null
)
```

