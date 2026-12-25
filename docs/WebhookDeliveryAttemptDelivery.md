# PayzuCell::WebhookDeliveryAttemptDelivery

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da entrega. | [optional] |
| **status** | **String** | pending antes da primeira resposta, retrying entre tentativas, delivered com resposta 2xx, failed sem mais tentativas. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::WebhookDeliveryAttemptDelivery.new(
  id: null,
  status: null
)
```

