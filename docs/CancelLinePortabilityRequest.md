# PayzuCell::CancelLinePortabilityRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **external_id** | **String** | Identificador do pedido para quem chama; volta como veio. Repetido com o mesmo corpo devolve o existente; com outro corpo responde 409 PZC004. |  |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::CancelLinePortabilityRequest.new(
  external_id: null
)
```

