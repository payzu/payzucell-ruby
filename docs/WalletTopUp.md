# PayzuCell::WalletTopUp

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID da recarga; abre POST /v1/wallet/topups/{topUpId}/simulations. | [optional] |
| **status** | **String** | pending aguardando o pagamento; paid paga, com o crédito no saldo logo depois da baixa; refunded estornada pelo provedor de pagamento, com o saldo retirado. | [optional] |
| **source** | **String** | Origem da recarga. manual é a pedida em POST /v1/wallet/topups, e auto_renewal, a automática. | [optional] |
| **environment** | **String** | Ambiente do recurso. | [optional] |
| **external_id** | **String** | external_id enviado no pedido, como veio; nulo quando o pedido não teve. | [optional] |
| **amount** | **String** | Valor da recarga, em reais. | [optional] |
| **payment** | [**Payment**](Payment.md) | Pix da recarga. | [optional] |
| **attempt_date** | **String** | Dia da tentativa da recarga automática; nulo na recarga da chave. | [optional] |
| **failure_recorded_at** | **String** | Data e hora da falha registrada em UTC; nula sem falha. | [optional] |
| **paid_at** | **String** | Data e hora do pagamento em UTC; nulo enquanto a recarga não foi paga. | [optional] |
| **refunded_at** | **String** | Data e hora do estorno em UTC; nulo sem estorno. | [optional] |
| **created_at** | **String** | Data e hora do pedido em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::WalletTopUp.new(
  id: null,
  status: null,
  source: null,
  environment: null,
  external_id: null,
  amount: null,
  payment: null,
  attempt_date: null,
  failure_recorded_at: null,
  paid_at: null,
  refunded_at: null,
  created_at: null
)
```

