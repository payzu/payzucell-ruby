# PayzuCell::CreateWebhookRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **url** | **String** | Endereço https público que recebe as entregas, sem usuário e senha, sem IPv6 e fora dos domínios da PayzuCell. |  |
| **events** | **Array&lt;String&gt;** | Eventos assinados; lista vazia assina todos. | [optional] |
| **active** | **Boolean** | Indica se o webhook já começa recebendo entregas. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::CreateWebhookRequest.new(
  url: null,
  events: null,
  active: null
)
```

