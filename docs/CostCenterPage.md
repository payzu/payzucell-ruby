# PayzuCell::CostCenterPage

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **items** | [**Array&lt;CostCenter&gt;**](CostCenter.md) | Itens da página. | [optional] |
| **next_cursor** | **String** | Cursor da próxima página; nulo na última. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::CostCenterPage.new(
  items: null,
  next_cursor: null
)
```

