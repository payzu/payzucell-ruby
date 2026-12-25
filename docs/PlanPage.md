# PayzuCell::PlanPage

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **items** | [**Array&lt;Plan&gt;**](Plan.md) | Itens da coleção. | [optional] |
| **next_cursor** | **String** | Lista sem paginação; sempre nulo. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::PlanPage.new(
  items: null,
  next_cursor: null
)
```

