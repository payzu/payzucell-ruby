# PayzuCell::WebhookDeliveryPage

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **items** | [**Array&lt;WebhookDelivery&gt;**](WebhookDelivery.md) | Itens da página. | [optional] |
| **next_cursor** | **String** | Cursor da próxima página; nulo na última. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::WebhookDeliveryPage.new(
  items: null,
  next_cursor: null
)
```

