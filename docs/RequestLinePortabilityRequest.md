# PayzuCell::RequestLinePortabilityRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ported_number** | **String** | Número a trazer, com 55 e DDD. |  |
| **donor_carrier** | **String** | Operadora de origem. |  |
| **email** | **String** | E-mail de contato da portabilidade. | [optional] |
| **external_id** | **String** | Identificador do pedido para quem chama; volta como veio. Repetido com o mesmo corpo devolve o existente; com outro corpo responde 409 PZC004. |  |
| **security_code** | **String** | Código de segurança (action port_in), enviado ao e-mail da conta da empresa por POST /v1/lines/{lineId}/security/codes. |  |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::RequestLinePortabilityRequest.new(
  ported_number: null,
  donor_carrier: null,
  email: null,
  external_id: null,
  security_code: null
)
```

