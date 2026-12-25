# PayzuCell::UpdateWebhookRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Endereço https público que recebe as entregas, sem usuário e senha, sem IPv6 e fora dos domínios da PayzuCell. | [optional] |
| **active** | **Boolean** | Pausa (false) ou retoma (true) as entregas. | [optional] |
| **events** | **Array&lt;String&gt;** | Eventos assinados; lista vazia assina todos. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::UpdateWebhookRequest.new(
  url: null,
  active: null,
  events: null
)
```

