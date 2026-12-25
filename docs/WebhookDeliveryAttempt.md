# PayzuCell::WebhookDeliveryAttempt

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da tentativa. | [optional] |
| **status** | **String** | Situação da tentativa. | [optional] |
| **trigger** | **String** | automatic nas tentativas automáticas, manual no reenvio. | [optional] |
| **response_status** | **Integer** | Código HTTP da resposta; nulo sem resposta. | [optional] |
| **duration_seconds** | **Float** | Duração da chamada em segundos, com 3 casas; nula antes da resposta. | [optional] |
| **error** | **String** | Motivo da falha; nulo no sucesso. | [optional] |
| **delivery** | [**WebhookDeliveryAttemptDelivery**](WebhookDeliveryAttemptDelivery.md) | Entrega da tentativa. | [optional] |
| **webhook** | [**WebhookDeliveryWebhook**](WebhookDeliveryWebhook.md) | Webhook da tentativa. | [optional] |
| **created_at** | **String** | Criação da tentativa em UTC. | [optional] |
| **attempted_at** | **String** | Início do envio em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::WebhookDeliveryAttempt.new(
  id: null,
  status: null,
  trigger: null,
  response_status: null,
  duration_seconds: null,
  error: null,
  delivery: null,
  webhook: null,
  created_at: null,
  attempted_at: null
)
```

