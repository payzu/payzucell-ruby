# PayzuCell::LineGroupPage

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **items** | [**Array&lt;LineGroup&gt;**](LineGroup.md) | Itens da página. | [optional] |
| **next_cursor** | **String** | Cursor da próxima página; nulo na última. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::LineGroupPage.new(
  items: null,
  next_cursor: null
)
```

