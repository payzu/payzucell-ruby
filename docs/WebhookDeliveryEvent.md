# PayzuCell::WebhookDeliveryEvent

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID do evento; o mesmo em todas as tentativas e webhooks. | [optional] |
| **type** | **String** | Tipo do evento, no formato recurso.acao. | [optional] |
| **created_at** | **String** | Quando o evento aconteceu em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::WebhookDeliveryEvent.new(
  id: null,
  type: null,
  created_at: null
)
```

