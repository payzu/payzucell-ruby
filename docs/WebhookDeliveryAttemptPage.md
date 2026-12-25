# PayzuCell::WebhookDeliveryAttemptPage

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **items** | [**Array&lt;WebhookDeliveryAttempt&gt;**](WebhookDeliveryAttempt.md) | Itens da página. | [optional] |
| **next_cursor** | **String** | Cursor da próxima página; nulo na última. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::WebhookDeliveryAttemptPage.new(
  items: null,
  next_cursor: null
)
```

