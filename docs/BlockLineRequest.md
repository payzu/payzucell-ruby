# PayzuCell::BlockLineRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **restriction** | [**BlockLineRequestRestriction**](BlockLineRequestRestriction.md) | Bloqueio da linha toda, para perda ou roubo. | [optional] |
| **reason** | **String** | Motivo registrado. |  |
| **external_id** | **String** | Identificador do pedido para quem chama; volta como veio. Repetido com o mesmo corpo devolve o existente; com outro corpo responde 409 PZC004. |  |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::BlockLineRequest.new(
  restriction: null,
  reason: null,
  external_id: null
)
```

