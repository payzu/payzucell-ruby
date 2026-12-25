# PayzuCell::SwapLineSimRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **iccid** | **String** | ICCID do chip físico novo. |  |
| **reason** | **String** | Motivo registrado. |  |
| **external_id** | **String** | Identificador do pedido para quem chama; volta como veio. Repetido com o mesmo corpo devolve o existente; com outro corpo responde 409 PZC004. |  |
| **security_code** | **String** | Código de segurança (action sim_swap), enviado ao e-mail da conta da empresa por POST /v1/lines/{lineId}/security/codes. |  |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::SwapLineSimRequest.new(
  iccid: null,
  reason: null,
  external_id: null,
  security_code: null
)
```

