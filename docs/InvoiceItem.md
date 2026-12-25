# PayzuCell::InvoiceItem

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | Tipo da cobrança. | [optional] |
| **description** | **String** | Descrição do item. | [optional] |
| **quantity** | **Integer** | Cobranças deste tipo no total. | [optional] |
| **amount** | **String** | Soma das cobranças deste tipo no total. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::InvoiceItem.new(
  type: null,
  description: null,
  quantity: null,
  amount: null
)
```

