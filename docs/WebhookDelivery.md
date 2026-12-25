# PayzuCell::WebhookDelivery

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da entrega. | [optional] |
| **status** | **String** | pending antes da primeira resposta, retrying entre tentativas, delivered com resposta 2xx, failed sem mais tentativas. | [optional] |
| **environment** | **String** | Ambiente do recurso. | [optional] |
| **attempt_count** | **Integer** | Tentativas feitas, automáticas e manuais. | [optional] |
| **last_response_status** | **Integer** | Código HTTP da última resposta; nulo sem resposta. | [optional] |
| **response_excerpt** | **String** | Início do corpo da última resposta; nulo sem resposta. | [optional] |
| **webhook** | [**WebhookDeliveryWebhook**](WebhookDeliveryWebhook.md) | Webhook da entrega. | [optional] |
| **event** | [**WebhookDeliveryEvent**](WebhookDeliveryEvent.md) | Evento da entrega, sem o objeto data. | [optional] |
| **created_at** | **String** | Criação da entrega em UTC. | [optional] |
| **last_attempt_at** | **String** | Última tentativa em UTC. | [optional] |
| **next_attempt_at** | **String** | Próxima tentativa automática em UTC; nula quando não há outra. | [optional] |
| **delivered_at** | **String** | Primeira resposta 2xx em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::WebhookDelivery.new(
  id: null,
  status: null,
  environment: null,
  attempt_count: null,
  last_response_status: null,
  response_excerpt: null,
  webhook: null,
  event: null,
  created_at: null,
  last_attempt_at: null,
  next_attempt_at: null,
  delivered_at: null
)
```

