# PayzuCell::Webhook

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID do webhook. | [optional] |
| **active** | **Boolean** | Falso quando o webhook está pausado e não recebe entregas. | [optional] |
| **url** | **String** | Endereço que recebe as entregas. | [optional] |
| **events** | **Array&lt;String&gt;** | Eventos assinados; vazio assina todos. | [optional] |
| **has_secret** | **Boolean** | Indica se as entregas vão assinadas. | [optional] |
| **secret** | **String** | Segredo da assinatura, só na resposta da criação; depois sempre nulo. | [optional] |
| **created_at** | **String** | Criação do webhook em UTC. | [optional] |
| **updated_at** | **String** | Última alteração do webhook em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::Webhook.new(
  id: null,
  active: null,
  url: null,
  events: null,
  has_secret: null,
  secret: null,
  created_at: null,
  updated_at: null
)
```

