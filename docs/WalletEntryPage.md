# PayzuCell::WalletEntryPage

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **items** | [**Array&lt;WalletEntry&gt;**](WalletEntry.md) | Itens da página. | [optional] |
| **next_cursor** | **String** | Cursor da próxima página; nulo na última. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::WalletEntryPage.new(
  items: null,
  next_cursor: null
)
```

