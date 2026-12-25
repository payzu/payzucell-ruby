# PayzuCell::Payment

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID do pagamento. | [optional] |
| **status** | **String** | Situação do pagamento. | [optional] |
| **external_id** | **String** | external_id enviado em POST /v1/charges/{chargeId}/payments; nulo no pagamento emitido pela ativação, pela renovação, pela troca de plano ou pela recarga, cujo external_id fica no recurso que o pediu. | [optional] |
| **amount** | **String** | Valor do pagamento, em reais. | [optional] |
| **pix** | [**PaymentPix**](PaymentPix.md) | Pix do pagamento; nulo quando o meio não é Pix. | [optional] |
| **order** | [**PaymentOrder**](PaymentOrder.md) | Pedido de pagamento a que o pagamento pertence. | [optional] |
| **charges** | [**Array&lt;PaymentCharge&gt;**](PaymentCharge.md) | Cobranças que o pagamento quita; vazio na recarga da carteira. | [optional] |
| **created_at** | **String** | Data e hora do registro em UTC. | [optional] |
| **expires_at** | **String** | Data e hora em que o pagamento expira em UTC; nulo sem prazo, como no saldo. | [optional] |
| **paid_at** | **String** | Data e hora do pagamento em UTC; nulo enquanto não foi pago. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::Payment.new(
  id: null,
  status: null,
  external_id: null,
  amount: null,
  pix: null,
  order: null,
  charges: null,
  created_at: null,
  expires_at: null,
  paid_at: null
)
```

