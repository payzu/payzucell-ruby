# PayzuCell::WebhookPage

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **items** | [**Array&lt;Webhook&gt;**](Webhook.md) | Itens da coleção. | [optional] |
| **next_cursor** | **String** | Lista sem paginação; sempre nulo. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::WebhookPage.new(
  items: null,
  next_cursor: null
)
```

