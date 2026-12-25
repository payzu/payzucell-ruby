# PayzuCell::RenewLineRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **channel** | **String** | Meio de pagamento. Com pix, a API gera o Pix da cobrança ou devolve o Pix ainda aberto. Com balance, o saldo da carteira da empresa no ambiente da chave paga na hora. | [optional] |
| **external_id** | **String** | Identificador do pedido para quem chama; volta como veio. Repetido com o mesmo corpo devolve a cobrança já criada, sem cobrar de novo; com outro corpo responde 409 PZC004. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::RenewLineRequest.new(
  channel: null,
  external_id: null
)
```

