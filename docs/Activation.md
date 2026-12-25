# PayzuCell::Activation

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da ativação; abre GET /v1/activations/{activationId}. | [optional] |
| **status** | **String** | Situação da compra. pending_payment espera o pagamento, e expired venceu sem ele. Depois do pagamento, shipping espera a chegada do chip, activating espera a operadora, activation_failed é a ativação recusada e active é a linha ativada. Em canceled, a compra foi cancelada ou a linha saiu antes de ativar. | [optional] |
| **external_id** | **String** | external_id enviado no pedido, como veio; nulo quando o pedido não teve. | [optional] |
| **environment** | **String** | Ambiente do recurso. | [optional] |
| **line** | [**ActivationLine**](ActivationLine.md) | Linha criada pela ativação. | [optional] |
| **charge** | [**Charge**](Charge.md) | Cobrança da ativação. | [optional] |
| **payment** | [**Payment**](Payment.md) | Pagamento mais recente da cobrança; nulo quando a emissão do Pix não foi confirmada ou o débito do saldo ainda está em confirmação. | [optional] |
| **created_at** | **String** | Data e hora do pedido em UTC. | [optional] |
| **updated_at** | **String** | Data e hora da última mudança da ativação, da cobrança ou da linha em UTC; muda quando a situação muda. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::Activation.new(
  id: null,
  status: null,
  external_id: null,
  environment: null,
  line: null,
  charge: null,
  payment: null,
  created_at: null,
  updated_at: null
)
```

