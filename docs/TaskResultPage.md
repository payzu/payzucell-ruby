# PayzuCell::TaskResultPage

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **items** | [**Array&lt;TaskResult&gt;**](TaskResult.md) | Itens da página. | [optional] |
| **next_cursor** | **String** | Cursor da próxima página; nulo na última. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::TaskResultPage.new(
  items: null,
  next_cursor: null
)
```

