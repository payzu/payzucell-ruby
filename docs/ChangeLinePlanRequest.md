# PayzuCell::ChangeLinePlanRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **plan_id** | **String** | ID do plano novo, de GET /v1/plans. |  |
| **channel** | **String** | Meio de pagamento. Com pix, a API gera o Pix da cobrança ou devolve o Pix ainda aberto. Com balance, o saldo da carteira da empresa no ambiente da chave paga na hora. | [optional] |
| **external_id** | **String** | Identificador do pedido para quem chama; volta como veio. Repetido com o mesmo corpo devolve a cobrança já criada, sem cobrar de novo; com outro corpo responde 409 PZC004. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::ChangeLinePlanRequest.new(
  plan_id: null,
  channel: null,
  external_id: null
)
```

