# PayzuCell::WalletEntry

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | ID do lançamento. | [optional] |
| **type** | **String** | Tipo do lançamento. top_up é a recarga de saldo, e top_up_refund, a recarga estornada pelo provedor de pagamento. payment é a cobrança paga com saldo, e payment_reversal, o estorno dela. adjustment é o crédito lançado pelo atendimento, e adjustment_reversal, o estorno dele. payout é o saldo devolvido em dinheiro pelo atendimento. | [optional] |
| **direction** | **String** | credit quando o saldo sobe; debit quando o saldo desce. | [optional] |
| **amount** | **String** | Valor do lançamento, sempre positivo. | [optional] |
| **balance_after** | **String** | Saldo disponível logo depois do lançamento. | [optional] |
| **description** | **String** | Detalhe do lançamento, quando houver; nulo quando o tipo já diz tudo. | [optional] |
| **top_up** | [**WalletEntryTopUp**](WalletEntryTopUp.md) | Recarga que gerou o lançamento; nula fora de top_up e top_up_refund. | [optional] |
| **occurred_at** | **String** | Data e hora do lançamento em UTC. | [optional] |

## Example

```ruby
require 'payzucell'

instance = PayzuCell::WalletEntry.new(
  id: null,
  type: null,
  direction: null,
  amount: null,
  balance_after: null,
  description: null,
  top_up: null,
  occurred_at: null
)
```

