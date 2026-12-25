# PayzuCell::CancelLineRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **reason** | **String** | Motivo registrado. |  |
| **timing** | **String** | Quando o cancelamento vale. Em now, a linha é cancelada agora. Em next_cycle, o cancelamento fica agendado para o fim do ciclo atual, sem renovar. | [optional] |
| **external_id** | **String** | Identificador do pedido para quem chama; volta como veio. Repetido com o mesmo corpo devolve o existente; com outro corpo responde 409 PZC004. |  |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::CancelLineRequest.new(
  reason: null,
  timing: null,
  external_id: null
)
```

