# PayzuCell::InvoiceLinePage

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **items** | [**Array&lt;InvoiceLine&gt;**](InvoiceLine.md) | Itens da página. | [optional] |
| **next_cursor** | **String** | Cursor da próxima página; nulo na última. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::InvoiceLinePage.new(
  items: null,
  next_cursor: null
)
```

