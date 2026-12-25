# PayzuCell::CreateWalletTopUpRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **amount** | **String** | Valor da recarga em reais, dentro de top_up_limits da carteira. |  |
| **external_id** | **String** | Identificador do pedido para quem chama; volta como veio. Repetido com o mesmo corpo devolve o existente; com outro corpo responde 409 PZC004. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::CreateWalletTopUpRequest.new(
  amount: null,
  external_id: null
)
```

