# PayzuCell::InvoicePage

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **items** | [**Array&lt;Invoice&gt;**](Invoice.md) | Itens da página. | [optional] |
| **next_cursor** | **String** | Cursor da próxima página; nulo na última. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::InvoicePage.new(
  items: null,
  next_cursor: null
)
```

